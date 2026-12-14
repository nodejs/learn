---
authors: dcavalcante
---

# Handling requests in a Node.js HTTP server

In [Anatomy of an HTTP Transaction](/learn/http/anatomy-of-an-http-transaction),
the echo server uses the request method and URL to decide whether to return the
request body. This guide builds on that example with one `node:http` server
that handles JSON, file transfers, and live updates. Each section shows the
relevant part of the server. To try the routes as you read, start the
[complete example](#run-the-example-server) first.

## Route requests by path and method

Use `URL.parse()` to read the pathname and query parameters separately. Unlike
`new URL()`, it returns `null` for an invalid URL instead of throwing. A request
target such as `//example.com/items` is a path, but parsed against a base URL it
would name the host `example.com`. The example therefore adds a fixed origin to
targets that start with `/` before parsing. It looks up the path first and then
the method. An unknown path returns `404`. A known path with an unsupported
method returns `405` with an `Allow` header listing the supported methods.

```js
const origin = 'http://localhost';
const target = req.url.startsWith('/') ? origin + req.url : req.url;
const url = URL.parse(target, origin);
if (!url) throw new HttpError(400, 'Invalid request URL');
const methods = routes.get(url.pathname);
if (!methods) throw new HttpError(404, 'Route not found');
if (!Object.hasOwn(methods, req.method)) {
  res.setHeader('Allow', Object.keys(methods).join(', '));
  throw new HttpError(405, 'Method not allowed');
}

await methods[req.method](req, res, url);
```

`routes` is a `Map` from each path to an object of method handlers. The
`HttpError` class carries a status code to the
[shared error handler](#handle-failures-before-and-after-sending-headers).
Try a listed route, an unknown path, and an unsupported method:

```bash
curl -i 'http://127.0.0.1:8080/items?limit=2'
curl -i http://127.0.0.1:8080/missing
curl -i -X DELETE http://127.0.0.1:8080/items
```

The first request returns up to two items. On a fresh server that is an empty
array; run it again after you [add items](#accept-json-with-a-body-size-limit).
The second returns `404`. The last response lists the methods that `/items`
supports. Among other headers, it includes:

```text
HTTP/1.1 405 Method Not Allowed
Allow: GET, POST
Content-Type: application/json

{"error":"Method not allowed"}
```

## Accept JSON with a body size limit

The `POST /items` handler checks the media type, then counts bytes as it reads
the body. Counting the bytes as they arrive, instead of trusting the
`Content-Length` header, also covers clients that send a body without one. The
upload route reuses the same reader with a different limit.

```js
async function readChunks(req, limit, write) {
  let bytes = 0;
  // Keep the request stream open on early exit so the server can send a 413.
  for await (const chunk of req.iterator({ destroyOnReturn: false })) {
    bytes += chunk.length;
    if (bytes > limit) throw new HttpError(413, 'Request body is too large');
    await write(chunk);
  }
}
```

The handler parses the JSON only after the whole body has arrived within the
8 KiB limit. A `TextDecoder` with `fatal: true` rejects bytes that are not
valid UTF-8, instead of silently replacing them with `\uFFFD`. Then the handler
checks that the result contains a string `name`, and stores only that field, so
clients cannot add other properties to the item:

```js
async function createItem(req, res, items) {
  requireContentType(req, 'application/json');
  const chunks = [];
  await readChunks(req, JSON_LIMIT, chunk => chunks.push(chunk));

  let item;
  try {
    const body = Buffer.concat(chunks);
    item = JSON.parse(new TextDecoder('utf-8', { fatal: true }).decode(body));
  } catch {
    throw new HttpError(400, 'Invalid JSON');
  }
  if (typeof item?.name !== 'string')
    throw new HttpError(400, 'Expected a name');
  const newItem = { name: item.name };
  items.push(newItem);
  sendJson(res, 201, newItem);
}
```

Send a valid item, then malformed JSON:

```bash
curl -i http://127.0.0.1:8080/items \
  -H 'Content-Type: application/json' \
  --data '{"name":"notebook"}'

curl -i http://127.0.0.1:8080/items \
  -H 'Content-Type: application/json' \
  --data '{'
```

The first request returns `201` with `{"name":"notebook"}`. The second returns
`400` with `{"error":"Invalid JSON"}`. A body above the size limit receives
`413`, and an unsupported media type receives `415`. Items are stored in memory
and disappear when the server stops.

## Stream a file or offer it as a download

Both file routes serve `example.txt` from the directory where you start the
server. Open the file first so a missing file can produce a `404`. Then use
`pipeline()` to stream it to the response with backpressure. The download route
adds `Content-Disposition: attachment` with a suggested filename. For more on
managing data flow, see [How to use streams](/learn/modules/how-to-use-streams).

Each route names one fixed file. If you build a file path from the URL instead,
check that the resolved path stays inside the directory you mean to serve, or a
request containing `..` segments can read other files on the server.

```js
let file;
try {
  file = await open('example.txt');
} catch (err) {
  if (err.code === 'ENOENT') throw new HttpError(404, 'File not found');
  throw err;
}

res.setHeader('Content-Type', 'text/plain; charset=utf-8');
if (download)
  res.setHeader('Content-Disposition', 'attachment; filename="example.txt"');
await pipeline(file.createReadStream(), res);
```

The first command prints the response headers and the file. The second saves
the download as `downloaded.txt`. A browser would instead offer to save it as
`example.txt`, the name in `Content-Disposition`:

```bash
curl -i http://127.0.0.1:8080/files/example.txt
curl http://127.0.0.1:8080/download/example.txt -o downloaded.txt
```

## Receive a file upload and clean up partial files

The `POST /uploads` route accepts one raw binary body with the media type
`application/octet-stream`. It writes chunks to a file in a new directory,
waiting for each write before reading the next chunk. It uses
`filehandle.writeFile()`, which writes the whole chunk at the current position;
`filehandle.write()` can write only part of a chunk and report how many bytes
it wrote. The example limits uploads to 1 MiB and removes the partial file and
its directory if the limit is exceeded, a write fails, or the client
disconnects before the request finishes. All three cases make `readChunks()`
throw, so the `finally` block runs with `complete` still `false`.

```js
const directory = await mkdtemp(join(uploadDirectory, 'upload-'));
let complete = false;
try {
  const file = await open(join(directory, 'data'), 'wx');
  try {
    await readChunks(req, UPLOAD_LIMIT, chunk => file.writeFile(chunk));
  } finally {
    await file.close();
  }
  complete = true;
} finally {
  if (!complete) await rm(directory, { recursive: true, force: true });
}
```

Browser forms that submit `multipart/form-data` need a multipart parser. To send
a raw upload with curl:

```bash
curl -i http://127.0.0.1:8080/uploads \
  -H 'Content-Type: application/octet-stream' \
  --data-binary @example.txt
```

The server returns `201` with an upload ID, such as `{"id":"upload-zcEzJX"}`.
Each completed upload stays on disk at `uploads/<id>/data` until you remove it.

## Send live updates with Server-Sent Events

A Server-Sent Events response uses `Content-Type: text/event-stream`. The
handler sends simulated progress updates, each as a `data:` line followed by a
blank line. `res.flushHeaders()` sends the headers immediately, so the client
knows the stream has started before the first event. When `res.write()` returns
`false`, the handler waits for `'drain'` before sending more.

If the client disconnects, the `'close'` listener aborts the signal. That
cancels the timer or the wait for `'drain'`, and the rejected promise reaches
the error handler, which ignores it because the response is already destroyed.

```js
const controller = new AbortController();
const { signal } = controller;
res.once('close', () => controller.abort());
res.writeHead(200, {
  'Content-Type': 'text/event-stream',
  'Cache-Control': 'no-cache',
});
res.flushHeaders();

for (let percent = 20; percent <= 100; percent += 20) {
  await delay(500, undefined, { signal });
  if (!res.write(`data: ${percent}\n\n`)) {
    await once(res, 'drain', { signal });
  }
}
res.end();
```

The `-N` option makes curl display each event as it arrives:

```bash
curl -N http://127.0.0.1:8080/progress
```

A new event appears every half second:

```text
data: 20

data: 40

data: 60

data: 80

data: 100
```

A browser client on the same origin can subscribe with `EventSource` and call
`close()` after the final event to stop automatic reconnection.

## Handle failures before and after sending headers

Every route handler throws to report a failure, and one `catch` block in the
request listener turns the error into a response.

```js
try {
  // Route the request and await its handler.
} catch (err) {
  if (res.destroyed) {
    // A stream error sets res.errored; a client disconnect doesn't.
    if (res.errored) console.error(err);
    return;
  }
  if (res.headersSent) {
    console.error(err);
    res.destroy();
    return;
  }
  // Close the connection rather than read the rest of an unwanted body.
  const hasBody =
    'content-length' in req.headers || 'transfer-encoding' in req.headers;
  if (hasBody && !req.readableEnded) res.setHeader('Connection', 'close');
  if (err instanceof HttpError) {
    sendJson(res, err.status, { error: err.message });
  } else {
    console.error(err);
    sendJson(res, 500, { error: 'Internal server error' });
  }
}
```

While the connection is open and headers are still unsent, the handler can send
an error status and a JSON body. For example, the body reader uses
`iterator({ destroyOnReturn: false })` so it can stop reading and still send a
`413`. If the request has a body that the handler did not read to the end, the
error response tells the client the connection will close. Otherwise Node.js
would read and discard the rest of the body to reuse the connection. Errors
that are not an `HttpError` are logged and reported as `500` without exposing
their details.

After the headers are sent, the status code can no longer change. The handler
logs the error and destroys the response, so the client sees an interrupted
transfer instead of a response that looks complete. A stream error inside
`pipeline()` destroys the response by itself, and so does a client that
disconnects. In both cases the handler returns early, because there is no one
left to answer. Only the stream error sets `res.errored`, so the handler logs
that failure and stays quiet when a client simply leaves.

## Run the example server

Create a working directory and run `echo 'Hello from Node.js' > example.txt` in
it. Save the example as `server.cjs` for CommonJS or `server.mjs` for ES
modules, then run `node server.cjs` or `node server.mjs` from that directory.
The server listens on `127.0.0.1:8080`. Run the curl commands in another
terminal from the same directory, and press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop
the server.

The ES module version uses [`import.meta.main`](https://nodejs.org/api/esm.html#importmetamain),
available starting in Node.js v22.18.0 and v24.2.0 on their respective release
lines. It lets the [test guide](/learn/http/testing-an-http-server-with-nodejs)
import the server without opening a port.

```cjs displayName="server.cjs"
const { once } = require('node:events');
const { mkdir, mkdtemp, open, rm } = require('node:fs/promises');
const { createServer } = require('node:http');
const { basename, join } = require('node:path');
const { pipeline } = require('node:stream/promises');
const { setTimeout: delay } = require('node:timers/promises');

const JSON_LIMIT = 8 * 1024;
const UPLOAD_LIMIT = 1024 * 1024;

class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.status = status;
  }
}

function sendJson(res, status, data) {
  res.writeHead(status, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(data));
}

function requireContentType(req, expected) {
  const type = req.headers['content-type']
    ?.split(';', 1)[0]
    .trim()
    .toLowerCase();
  if (type !== expected) throw new HttpError(415, 'Expected ' + expected);
}

async function readChunks(req, limit, write) {
  let bytes = 0;
  // Keep the request stream open on early exit so the server can send a 413.
  for await (const chunk of req.iterator({ destroyOnReturn: false })) {
    bytes += chunk.length;
    if (bytes > limit) throw new HttpError(413, 'Request body is too large');
    await write(chunk);
  }
}

async function createItem(req, res, items) {
  requireContentType(req, 'application/json');
  const chunks = [];
  await readChunks(req, JSON_LIMIT, chunk => chunks.push(chunk));

  let item;
  try {
    const body = Buffer.concat(chunks);
    item = JSON.parse(new TextDecoder('utf-8', { fatal: true }).decode(body));
  } catch {
    throw new HttpError(400, 'Invalid JSON');
  }
  if (typeof item?.name !== 'string')
    throw new HttpError(400, 'Expected a name');
  const newItem = { name: item.name };
  items.push(newItem);
  sendJson(res, 201, newItem);
}

async function sendFile(res, download) {
  let file;
  try {
    file = await open('example.txt');
  } catch (err) {
    if (err.code === 'ENOENT') throw new HttpError(404, 'File not found');
    throw err;
  }

  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  if (download)
    res.setHeader('Content-Disposition', 'attachment; filename="example.txt"');
  await pipeline(file.createReadStream(), res);
}

async function receiveFile(req, res, uploadDirectory) {
  requireContentType(req, 'application/octet-stream');
  await mkdir(uploadDirectory, { recursive: true });
  const directory = await mkdtemp(join(uploadDirectory, 'upload-'));
  let complete = false;
  try {
    const file = await open(join(directory, 'data'), 'wx');
    try {
      await readChunks(req, UPLOAD_LIMIT, chunk => file.writeFile(chunk));
    } finally {
      await file.close();
    }
    complete = true;
  } finally {
    if (!complete) await rm(directory, { recursive: true, force: true });
  }
  sendJson(res, 201, { id: basename(directory) });
}

async function sendProgress(res) {
  const controller = new AbortController();
  const { signal } = controller;
  res.once('close', () => controller.abort());
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
  });
  res.flushHeaders();

  for (let percent = 20; percent <= 100; percent += 20) {
    await delay(500, undefined, { signal });
    if (!res.write(`data: ${percent}\n\n`)) {
      await once(res, 'drain', { signal });
    }
  }
  res.end();
}

function createApp({ uploadDirectory = 'uploads' } = {}) {
  const items = [];
  const routes = new Map([
    [
      '/items',
      {
        GET: (_req, res, url) => {
          const limit = Number(url.searchParams.get('limit') ?? 10);
          if (!Number.isSafeInteger(limit) || limit < 1)
            throw new HttpError(400, 'Invalid limit');
          sendJson(res, 200, items.slice(0, limit));
        },
        POST: (req, res) => createItem(req, res, items),
      },
    ],
    ['/files/example.txt', { GET: (_req, res) => sendFile(res, false) }],
    ['/download/example.txt', { GET: (_req, res) => sendFile(res, true) }],
    [
      '/uploads',
      { POST: (req, res) => receiveFile(req, res, uploadDirectory) },
    ],
    ['/progress', { GET: (_req, res) => sendProgress(res) }],
  ]);

  return createServer(async (req, res) => {
    try {
      const origin = 'http://localhost';
      const target = req.url.startsWith('/') ? origin + req.url : req.url;
      const url = URL.parse(target, origin);
      if (!url) throw new HttpError(400, 'Invalid request URL');
      const methods = routes.get(url.pathname);
      if (!methods) throw new HttpError(404, 'Route not found');
      if (!Object.hasOwn(methods, req.method)) {
        res.setHeader('Allow', Object.keys(methods).join(', '));
        throw new HttpError(405, 'Method not allowed');
      }

      await methods[req.method](req, res, url);
    } catch (err) {
      if (res.destroyed) {
        // A stream error sets res.errored; a client disconnect doesn't.
        if (res.errored) console.error(err);
        return;
      }
      if (res.headersSent) {
        console.error(err);
        res.destroy();
        return;
      }
      // Close the connection rather than read the rest of an unwanted body.
      const hasBody =
        'content-length' in req.headers || 'transfer-encoding' in req.headers;
      if (hasBody && !req.readableEnded) res.setHeader('Connection', 'close');
      if (err instanceof HttpError) {
        sendJson(res, err.status, { error: err.message });
      } else {
        console.error(err);
        sendJson(res, 500, { error: 'Internal server error' });
      }
    }
  });
}

module.exports = { createApp };

if (require.main === module) {
  const server = createApp();
  server.listen(8080, '127.0.0.1', () => {
    console.log('Listening on http://127.0.0.1:8080');
  });
}
```

```mjs displayName="server.mjs"
import { once } from 'node:events';
import { mkdir, mkdtemp, open, rm } from 'node:fs/promises';
import { createServer } from 'node:http';
import { basename, join } from 'node:path';
import { pipeline } from 'node:stream/promises';
import { setTimeout as delay } from 'node:timers/promises';

const JSON_LIMIT = 8 * 1024;
const UPLOAD_LIMIT = 1024 * 1024;

class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.status = status;
  }
}

function sendJson(res, status, data) {
  res.writeHead(status, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(data));
}

function requireContentType(req, expected) {
  const type = req.headers['content-type']
    ?.split(';', 1)[0]
    .trim()
    .toLowerCase();
  if (type !== expected) throw new HttpError(415, 'Expected ' + expected);
}

async function readChunks(req, limit, write) {
  let bytes = 0;
  // Keep the request stream open on early exit so the server can send a 413.
  for await (const chunk of req.iterator({ destroyOnReturn: false })) {
    bytes += chunk.length;
    if (bytes > limit) throw new HttpError(413, 'Request body is too large');
    await write(chunk);
  }
}

async function createItem(req, res, items) {
  requireContentType(req, 'application/json');
  const chunks = [];
  await readChunks(req, JSON_LIMIT, chunk => chunks.push(chunk));

  let item;
  try {
    const body = Buffer.concat(chunks);
    item = JSON.parse(new TextDecoder('utf-8', { fatal: true }).decode(body));
  } catch {
    throw new HttpError(400, 'Invalid JSON');
  }
  if (typeof item?.name !== 'string')
    throw new HttpError(400, 'Expected a name');
  const newItem = { name: item.name };
  items.push(newItem);
  sendJson(res, 201, newItem);
}

async function sendFile(res, download) {
  let file;
  try {
    file = await open('example.txt');
  } catch (err) {
    if (err.code === 'ENOENT') throw new HttpError(404, 'File not found');
    throw err;
  }

  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  if (download)
    res.setHeader('Content-Disposition', 'attachment; filename="example.txt"');
  await pipeline(file.createReadStream(), res);
}

async function receiveFile(req, res, uploadDirectory) {
  requireContentType(req, 'application/octet-stream');
  await mkdir(uploadDirectory, { recursive: true });
  const directory = await mkdtemp(join(uploadDirectory, 'upload-'));
  let complete = false;
  try {
    const file = await open(join(directory, 'data'), 'wx');
    try {
      await readChunks(req, UPLOAD_LIMIT, chunk => file.writeFile(chunk));
    } finally {
      await file.close();
    }
    complete = true;
  } finally {
    if (!complete) await rm(directory, { recursive: true, force: true });
  }
  sendJson(res, 201, { id: basename(directory) });
}

async function sendProgress(res) {
  const controller = new AbortController();
  const { signal } = controller;
  res.once('close', () => controller.abort());
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
  });
  res.flushHeaders();

  for (let percent = 20; percent <= 100; percent += 20) {
    await delay(500, undefined, { signal });
    if (!res.write(`data: ${percent}\n\n`)) {
      await once(res, 'drain', { signal });
    }
  }
  res.end();
}

export function createApp({ uploadDirectory = 'uploads' } = {}) {
  const items = [];
  const routes = new Map([
    [
      '/items',
      {
        GET: (_req, res, url) => {
          const limit = Number(url.searchParams.get('limit') ?? 10);
          if (!Number.isSafeInteger(limit) || limit < 1)
            throw new HttpError(400, 'Invalid limit');
          sendJson(res, 200, items.slice(0, limit));
        },
        POST: (req, res) => createItem(req, res, items),
      },
    ],
    ['/files/example.txt', { GET: (_req, res) => sendFile(res, false) }],
    ['/download/example.txt', { GET: (_req, res) => sendFile(res, true) }],
    [
      '/uploads',
      { POST: (req, res) => receiveFile(req, res, uploadDirectory) },
    ],
    ['/progress', { GET: (_req, res) => sendProgress(res) }],
  ]);

  return createServer(async (req, res) => {
    try {
      const origin = 'http://localhost';
      const target = req.url.startsWith('/') ? origin + req.url : req.url;
      const url = URL.parse(target, origin);
      if (!url) throw new HttpError(400, 'Invalid request URL');
      const methods = routes.get(url.pathname);
      if (!methods) throw new HttpError(404, 'Route not found');
      if (!Object.hasOwn(methods, req.method)) {
        res.setHeader('Allow', Object.keys(methods).join(', '));
        throw new HttpError(405, 'Method not allowed');
      }

      await methods[req.method](req, res, url);
    } catch (err) {
      if (res.destroyed) {
        // A stream error sets res.errored; a client disconnect doesn't.
        if (res.errored) console.error(err);
        return;
      }
      if (res.headersSent) {
        console.error(err);
        res.destroy();
        return;
      }
      // Close the connection rather than read the rest of an unwanted body.
      const hasBody =
        'content-length' in req.headers || 'transfer-encoding' in req.headers;
      if (hasBody && !req.readableEnded) res.setHeader('Connection', 'close');
      if (err instanceof HttpError) {
        sendJson(res, err.status, { error: err.message });
      } else {
        console.error(err);
        sendJson(res, 500, { error: 'Internal server error' });
      }
    }
  });
}

if (import.meta.main) {
  const server = createApp();
  server.listen(8080, '127.0.0.1', () => {
    console.log('Listening on http://127.0.0.1:8080');
  });
}
```

For listener settings, reverse proxies, and shutdown behavior, see
[Running a Node.js HTTP server in production](/learn/http/running-a-nodejs-http-server-in-production).

To exercise these routes automatically, see
[Testing an HTTP server with Node.js](/learn/http/testing-an-http-server-with-nodejs).

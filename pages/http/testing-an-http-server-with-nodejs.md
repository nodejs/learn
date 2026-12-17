---
authors: dcavalcante
---

# Testing an HTTP server with Node.js

Use `node:test` to start your server on a local port and make requests to the
same routes a client would use. The tests exercise the `/items` and `/uploads`
routes from [Handling requests in a Node.js HTTP server](/learn/http/handling-requests-in-a-nodejs-http-server).
They check what clients receive, what the server stores, and what it cleans up
when an upload is interrupted.

## Start a fresh server for each test

Save the ES module example from the handlers guide as `server.mjs`. It exports
`createApp()`, which returns a server without opening a port. Running the file
directly still starts the server on port 8080.

In a test, listen on `127.0.0.1` and pass `0` for the port. The operating system
selects an available port. Wait for the `'listening'` event before reading the
address. Use `t.after()` to close the listener and any remaining connections,
including when an assertion fails. Closing active connections keeps a failed
test from leaving a request open.

```js
async function startServer(t, server) {
  const listening = once(server, 'listening');
  server.listen(0, '127.0.0.1');
  t.after(() => {
    if (!server.listening) return;

    return new Promise((resolve, reject) => {
      server.close(err => (err ? reject(err) : resolve()));
      server.closeAllConnections();
    });
  });

  await listening;
  return `http://127.0.0.1:${server.address().port}`;
}
```

A test can then call `await startServer(t, createApp())` to get the origin of
its own server. Tests can close connections abruptly. To let active requests
finish in a deployment instead, see
[Running a Node.js HTTP server in production](/learn/http/running-a-nodejs-http-server-in-production#drain-active-requests-during-shutdown).

## Check that oversized JSON is rejected

Send a valid `POST /items` and check the `201` status, response media type, and
JSON body. Then send valid JSON that exceeds the route's 8 KiB limit. Using valid
JSON makes the size the reason for rejection. Check for `413` and use
`GET /items` to confirm that the rejected request did not add an item.

`fetch()` doesn't reject for an HTTP error status. A `413` arrives as a normal
response, so assert `response.status` directly. It rejects only when no response
arrives, for example after a network failure or an abort.

## Check cleanup after a client disconnects

Start a `POST /uploads` with `http.request()`. Unlike `fetch()`, it lets you
call `write()` to send part of the body and leave the request open. Give the
server a temporary upload directory and wait until the partial file contains
the bytes you sent. That confirms the handler has started receiving and writing
the upload before you abort.

Abort the client request and check that it reports `ABORT_ERR`. Then wait for
the upload directory to become empty to verify that the server removed the
incomplete upload. [`t.waitFor()`](https://nodejs.org/api/test.html#contextwaitforcondition-options)
retries the assertion until it passes or the polling timeout expires.

```js
controller.abort();
const [error] = await disconnected;
assert.equal(error.code, 'ABORT_ERR');

await t.waitFor(async () => {
  assert.deepEqual(await readdir(uploadDirectory), []);
});
```

A single check right after the abort usually fails, because the server is still
removing the partial upload.

## Run the tests

Save this as `server.test.mjs` next to `server.mjs`. Run
`node --test server.test.mjs` from that directory. The tests start their own
listeners and the upload test creates its own temporary directory. Each test
has a timeout so a stalled request fails the test.

```mjs displayName="server.test.mjs"
import assert from 'node:assert/strict';
import { once } from 'node:events';
import { mkdtemp, readFile, readdir, rm } from 'node:fs/promises';
import { request } from 'node:http';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { test } from 'node:test';
import { createApp } from './server.mjs';

async function startServer(t, server) {
  const listening = once(server, 'listening');
  server.listen(0, '127.0.0.1');
  t.after(() => {
    if (!server.listening) return;

    return new Promise((resolve, reject) => {
      server.close(err => (err ? reject(err) : resolve()));
      server.closeAllConnections();
    });
  });

  await listening;
  return `http://127.0.0.1:${server.address().port}`;
}

const options = { timeout: 5_000 };

test('rejects oversized JSON without creating an item', options, async t => {
  const origin = await startServer(t, createApp());
  const postItem = name =>
    fetch(`${origin}/items`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name }),
      signal: t.signal,
    });

  const created = await postItem('notebook');
  assert.equal(created.status, 201);
  assert.equal(created.headers.get('content-type'), 'application/json');
  assert.deepEqual(await created.json(), { name: 'notebook' });

  // With the JSON around it, an 8 KiB name puts the body just over the limit.
  const tooLarge = await postItem('x'.repeat(8 * 1024));
  assert.equal(tooLarge.status, 413);
  assert.deepEqual(await tooLarge.json(), {
    error: 'Request body is too large',
  });

  const items = await fetch(`${origin}/items`, { signal: t.signal });
  assert.equal(items.status, 200);
  assert.deepEqual(await items.json(), [{ name: 'notebook' }]);
});

test(
  'removes a partial upload after a client disconnects',
  options,
  async t => {
    const uploadDirectory = await mkdtemp(join(tmpdir(), 'http-upload-'));
    // Hooks run in the order they are registered, so the server closes first.
    const serverReady = startServer(t, createApp({ uploadDirectory }));
    t.after(() => rm(uploadDirectory, { recursive: true, force: true }));
    const origin = await serverReady;

    const controller = new AbortController();
    const upload = request(`${origin}/uploads`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/octet-stream' },
      signal: AbortSignal.any([controller.signal, t.signal]),
    });
    const disconnected = once(upload, 'error');

    try {
      const chunk = 'partial upload';
      upload.write(chunk);

      await t.waitFor(async () => {
        const [directory] = await readdir(uploadDirectory);
        assert.ok(directory, 'an upload directory has been created');
        const partial = await readFile(
          join(uploadDirectory, directory, 'data'),
          'utf8'
        );
        assert.equal(partial, chunk);
      });

      controller.abort();
      const [error] = await disconnected;
      assert.equal(error.code, 'ABORT_ERR');

      await t.waitFor(async () => {
        assert.deepEqual(await readdir(uploadDirectory), []);
      });
    } finally {
      controller.abort();
    }
  }
);
```

When both tests pass, the output looks like this, with different timings:

```text
✔ rejects oversized JSON without creating an item (37.789455ms)
✔ removes a partial upload after a client disconnects (111.074719ms)
ℹ tests 2
ℹ suites 0
ℹ pass 2
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 222.531093
```

For test runner setup and other test patterns, see
[Using Node.js's test runner](/learn/test-runner/using-test-runner).

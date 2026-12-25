---
authors: dcavalcante
---

# Running a Node.js HTTP server in production

Once your server can [handle requests](/learn/http/handling-requests-in-a-nodejs-http-server),
decide how clients reach it, how long connections can stay open, and what happens
to active requests when the process stops. The examples show how to serve HTTPS
directly from Node.js and how to drain active requests on an HTTP/1.1 server.

## Choose where Node.js listens

Set the host and port explicitly. When a reverse proxy runs on the same machine
and is the only service that needs to reach Node.js, listen on a loopback address
such as `127.0.0.1`. When the proxy connects over a container or private network,
listen on an interface the proxy can reach and restrict access with your network
configuration. Binding to `0.0.0.0` listens on all IPv4 interfaces. If you omit
the host, Node.js listens on `::` when IPv6 is available, or `0.0.0.0`
otherwise, so the server accepts connections on every interface.

Supply the port through deployment configuration. Listening on a port that is
already in use fails with `EADDRINUSE`. Report startup failures and exit with a
failure status so the deployment can detect them, as the
[shutdown example](#try-graceful-and-forced-shutdown) does in its `'error'`
listener.

## Choose where TLS ends and which HTTP version each connection uses

HTTPS is HTTP carried over TLS. HTTP/1.1 and HTTP/2 can both use TLS. HTTP/2 can
carry multiple request and response streams on one connection. A reverse proxy
can accept HTTP/2 over TLS from a client and forward the request over a separate
HTTP/1.1 connection to Node.js. Decide whether the proxy-to-Node.js connection
also needs TLS.

When Node.js terminates TLS, provision a certificate and private key for the
hostname clients use. To try this locally, create a short-lived self-signed
certificate. Run this command with OpenSSL 3 in a directory for the example.

```bash
openssl req -x509 -newkey rsa:2048 -noenc -days 7 \
  -subj '/CN=localhost' \
  -addext 'subjectAltName=DNS:localhost,IP:127.0.0.1' \
  -keyout localhost-key.pem -out localhost-cert.pem
```

Keep the private key on the server. For this local test, pass the certificate to
curl with `--cacert` so it can verify the connection.

Save the example as `secure-server.cjs` or `secure-server.mjs` and run it with
Node.js from the certificate directory. The first listener uses `node:https`
to serve HTTP/1.1. The second uses `node:http2` with `allowHTTP1: true`, so
clients can negotiate HTTP/2 or use HTTP/1.1.

```cjs displayName="secure-server.cjs"
const { readFileSync } = require('node:fs');
const { createSecureServer } = require('node:http2');
const { createServer } = require('node:https');

const tls = {
  key: readFileSync('localhost-key.pem'),
  cert: readFileSync('localhost-cert.pem'),
};

function reportVersion(req, res) {
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  res.end(`Node.js received HTTP/${req.httpVersion}\n`);
}

createServer(tls, reportVersion).listen(8443, '127.0.0.1');
createSecureServer({ ...tls, allowHTTP1: true }, reportVersion).listen(
  8444,
  '127.0.0.1'
);
```

```mjs displayName="secure-server.mjs"
import { readFileSync } from 'node:fs';
import { createSecureServer } from 'node:http2';
import { createServer } from 'node:https';

const tls = {
  key: readFileSync('localhost-key.pem'),
  cert: readFileSync('localhost-cert.pem'),
};

function reportVersion(req, res) {
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  res.end(`Node.js received HTTP/${req.httpVersion}\n`);
}

createServer(tls, reportVersion).listen(8443, '127.0.0.1');
createSecureServer({ ...tls, allowHTTP1: true }, reportVersion).listen(
  8444,
  '127.0.0.1'
);
```

In another terminal, check the version in the status line and the version
reported in the response body. The second command needs a curl build with
HTTP/2 support.

```bash
curl -i --cacert localhost-cert.pem --http1.1 https://127.0.0.1:8443/
curl -i --cacert localhost-cert.pem --http2 https://127.0.0.1:8444/
curl -i --cacert localhost-cert.pem --http1.1 https://127.0.0.1:8444/
```

The first and third responses use HTTP/1.1. The second uses HTTP/2: curl shows
`HTTP/2` in the status line, and `req.httpVersion` reports `2.0`. If certificate
verification fails, check that curl trusts the certificate you supplied and that
the requested hostname or IP address appears in its subject alternative names.
For CA trust when Node.js makes an outbound request, see
[Enterprise Network Configuration](/learn/http/enterprise-network-configuration#certificate-authority-configuration).

## Set HTTP/1.1 timeouts and limits for your traffic

Timeouts free connections that slow or idle clients would otherwise hold open,
but they must still allow enough time for legitimate requests. If your server is
behind a proxy, account for how long the proxy keeps upstream connections
open. The table describes HTTP/1.1 timeouts in milliseconds, with their defaults
on Node.js 22, 24, and 26. For HTTP/2 options, see the
[HTTP/2 API reference](https://nodejs.org/api/http2.html#http2createsecureserveroptions-onrequesthandler).

| Setting            | Default          | What it measures                                                       |
| ------------------ | ---------------- | ---------------------------------------------------------------------- |
| `headersTimeout`   | `60000`          | Time to receive the complete request headers.                          |
| `requestTimeout`   | `300000`         | Time to receive the entire request, including headers and body.        |
| `server.timeout`   | `0` (no timeout) | Socket inactivity.                                                     |
| `keepAliveTimeout` | `5000`           | How long an idle socket can wait for another request after a response. |

Keep `headersTimeout` at or below `requestTimeout`, because the request timeout
already includes the headers. When both are enabled, `createServer()` throws
`ERR_OUT_OF_RANGE` if `headersTimeout` is larger. Setting `requestTimeout` to
`0` disables it and lifts that limit. Node.js checks for expired receive
timeouts periodically, every `connectionsCheckingInterval` milliseconds (default
`30000`), so the [shutdown example](#try-graceful-and-forced-shutdown) lowers it
to check every second. These timeouts apply to the connection, not to
your handler: they don't stop a slow database call. Set separate deadlines for
application work.

`maxHeaderSize` limits header bytes and defaults to 16 KiB. Lower it if your
clients never send large headers, or raise it only when legitimate requests
need more. Node.js has no body size option, so for applications that accept
JSON or uploads, enforce a body size limit [in the handler](/learn/http/handling-requests-in-a-nodejs-http-server#accept-json-with-a-body-size-limit).
For deployments with a proxy, check its header and body limits as well.

Node.js can reject traffic at the server level with responses such as `400` for
malformed HTTP, `408` for a receive timeout, or `431` for oversized headers.
Keep the default error handling unless you need to take responsibility for the
socket through the [`'clientError'` event](https://nodejs.org/api/http.html#event-clienterror).

## Check traffic through the reverse proxy

- **Verify both connections.** Check the status line from the public URL, then
  check what Node.js receives using `req.httpVersion` and the listener
  configuration. A browser may be using HTTP/2 to the proxy while Node.js sees
  HTTP/1.1. If the upstream connection uses TLS, verify certificate validation
  on that connection as well.
- **Coordinate connection reuse.** If the proxy keeps idle upstream HTTP/1.1
  connections in a pool, set its upstream idle timeout below the Node.js
  keep-alive timeout. The proxy then retires idle connections before attempting
  to reuse a socket Node.js is about to close.
- **Check streaming from the public URL.** Use `curl -N` against a route that
  sends updates over time, such as the [progress route](/learn/http/handling-requests-in-a-nodejs-http-server#send-live-updates-with-server-sent-events).
  If events arrive together at the end, check whether the proxy buffers
  responses on that route.
- **Identify the directly connected peer.** At Node.js, `req.socket.remoteAddress`
  identifies the proxy when the proxy opens the connection. Use forwarded
  client information only when your deployment restricts which proxies can
  reach the server and defines which headers they overwrite or append.

## Drain active requests during shutdown

During a deployment, arrange for the load balancer to stop routing new traffic
to the instance. When the process receives `SIGTERM`, or `SIGINT` from
<kbd>Ctrl</kbd>+<kbd>C</kbd> in a terminal, close the listener with
`server.close()`. Since Node.js 19, this also closes idle HTTP/1.1 connections.
Let ordinary responses finish, and explicitly end long-lived responses such as
Server-Sent Events so clients can reconnect.

A connection can become idle after `server.close()` starts. The example checks
for these connections after responses finish so they can close promptly. A
response that began before shutdown has already sent `Connection: keep-alive`,
so its client may send another request just as the server closes the
connection, and see a connection reset. Stopping new traffic at the load
balancer first makes this unlikely.

Set a drain deadline shorter than the platform's termination grace period,
leaving time to release application resources after the HTTP server closes.
If active connections remain at the deadline, call `server.closeAllConnections()`
after `server.close()`. The example below handles HTTP/1.1. HTTP/2 has its own
[session shutdown API](https://nodejs.org/api/http2.html#http2sessionclosecallback),
and upgraded connections such as WebSockets need their own cleanup.

## Try graceful and forced shutdown

Save the example as `server.cjs` or `server.mjs` and run it with Node.js. It
binds to loopback by default and logs its process ID. The timeout values are for
a service with small requests. `keepAliveTimeout` is raised to 10 seconds, above
the idle timeout you would give a proxy's upstream connections. The example
includes a response that stays open until the drain deadline. The first
<kbd>Ctrl</kbd>+<kbd>C</kbd> starts a graceful shutdown; a second
<kbd>Ctrl</kbd>+<kbd>C</kbd> exits immediately.

```cjs displayName="server.cjs"
const { createServer } = require('node:http');

const host = process.env.HOST ?? '127.0.0.1';
const port = Number(process.env.PORT ?? 8080);
const eventStreams = new Set();
let stopping = false;

const server = createServer(
  {
    headersTimeout: 10_000,
    requestTimeout: 30_000,
    connectionsCheckingInterval: 1_000,
    keepAliveTimeout: 10_000,
  },
  (req, res) => {
    if (stopping) {
      res.writeHead(503, {
        'Content-Type': 'text/plain; charset=utf-8',
        Connection: 'close',
      });
      res.end('Server is stopping\n');
      return;
    }

    res.once('finish', () => {
      // A draining connection can become idle after server.close() begins.
      if (stopping) setImmediate(() => server.closeIdleConnections());
    });

    switch (req.url) {
      case '/slow': {
        res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
        res.write('Started\n');
        const timer = setTimeout(() => res.end('Finished\n'), 5_000);
        res.once('close', () => clearTimeout(timer));
        break;
      }
      case '/stuck':
        res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
        res.write('Waiting for the drain deadline\n');
        break;
      case '/events':
        res.writeHead(200, {
          'Content-Type': 'text/event-stream',
          'Cache-Control': 'no-cache',
        });
        eventStreams.add(res);
        res.once('close', () => eventStreams.delete(res));
        res.write('data: connected\n\n');
        break;
      default:
        res.end(`Node.js received HTTP/${req.httpVersion}\n`);
    }
  }
);

function shutdown() {
  if (stopping) return;
  stopping = true;

  const deadline = setTimeout(() => {
    console.error('HTTP drain deadline reached');
    process.exitCode = 1;
    server.closeAllConnections();
  }, 8_000);
  deadline.unref();

  server.close(err => {
    clearTimeout(deadline);
    if (err) {
      console.error(err);
      process.exitCode = 1;
      return;
    }
    console.log('HTTP server closed');
    // Release other resources here, such as database connections.
  });

  for (const response of eventStreams) response.end();
}

server.once('error', err => {
  console.error(err);
  process.exitCode = 1;
});

server.listen(port, host, () => {
  console.log(
    `Listening on port ${server.address().port} (PID ${process.pid})`
  );
  // A second signal of the same kind uses the default handler and exits.
  process.once('SIGTERM', shutdown);
  process.once('SIGINT', shutdown);
});
```

```mjs displayName="server.mjs"
import { createServer } from 'node:http';

const host = process.env.HOST ?? '127.0.0.1';
const port = Number(process.env.PORT ?? 8080);
const eventStreams = new Set();
let stopping = false;

const server = createServer(
  {
    headersTimeout: 10_000,
    requestTimeout: 30_000,
    connectionsCheckingInterval: 1_000,
    keepAliveTimeout: 10_000,
  },
  (req, res) => {
    if (stopping) {
      res.writeHead(503, {
        'Content-Type': 'text/plain; charset=utf-8',
        Connection: 'close',
      });
      res.end('Server is stopping\n');
      return;
    }

    res.once('finish', () => {
      // A draining connection can become idle after server.close() begins.
      if (stopping) setImmediate(() => server.closeIdleConnections());
    });

    switch (req.url) {
      case '/slow': {
        res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
        res.write('Started\n');
        const timer = setTimeout(() => res.end('Finished\n'), 5_000);
        res.once('close', () => clearTimeout(timer));
        break;
      }
      case '/stuck':
        res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
        res.write('Waiting for the drain deadline\n');
        break;
      case '/events':
        res.writeHead(200, {
          'Content-Type': 'text/event-stream',
          'Cache-Control': 'no-cache',
        });
        eventStreams.add(res);
        res.once('close', () => eventStreams.delete(res));
        res.write('data: connected\n\n');
        break;
      default:
        res.end(`Node.js received HTTP/${req.httpVersion}\n`);
    }
  }
);

function shutdown() {
  if (stopping) return;
  stopping = true;

  const deadline = setTimeout(() => {
    console.error('HTTP drain deadline reached');
    process.exitCode = 1;
    server.closeAllConnections();
  }, 8_000);
  deadline.unref();

  server.close(err => {
    clearTimeout(deadline);
    if (err) {
      console.error(err);
      process.exitCode = 1;
      return;
    }
    console.log('HTTP server closed');
    // Release other resources here, such as database connections.
  });

  for (const response of eventStreams) response.end();
}

server.once('error', err => {
  console.error(err);
  process.exitCode = 1;
});

server.listen(port, host, () => {
  console.log(
    `Listening on port ${server.address().port} (PID ${process.pid})`
  );
  // A second signal of the same kind uses the default handler and exits.
  process.once('SIGTERM', shutdown);
  process.once('SIGINT', shutdown);
});
```

1. In a second terminal, run `curl -N http://127.0.0.1:8080/slow`. As soon as
   it prints `Started`, press <kbd>Ctrl</kbd>+<kbd>C</kbd> once in the server
   terminal. About five seconds later, the client receives `Finished` and the
   server exits.
2. Restart the server and run `curl -N http://127.0.0.1:8080/stuck`. After it
   prints its first line, press <kbd>Ctrl</kbd>+<kbd>C</kbd> once in the server
   terminal. After eight seconds, the server logs that the drain deadline was
   reached and exits with status 1, and curl reports an interrupted response.
3. Restart the server and run `curl -N http://127.0.0.1:8080/events`. After it
   prints `data: connected`, press <kbd>Ctrl</kbd>+<kbd>C</kbd> once in the
   server terminal. The server ends the stream, so curl exits normally, and the
   server exits without waiting for the deadline.

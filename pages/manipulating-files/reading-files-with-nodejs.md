---
authors: flaviocopes, MylesBorins, fhemberger, LaRuaNa, ahmadawais, clean99, benhalverson, dcavalcante
---

# Reading files with Node.js

Choose a file-reading API based on whether you need all the contents at once
and whether your program needs to keep doing other work while the file is read.

| If you need to…                                                       | Use                                |
| --------------------------------------------------------------------- | ---------------------------------- |
| Read a whole file in new code                                         | `readFile` from `node:fs/promises` |
| Read a whole file in code that already uses callbacks                 | `readFile` from `node:fs`          |
| Read a whole file when blocking the program is acceptable             | `readFileSync` from `node:fs`      |
| Read a file too large to load into memory or process it as it is read | `createReadStream` from `node:fs`  |

If you're unsure which API to use and the file fits comfortably in memory,
start with `readFile` from `node:fs/promises`.

For the whole-file examples, create a plain text file named `example.txt`
with the following contents.

```text
Hello from Node.js
```

Save each example as `read-file.mjs` for ES modules or `read-file.cjs` for
CommonJS. Run `node read-file.mjs` or `node read-file.cjs` from the directory
where you created the sample files. Node.js resolves the relative file path
from the current working directory.

## Read a whole file with promises

Use [`readFile` from `node:fs/promises`](https://nodejs.org/api/fs.html#fspromisesreadfilepath-options)
when you want the entire file and use `async`/`await`. While your code awaits
the read, Node.js can continue handling other work. Pass `'utf8'` to get a
string. Omit the encoding to get a `Buffer` with the file's bytes.

```mjs
import { readFile } from 'node:fs/promises';

try {
  const text = await readFile('example.txt', 'utf8');
  process.stdout.write(text);
} catch (err) {
  console.error(err.message);
  process.exitCode = 1;
}
```

```cjs
const { readFile } = require('node:fs/promises');

async function main() {
  const text = await readFile('example.txt', 'utf8');
  process.stdout.write(text);
}

main().catch(err => {
  console.error(err.message);
  process.exitCode = 1;
});
```

## Read a whole file with a callback

Use [`readFile` from `node:fs`](https://nodejs.org/api/fs.html#fsreadfilepath-options-callback)
if the surrounding code uses callbacks. The read is asynchronous. When it
finishes, Node.js calls your callback with the error as its first argument and
the file contents as its second argument. Check the error before using the
contents.

```mjs
import { readFile } from 'node:fs';

readFile('example.txt', 'utf8', (err, text) => {
  if (err) {
    console.error(err.message);
    process.exitCode = 1;
    return;
  }
  process.stdout.write(text);
});
```

```cjs
const { readFile } = require('node:fs');

readFile('example.txt', 'utf8', (err, text) => {
  if (err) {
    console.error(err.message);
    process.exitCode = 1;
    return;
  }
  process.stdout.write(text);
});
```

## Read a file synchronously

[`readFileSync`](https://nodejs.org/api/fs.html#fsreadfilesyncpath-options)
blocks the event loop until the read completes. It can be useful in a short
command-line script or when loading a small configuration file before a
server starts accepting requests. Use an asynchronous API inside a request
handler so other requests can keep moving while the file is read.

```mjs
import { readFileSync } from 'node:fs';

try {
  const text = readFileSync('example.txt', 'utf8');
  process.stdout.write(text);
} catch (err) {
  console.error(err.message);
  process.exitCode = 1;
}
```

```cjs
const { readFileSync } = require('node:fs');

try {
  const text = readFileSync('example.txt', 'utf8');
  process.stdout.write(text);
} catch (err) {
  console.error(err.message);
  process.exitCode = 1;
}
```

## Process a file in chunks

All three whole-file APIs load the entire file into memory.
[`createReadStream`](https://nodejs.org/api/fs.html#fscreatereadstreampath-options)
lets you process each chunk as it is read. Use a stream when the file might
be too large to hold in memory or when you can start processing it before
the whole file has been read.

Save this script as `create-example-log.mjs` in the same working directory.

```mjs
import { writeFileSync } from 'node:fs';

writeFileSync('example.log', 'INFO example\n'.repeat(10000));
```

Run the script to create `example.log` with 10,000 entries.

```bash
node create-example-log.mjs
```

The log is large enough for `createReadStream()` to read it in multiple
chunks. The example counts newline characters as each chunk is read and keeps
only the running total. Each entry in the sample ends with a newline, so the
program prints `Log entries: 10000`.

```mjs
import { createReadStream } from 'node:fs';

try {
  let entries = 0;
  const log = createReadStream('example.log', { encoding: 'utf8' });

  for await (const chunk of log) {
    for (const character of chunk) {
      if (character === '\n') entries += 1;
    }
  }

  console.log(`Log entries: ${entries}`);
} catch (err) {
  console.error(err.message);
  process.exitCode = 1;
}
```

```cjs
const { createReadStream } = require('node:fs');

async function main() {
  let entries = 0;
  const log = createReadStream('example.log', { encoding: 'utf8' });

  for await (const chunk of log) {
    for (const character of chunk) {
      if (character === '\n') entries += 1;
    }
  }

  console.log(`Log entries: ${entries}`);
}

main().catch(err => {
  console.error(err.message);
  process.exitCode = 1;
});
```

For more ways to process chunks or pass them to another stream, see
[How to use streams](/learn/modules/how-to-use-streams).

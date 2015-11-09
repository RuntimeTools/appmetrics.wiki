You will need the following installed and on your `PATH`:

* Python 2.7
* One of:
  * Node.js v0.10
  * Node.js v0.12
  * iojs v2
  * Node.js v4

You will also need a **compiler**:

* **On Windows**, Microsoft Visual Studio
* **On *NIX**, gcc toolchain

#### Minimum compiler versions for appmetrics 1.0.3

Node.js version | AIX     | Linux Intel | Max OS X | Linux ppc be* | Linux ppc le*  | Linux Z/390 | Windows
----------------|---------|-------------|----------|---------------|----------------|-------------|--------
v0.10           | gcc 4.6 | gcc 4.4     | gcc 4.2  | gcc 4.4       | gcc 4.8        | gcc 4.4     | MSVS 2012
v0.12           | gcc 4.6 | gcc 4.4     | gcc 4.2  | gcc 4.4       | gcc 4.8        | gcc 4.4     | MSVS 2012
v2              | gcc 4.8 | gcc 4.4     | gcc 4.2  | -             | -              | -           | MSVS 2012
v4              | gcc 4.8 | gcc 4.8     | gcc 4.8  | gcc 4.8       | gcc 4.8        | gcc 4.8     | MSVS 2012

\* be = big endian, le = little endian
On Windows, you will need to use the MS Visual Studio 2012/2013 compiler (to build against msvcr120.dll / msvcp120.dll) for compatibility with the Health Center agent core binaries. If you do not, then the Node.js process will probably crash when appmetrics starts.

On *NIX, you will need gcc toolchain version 4.8 to build for Node.js v4.
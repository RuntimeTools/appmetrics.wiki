*Clone from github*

    git clone https://github.com/RuntimeTools/appmetrics

You now have latest dev code. To change to the latest release:

    git checkout latest-release

To build inside the source tree (without downloading Health Center core binaries):

    npm install node-gyp nan@1.8.4
    node_modules/.bin/node-gyp configure rebuild

To build and install (and run install scripts), go up a level and install the project directory:

    cd ..
    npm install ./appmetrics

*Install direct from github*
Latest release: `npm install git+https://github.com/RuntimeTools/appmetrics#latest-release`
Latest dev: `npm install git+https://github.com/RuntimeTools/appmetrics`
# Workflows

### Where to register a security issue

Go see the spreadsheet named "B2SHARE software security issues" in the shared Google drive directory and follow the instructions in it.

# Code

### How to work on the web UI 

1. Have a b2share v2 installation: run `devenv/run_demo.sh` in one terminal window
2. Open another terminal window and go to the b2share installation directory, and into the `webui` directory: `workon b2share-evolution && cdvirtualenv src/b2share/webui`
3. Run this command: `node_modules/webpack/bin/webpack.js --config webpack.config.devel.js -dw`

Changing one .jsx file now automatically updates the visible html in the browser
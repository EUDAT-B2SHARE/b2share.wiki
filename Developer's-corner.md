### How to work on the web UI 

1. Have a b2share v2 installation: run `devenv/run_demo.sh`
2. Go to the b2share installation directory, and into the `webui` directory: `workon b2share && cdvirtualenv src/b2share/webui`
4. Run this command: `node_modules/webpack/bin/webpack.js -dw`
## Step-By-Step Instructions
Instructions for myself as I'm the only one who can publish changes to NPM:
- Download [Subtitle Database](https://drive.google.com/drive/u/0/folders/1bVusniIIN6GpuOCi7CwZBOerckkD3hXR) into `~/Documents`
- Upgrade `version` in `package.json`
- `npm i`
- `mkdir umd`
- `sudo npm i -g browserify uglify-js`
- `npm run build`
- `npm run minify`
- `npm run test`
- Push changes to GitHub
- Test in the [browser](https://github.com/gignupg/Detect-File-Encoding-And-Language/tree/main/tests/browser/browser-test)
- `npm publish`

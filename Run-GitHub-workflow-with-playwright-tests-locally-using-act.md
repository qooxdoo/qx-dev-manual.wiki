### Install act

https://github.com/nektos/act#installation

### Use original GitHub Runner (18GB) instead of the trimmed-down shipped one
```shell script
pull nektos/act-environments-ubuntu:18.04
act -P ubuntu-18.04=nektos/act-environments-ubuntu:18.04
```

Use Playwright in your workflow like so:

```shell script
name: Build, Test and Deploy
on:
  # run when the master branch is updated
  push:
    branches:
      - master

jobs:
  build-and-deploy:
    runs-on: ubuntu-18.04
    if: "!(github.event.head_commit && contains(github.event.head_commit.message, 'ci skip'))"
    steps:
      - name: Checkout
        uses: actions/checkout@v2
        with:
          persist-credentials: false

      - name: Install Playwright Dependencies
        uses: microsoft/playwright-github-action@v1

      - name: Install NPM Dependencies
        run: npm install @qooxdoo/compiler playwright --no-save --no-package-lock

      - name: Build API Viewer
        run:  npx qx compile --target=build -v --clean

      - name: Run Tests
        run: |
          (npx qx serve -t=build & ) | while read output; do
            echo "$output"
            if [[ $output == *"Web server started"* ]]; then break; fi;
          done
          node browser-tests.js

      - name: Deploy API Viewer
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./compiled/build

```

browser.tests.js:
```javascript

// Test application in headless Chrome and Firefox
// see https://github.com/microsoft/playwright/blob/master/docs/api.md

const playwright = require('playwright');
const assert = require('assert').strict;
const process = require('process');

let nodes = ["Packages", "data", "ui"];



(async () => {
  try {
    for (const browserType of ['chromium', 'firefox' /*, 'webkit'*/]) {
      console.info("Running test in " + browserType);
      const launchArgs = {
        args: ['--no-sandbox', '--disable-setuid-sandbox']
      };
      const browser = await playwright[browserType].launch(launchArgs);
      const context = await browser.newContext();
      const page = await context.newPage();
      page.on("pageerror", exception => {
        console.error("Error on page " + page.url());
        throw exception;
      });
      await page.goto('http://localhost:8080');
      let url = page.url();
      for (const node of nodes) {
        console.info(` >>> Clicking on node '${node}'`);
        await page.click(`.qx-main >> text=${node}`);
        for (let i=0; i<10; i++) {
          await page.keyboard.press("ArrowDown");
          await page.waitForTimeout(500);
          // assert that url hash has changed
          assert.notEqual(page.url(), url);
          url = page.url();
          console.log( " - " + url);
        }
      }
      await browser.close();
    }
  } catch (e) {
    console.error(e);
    process.exit(1);
  }
})();
```
- `npm init`
- `npm install --save-dev standard` // install locally and save dep/version in package.json as a devDependency
- add `"lint": "standard"` in `package.json`'s scripts
- try `npm run lint`, `npm run` to list all scripts
- `npm i -D chokidar-cli`
- add `"watch": "chokidar '**/*.js' -c 'npm run lint'"` in `package.json`'s scripts

```json
{
  "name": "curs",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "lint": "standard && echo 'All good!'",
    "watch": "chokidar '**/*.js' -c 'npm run lint'",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "chokidar-cli": "^1.2.0",
    "standard": "^7.1.2"
  }
}
```

[Semver](http://semver.org/)

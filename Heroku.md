NB: If you are using **OpenSuse**, select the 'Standalone' version when downloading Heroku's Toolbelt.
- [ ] follow guide https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction
- [ ] make sure your `package.json` specifies that your app require node 6 https://github.com/dasilvacontin/mog-2016/blob/solution/package.json#L37-L39
- [ ] make sure you set the env var `NPM_CONFIG_PRODUCTION` to `false` so that devDependencies are installed in Heroku's slug/package generation step http://stackoverflow.com/questions/22954782/install-devdependencies-on-heroku
- [ ] make sure you are using the `PORT` environment variable provided by Heroku https://github.com/dasilvacontin/mog-2016/blob/solution/src/server.js#L32-L35

## Deploying from non-master branch to Heroku
- `git push heroku <your-branch-name>:master`
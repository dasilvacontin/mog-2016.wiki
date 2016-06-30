NB: If you are using **OpenSuse**, select the 'Standalone' version when downloading Heroku's Toolbelt.
- [ ] follow guide https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction
- [ ] make sure your `package.json` specifies that your app require node 6 https://github.com/dasilvacontin/mog-2016/blob/solution/package.json#L37-L39
- [ ] make sure you have a `start` script that installs the devdependencies, generates a build, and starts your server: https://github.com/dasilvacontin/mog-2016/blob/solution/package.json#L10
- [ ] make sure you are using the `PORT` environment variable provided by Heroku https://github.com/dasilvacontin/mog-2016/blob/solution/src/server.js#L32-L35

## Deploying from non-master branch to Heroku
- `git push heroku <your-branch-name>:master`
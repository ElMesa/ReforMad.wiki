
$ heroku config:add BUILDPACK_URL=https://github.com/mbuchetics/heroku-buildpack-node
$ heroku config:set NODE_ENV=production
```

Setup grunt config for heroku buildpack

/Gruntfile
```javascript
  //...
    grunt.registerTask('heroku:production',[
    'build'
  ]);
  //...
```
Make sure there's at least one dyno running

* Info sources:

    * http://stackoverflow.com/questions/9970151/heroku-error-h14-no-web-processes-running

    * http://stackoverflow.com/questions/13011881/node-js-simple-app-not-working-on-heroku

```bash
$ cd $REFORMAD_HOME
$ heroku ps:scale web=1    #Here web references Procfile "web:" line (the web process)
```
Include Bower install on deploy through npm post install script

```bash
$ cd $REFORMAD_HOME
$ npm install bower --save

/package.json

```json
{
  ...,
  "scripts": {
    ...
    "postinstall": "node node_modules/bower/bin/bower install"
  }
}
```

**DISCLAIMER**

Grunt and Bower installed as standard dependencies, not as dev-depencies.

That's not desirable for production, but for the sake simplicity is done that way
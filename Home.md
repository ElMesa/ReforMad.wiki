Welcome to the ReforMad wiki!

# Create app

Yeoman angular generator

* [TODO] Put references to yeoman install and angular generator install

```bash
    $ yo angular
```

Add git

* [TODO] Put references to git install

```bash
    $ git init
```

# DevSetup - Heroku
Info sources:
* http://www.sitepoint.com/deploying-yeomanangular-app-heroku/
* https://github.com/heroku/node-js-getting-started

Add express to proyect

```bash
    $ npm install express --save
```

Generate web serving with Express

/web.js
```javascript
  var express = require('express');
  var app = express();

  app.use(express.static(__dirname + '/dist')); 
  app.listen(process.env.PORT || 5000);
```

Tell heroku to launch the web server

/Procfile

    web: node web.js

Add heroku grunt support

* ¿Why? Yeoman angular builds the app with grunt, and specific setup is needed to use grunt

* Info sources

    * https://github.com/mbuchetics/heroku-buildpack-nodejs-grunt

```bash
$ cd $REFORMAD_HOME
$ npm install grunt-cli --save-dev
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
```
{
  ...,
  "scripts": {
    ...
    "postinstall": "node node_modules/bower/bin/bower install"
  }
}
```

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
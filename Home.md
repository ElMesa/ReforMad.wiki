Welcome to the ReforMad wiki!

# DevSetup - Heroku

From: http://www.sitepoint.com/deploying-yeomanangular-app-heroku/

    $ npm install gzippo express --save

/web.js
```javascript
  var gzippo = require('gzippo');
  var express = require('express');
  var app = express();
 
  app.use(express.logger('dev'));
  app.use(gzippo.staticGzip("" + __dirname + "/dist"));
  app.listen(process.env.PORT || 5000);
```
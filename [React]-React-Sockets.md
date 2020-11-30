Inicie creando una aplicación con express: `express --no-view reactive`.

Ingrese a la carpeta de la aplicación e instale dependencias (`npm install`). 

En la carpeta de la aplicación ejectute `npx create-react-app front`.

En el package.json del back cambie `"start": "node ./bin/www"` por `"start": "nodemon ./bin/www"`.

Modifique el archivo app.js así:

```javascript
var express = require('express');
var path = require('path');
var cookieParser = require('cookie-parser');
var logger = require('morgan');

var moviesRouter = require('./routes/movies');

var app = express();

app.use(logger('dev'));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
app.use(cookieParser());
app.use(express.static(path.join(__dirname, 'front/build')));

app.use('/api/movies', moviesRouter);

module.exports = app;
```




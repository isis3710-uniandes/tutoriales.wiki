## Sequelize

[Sequelize](https://sequelize.org/) es un ORM de Node.js basado en promesas para Postgres, MySQL, MariaDB, SQLite y Microsoft SQL Server. 

En este tutorial integraremos Sequelize y Express.

Cree una nueva aplicación con express-generator: `express --no-view --git expressapi`.

Ingrese a la carpeta `expressapi` e instale las dependencias: `npm install`

Edite el archivo `package.json` y modifique la línea 6 así: `"start": "nodemon ./bin/www"`.

Inicie la aplicación con `npm start`.

Instale sequelize, sqlite3 y Joy

```
npm install --save sequelize
npm install --save sqlite3
npm install --save joi
```

Cree un nuevo archivo `lib/sequelize.js` para configurar la conexión a la base de datos: 

```javascript
const { Sequelize } = require("sequelize");

const sequelize = new Sequelize("database", "", "", {
  dialect: "sqlite",
  storage: "./database/database.sqlite",
});

sequelize.authenticate().then(() => {
  console.log("Authenticated!");
});

module.exports = sequelize;
```


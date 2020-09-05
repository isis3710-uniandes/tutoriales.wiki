### Herramientas

-Instalar el módulo mongodb con el comando `npm install mongodb --save`.

-Instalar MongoBD (https://www.mongodb.com/download-center/community).

-Instalar Mongo Compass (https://www.mongodb.com/products/compass).

### Importar un JSON a una colección

Desde una consola ingresar el siguiente comando:

`mongoimport --db basededatos --collection coleccion --file .\archivo.json --jsonArray`

### Conexión a la base de datos dede Node.js

```javascript
const MongoClient = require('mongodb').MongoClient;

// De estar disponible, se toma el valor de la variable de entorno:
const url = process.env.DB || 'mongodb://localhost:27017/';

// Esta variable almacenará la conexión a la base de datos. Tengan presente que es una promesa.
let conn = MongoClient.connect( url,  {useNewUrlParser: true, useUnifiedTopology: true });
```

## Operaciones CRUD en MongoDB

### Crear un documento en una colección

```javascript
conn.then(client=>{
    client.db("Population").collection("cities").find({}).toArray((err, data)=>{
        console.log(data);
    });
});
```

### Consultar un documento en una colección

```javascript
conn.then(client=>{
    client.db("Population").collection("cities").find({}).toArray((err, data)=>{
        console.log(data);
    });
});
```
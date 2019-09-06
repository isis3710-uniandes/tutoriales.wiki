### Herramientas

-Instalar el módulo mongodb con el comando `npm install mongodb --save`.

-Instalar MongoBD (https://www.mongodb.com/download-center/community).

-Instalar Mongo Compass (https://www.mongodb.com/products/compass).

### Importar un JSON a una colección

Desde una consola ingresar el siguiente comando:

`mongoimport --db population --collection countries --file .\countriesall.json --jsonArray`

### Conexión a la base de datos dede Node.js

```javascript
const MongoClient = require('mongodb').MongoClient;

var conn = MongoClient.connect('mongodb://localhost:27017/',  {useNewUrlParser: true, useUnifiedTopology: true });

conn.then(client=>{
    client.db("Population").collection("cities").find({}).toArray((err, data)=>{
        console.log(data);
    });
});

```


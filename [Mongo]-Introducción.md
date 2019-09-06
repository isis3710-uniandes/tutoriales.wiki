### Herramientas

-Instalar el módulo mongodb con el comando `npm install mongodb --save`.

-Instalar MongoBD (https://www.mongodb.com/download-center/community).

-Instalar Mongo Compass (https://www.mongodb.com/products/compass).

### Conexión a la base de datos

```javascript
const MongoClient = require('mongodb').MongoClient;

var conn = MongoClient.connect('mongodb://localhost:27017/',  {useNewUrlParser: true, useUnifiedTopology: true });

conn.then(client=>{
    client.db("Population").collection("cities").find({}).toArray((err, data)=>{
        console.log(data);
    });
});

```
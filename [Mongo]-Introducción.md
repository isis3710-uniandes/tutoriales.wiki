### Herramientas

-Instalar el módulo mongodb con el comando `npm install mongodb --save`.

-Instalar MongoDB (https://www.mongodb.com/download-center/community).

-Instalar Mongo Compass (https://www.mongodb.com/products/compass).

### Importar un JSON a una colección

Desde una consola ingresar el siguiente comando:

`mongoimport --db basededatos --collection coleccion --file .\archivo.json --jsonArray`

## Cómo usar MongoDB desde Node.js:

### Preparar la conexión

Una vez se haya instalado MongoDB en el proyecto, el primer paso es preparar la conexión. Para ello, se hace uso de MongoClient y la URL donde se hospeda nuestro MongoDB. Para el desarrollo local, MongoDB usa por defecto el puerto 27017. No obstante, en los proyectos de este curso se espera que sus bases de datos se encuentren desplegadas en la nube. Ver [Mongo Atlas](https://www.mongodb.com/cloud/atlas). Adicionalmente, es buena práctica tener la URL de la base de datos como una [variable de entorno](https://www.npmjs.com/package/dotenv), esto con el fin de evitar que sea publicada en GitHub o simplemente que otras persona la vean.

```javascript
const MongoClient = require('mongodb').MongoClient;
const url = 'mongodb://localhost:27017/';

// Esta variable almacenará la conexión a MongoDB. Tengan presente que es una promesa.
const conn = MongoClient.connect( url,  {useNewUrlParser: true, useUnifiedTopology: true });
```

### Insertar un documento

```javascript
conn.then( client => {
    client.db('Population')
      .collection('cities')
      .insertOne( { name: 'Medellín' } )
      .finally(() => client.close());
});
```

### Obtener los documentos de una colección

```javascript
conn.then( client => {
    client.db('Population')
      .collection('cities')
      .find({}) // El JSON vacío indica que se están pidiendo todos los documentos
      .toArray((err, data) => {
        console.log(data);
    });
});
```
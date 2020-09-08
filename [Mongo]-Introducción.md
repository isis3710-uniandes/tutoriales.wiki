## Herramientas

- Instalar el módulo mongodb con el comando `npm install mongodb --save`.

- Instalar MongoDB (https://www.mongodb.com/download-center/community).

- Instalar Mongo Compass (https://www.mongodb.com/products/compass).

### Importar un JSON a una colección

Desde una consola ingresar el siguiente comando:

`mongoimport --db basededatos --collection coleccion --file .\archivo.json --jsonArray`

## ¿Qué es MongoDB?
[MongoDB](https://www.mongodb.com/) es una poderosa base de datos no SQL de propósito general orientada a documentos. Almacena sus documentos en un formato [BSON](https://www.mongodb.com/json-and-bson) que puede ser interpretado fácilmente como un JSON desde JavaScript. Una de las razones de [por qué MongoDB es tan popular](https://www.mongodb.com/blog/post/why-mongodb-popular) es gracias a su alta escalabilidad.

## Usando MongoDB desde Node.js:

### Preparar la conexión

Una vez se haya instalado MongoDB en el proyecto de Node.js bajo sus dependencias (--save) el primer paso será preparar la conexión. Esta será necesaria para todas las demás operaciones. Para ello, se requiere un MongoClient y la URL en donde se encuentra su MongoDB. Para el desarrollo local, MongoDB usa por defecto el puerto 27017, pero para MongoDBs desplegadas en la nube ([Mongo Atlas](https://www.mongodb.com/cloud/atlas)) se debe usar la URL allí especificada. Es buena práctica usar esta URL como una [variable de entorno](https://www.npmjs.com/package/dotenv) con el fin de evitar de que por error sea publicada en GitHub y que personas externas se aprovechen de esto.

```javascript
const MongoClient = require('mongodb').MongoClient;
const url = 'mongodb://localhost:27017/';

// Esta variable almacenará la conexión a MongoDB.
// Tenga presente que es una promesa que deberá ser resuelta.
const conn = MongoClient.connect( url,  {useNewUrlParser: true, useUnifiedTopology: true });
```
### Algunas operaciones CRUD:

#### Insertar un documento

```javascript
conn.then((client) => {
    client.db("Population")
      .collection("cities")
      .insertOne({ name: "Medellín" }) // Si no se provee un ID, este será generado automáticamente
      .finally(() => client.close()); // Es buena práctica de seguridad cerrar la conexión al final de cada operación
});
```

#### Obtener documentos de una colección

```javascript
// Obtiene todos los documentos de la colección cities
conn.then((client) => {
    client.db("Population")
      .collection("cities")
      .find({}) // El JSON vacío indica que se están pidiendo todos los documentos
      .toArray((err, data) => {
        console.log(data);
    }).finally(() => client.close());
});
```

#### Actualizar un único documento
En este ejemplo se modifica un único documento: el que tiene el ID «idgenerico123». Para trabajar con IDs en MongoDB desde Node.js es necesario importar y usar «ObjectID». La documentación completa sobre filtros y cambios para la función updateOne la puede encontrar [aquí](https://docs.mongodb.com/drivers/node/fundamentals/crud/write-operations/change-a-document).

```javascript
const ObjectID = require("mongodb").ObjectID;

// Modifica el atributo name de un documento específico
conn.then((client) => {
    client.db("Population")
      .collection("cities")
      .updateOne(
        { _id: new ObjectID("idgenerico123") }, // Filtro al documento que queremos modificar
        { $set: { name: "Envigado" } } // El cambio que se quiere realizar
      )
      .finally(() => client.close())
    });
```
* Si se usa updateOne con un filtro que haga match con más de un documento, MongoDB sólo modificará el primero. Para modificar varios documentos simultáneamente puede usar la función [updateMany()](https://docs.mongodb.com/drivers/node/usage-examples/updateMany).

#### Eliminar un documento:

```javascript
// Elimina el primer documento que cumpla con tener entre 8.000.000 y 10.000.000 habitantes.
conn.then((client) => {
    client.db("Population")
      .collection("cities")
      .deleteOne(
        { population: { $gt: 8000000, $lt: 10000000 } }
      )
      .finally(() => client.close())
    });
```
* De manera similar como sucede con updateOne, deleteOne sólo eliminará el primer documento que cumpla la consulta indicada. Para eliminar varios documentos simultáneamente puede usar la función [deleteMany()](https://docs.mongodb.com/drivers/node/usage-examples/deleteMany).

## Documentación adicional

Esta wiki fue una breve introducción de lo que se puede realizar con el driver de MongoDB para Node.js. Para conocer la documentación oficial visite https://docs.mongodb.com/drivers/node/.
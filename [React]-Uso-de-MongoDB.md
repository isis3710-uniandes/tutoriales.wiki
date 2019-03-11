Para conectarse con MongoDB desde React puede optar por crear una función `connect` que recibe como parámetro un `callback`. De este modo, cada vez que tenga una conexión exitosa con la base de datos puede ejectuar una función determinada.

Antes de implementar la función, debe hacer la instalación del módulo mongodb (`npm install mongodb --save`).

```javascript
function connect(callback){

  const MongoClient = require("mongodb").MongoClient;
  const url = "mongodb://localhost:27017";
  const client = new MongoClient(url, {useNewUrlParser: true });

  client.connect(errClient=>{
    if(errClient!==null) 
      console.log("Error while connecting to mongodb: ", errClient);  
    
    const db = client.db("dbEmploymentApp");

    const collection = db.collection("joboffers");

    callback(client, collection);

  });
}
```

La función anterior se está conectando a un servidor de bases de datos Mongo que está instalado en el equipo local y que escucha peticiones en el puerto 27017.

Si la conexión es exitosa, se selecciona la base de datos denominada `dbEmploymentApp`, y luego se selecciona la colección `joboffers`.

Finalmente, al callback se le pasan como parámetros la conexión cliente (esto es importante para cerrar la conexión luego de utilizarla), y la colección que en este caso contiene las ofertas de trabajo.

El código que se presenta a continuación se encarga de obtener todas las ofertas de trabajo de la BD, de convertirlas en un array y de pasar el resultado como parámetro de un callback.

```javascript
function getJobOffers(callback){
  connect( (client, collection) =>{
    collection.find({}).toArray(function(errDatabase, docs) {
      if(errDatabase!==null)
        console.log("Error while getting the collection", errDatabase);
      callback(docs);
      client.close();
    });
  });
}
```
## Reto No. 1

Modifique el archivo `routes\index.js` para que cuando el cliente haga una petición GET de la forma http://localhost:3001/jobOffer, el servidor le envíe como resultado las ofertas de trabajo almacenadas en la colección de la BD.

```
router.get('/jobOffer', function(req, res) {
  //Incluya acá la conexión a la BD, obtenga la colección y retorne un JSON a la vista
}); 
```

## Reto No. 2

Modifique el archivo `routes\index.js` para que cuando el cliente haga una petición POST de la forma http://localhost:3001/jobOffer, el servidor cree una nueva oferta de trabajo en la BD.

```
router.post('/createOffer', function(req, res) {
  //Incluya acá la conexión a la BD, obtenga los parámetros, guarde la oferta en la BD y retorne un mensaje al cliente. 
});
```
## Herramientas

* Instalar el módulo mongodb (`npm install mongodb --save`).

* Instalar MongoBD (https://www.mongodb.com/download-center/community).

* Instalar Mongo Compass (https://www.mongodb.com/products/compass).

## Procedimiento

Para conectarse con MongoDB desde React puede optar por crear un módulo que se encarge de gestionar la conexión y de realizar las operaciones necesarias.

Para ello, en el directorio raiz del proyecto back cree una carpeta `lib` y dentro de ella cree el archivo `connection.js`.

En este archivo defina una función `connect` que recibe como parámetro un `callback`. De este modo, cada vez que tenga una conexión exitosa con la base de datos puede ejectuar una función determinada.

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

La función anterior se está conectando a un servidor Mongo que está instalado en el equipo local y que escucha peticiones en el puerto 27017.

Si la conexión es exitosa, se selecciona la base de datos denominada `dbEmploymentApp`, y luego se selecciona la colección `joboffers`.

Finalmente, al callback se le pasan como parámetros la conexión cliente (esto es importante para cerrar la conexión luego de utilizarla), y la colección, que en este caso contiene las ofertas de trabajo.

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

No olvide al final del archivo connection.js exportar los métodos que ha creado:

```
module.exports = { connect, getJobOffers}; 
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
router.post('/jobOffer', function(req, res) {
  //Incluya acá la conexión a la BD, obtenga los parámetros, guarde la oferta en la BD y retorne un mensaje al cliente. 
});
```

Para completar el Reto No. 2, es importante hacer lo siguiente:

* Crear un nuevo componente de React que se encargue de mostrar un formulario para ingresar las nuevas ofertas de trabajo

Esta es una posible alternativa para construir el formulario:

```html
<form onSubmit={this.handleSubmit}>
  <label>
      Name:
      <input type="text" name="name"  onChange={this.handleChange} />
  </label>
  <label>
      Company:
      <input type="text" name="company" onChange={this.handleChange} />
  </label>
  <label>
      Salary:
      <input type="text" name="salary" onChange={this.handleChange} />
  </label>
  <label>
      City:
      <input type="text" name="city" onChange={this.handleChange} />
  </label>
  <input type="submit" value="Submit" />
</form>
```

A continuación se indica el código para los métodos `handleChange` y `handleSubmit`. 

```javascript

handleChange = (event) => {
  const target = event.target;
  const value = target.type === 'checkbox' ? target.checked : target.value;
  const name = target.name;
  this.setState({
    [name]: value
  });
}


handleSubmit = (event) => {
  fetch("/jobOffer", {
    method: 'POST',
    headers: {
      'Accept': 'application/json',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(this.state)
    }).then(res=>{
      this.props.action();
    });

    event.preventDefault();
}
```

El método `handleChange` se encarga de ir almacenando en el objeto `State`, los valores de cada campo del formulario. 

El evento `handleSubmit` se encarga de enviar al endpoint `/jobOffer` los valores capturados por el formulario y almacenados en el objeto `state`. Una vez se ha realizado el envío, se llama al método action, el cual es una propiedad del componente padre de `JobPost`, que en este caso es el componente `JobsList`. Por tanto se debe incluir en el archivo `jobsList.js`, en la línea donde se inserta el componente `JobPost` un atributo `action` con el siguiente valor: `<JobPost action={this.componentDidMount.bind(this)}/>`. De este modo, cada vez que se inserte una nueva oferta de trabajo desde el formulario de creación de ofertas, la lista se actualizará en consecuencia.





### Herramientas

-Instalar el módulo mongodb (npm install mongodb --save).

-Instalar MongoBD (https://www.mongodb.com/download-center/community).

-Instalar Mongo Compass (https://www.mongodb.com/products/compass).

### Conexión a la base de datos

```javascript
var conn = MongoClient.connect('mongodb://localhost:27017/',  {useNewUrlParser: true, useUnifiedTopology: true });
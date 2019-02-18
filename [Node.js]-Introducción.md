Node.js habilita al desarrollador para crear aplicaciones del lado del servidor usando el lenguaje de programación JavaScript. Es un entorno de ejecución multiplataforma de código abierto y puede descargarse directamente desde la [página oficial](https://nodejs.org/es/download/).

Similar a un proyecto frontend desarrollado en JavaScript, los archivos deben tener extensión `.js`. Cree una carpeta en cualquier ubicación de su computador y posteriormente copie y pegue el siguiente fragmento de código en un archivo llamado `server.js`.

```javascript
// Importa el módulo http para la creación del servidor
var http = require('http');

// Crea una nueva instancia del servidor
http.createServer(function (req, res) {

  // Encabezado de la respuesta por defecto del servidor
  res.writeHead(200, {'Content-Type': 'text/html'}); 
  
  // Contenido de la respuesta por defecto del servidor
  res.end('Hello World!');

}).listen(8080); // Puerto que usará el servidor para escuchar las solicitudes
```
Este y todos los demás fragmentos de código se encuentran disponibles en el actual repositorio.

Para iniciar el servidor abra una nueva línea de comandos y diríjase a la carpeta que acaba de crear. Posteriormente, ejecute el siguiente comando: `node server.js`. Si no se muestra ningún error en la línea de comandos, podrá realizar una petición al servidor desde cualquier navegador mediante la URL [http://localhost:8080/](http://localhost:8080/).

Este tutorial se divide en varias secciones en las cuales se describen y ejemplifican algunos de los elementos más importantes de Node.js. Al final de cada sección se plantea un pequeño reto el cuál deberá ser resuelto a partir de lo aprendido hasta el momento. Las secciones son:

* [Funcionalidades Básicas](%5BNode.js%5D-Funcionalidades-Básicas)
* [Servicios Web RESTful](%5BNode.js%5D-Servicios-Web-RESTful)
* [Persistencia](%5BNode.js%5D-Persistencia)

Toda la documentación del entorno de ejecución puede ser encontrada en la [página oficial](https://nodejs.org/es/docs/).
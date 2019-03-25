Este tutorial se encuentra desarrollado para Node.js y el código fuente se encuentra disponible [aquí](https://github.com/isis3710-uniandes/tutoriales/tree/master/node/jwt). Si tiene algún aspecto de este tutorial no es claro, puede dirigirse a la fuente original en el siguiente [link](https://medium.com/dev-bits/a-guide-for-adding-jwt-token-based-authentication-to-your-single-page-nodejs-applications-c403f7cf04f4).

JWT es un estándar para compartir información entre un cliente y un servidor de forma segura. El mecanismo de trabajo es el siguiente:
-  El cliente realiza una solicitud de autenticación al servidor enviando, en la mayoría de los casos, un usuario y una contraseña.
- El servidor valida que los datos de autenticación coincidan con sus registros, genera un token y lo retorna al usuario en forma de cadena de texto.
- El cliente debe asegurarse de almacenar ese token para futuras solicitudes a través de mecanismos como local storage o session storage.
- En futuras solicitudes, el servidor verificará que el token proporcionado por el cliente coincida con el generado previamente durante la etapa de login.

Para integrar JWT en su aplicación Node.js lo primero que debe hacer es instalar el paquete `jsonwebtoken` mediante NPM. 

Seguido a esto, en un ambiente real, debe crear una variable de entorno la cual debe contener una secret key única que será usada para la generación y validación de tokens. En este tutorial, por facilidad almacenaremos las secret key en un archivo dentro de la aplicación llamado `config.js`:

```javascript
module.exports = {
  secret: 'uniandesisiswebjwt'
};
```

Se debe crear otro archivo llamado `middleware.js` el cual tendrá como función principal verificar que el token enviado por el usuario si coincida con el generado durante la fase de login:

```javascript
let jwt = require( 'jsonwebtoken' );
const config = require( './config.js' );

// Función encargada de realizar la validación del token y que es directamente consumida por server.js
let checkToken = ( req, res, next ) => {
  
  // Extrae el token de la solicitud enviado a través de cualquiera de los dos headers especificados
  // Los headers son automáticamente convertidos a lowercase
  let token = req.headers[ 'x-access-token' ] || req.headers[ 'authorization' ];
  
  // Si el token incluye el prefijo 'Bearer ', este debe ser removido
  if( token.startsWith( 'Bearer ' ) ) {
    token = token.slice( 7, token.length );
  }

  // Si existe algún valor para el token, se analiza
  // de lo contrario, un mensaje de error es retornado
  if( token ) {

    // Llama la función verify del paquete jsonwebtoken que se encarga de realizar la validación del token con el secret proporcionado
    jwt.verify( token, config.secret, ( err, decoded ) => {
      
      // Si no pasa la validación, un mensaje de error es retornado
      // de lo contrario, permite a la solicitud continuar
      if( err ) {
        return res.json( {
          success: false,
          message: 'Token is not valid'
        } );
      } else {
        req.decoded = decoded;
        next();
      }
    } );

  } else {
    
    return res.json( {
      success: false,
      message: 'Auth token is not supplied'
    } );

  }

};

module.exports = {
  checkToken: checkToken
}
```

La parte más importante del script anterior es la línea `jwt.verify( token, config.secret, ( err, decoded ) => { ... }`. En esta `jsonwebtoken` recibe como parámetro el token enviado por el usuario y la secret key especificada, en este caso en el script `config.js`. Si la verificación del token es exitosa, la función callback deberá incluir el llamado a la función `next()` indicándole a la aplicación que la solicitud para ese cliente debe continuar.

Finalmente, se crea la aplicación principal dentro del archivo `server.js`:

```javascript
const express = require( 'express' );
const bodyParser = require( 'body-parser' );
let jwt = require( 'jsonwebtoken' );
let config = require( './config' );
let middleware = require( './middleware' );

// Clase encargada de la creaciíon del token
class HandlerGenerator {

  login( req, res ) {
    
    // Extrae el usuario y la contraseña especificados en el cuerpo de la solicitud
    let username = req.body.username;
    let password = req.body.password;
    
    // Este usuario y contraseña, en un ambiente real, deben ser traidos de la BD
    let mockedUsername = 'admin';
    let mockedPassword = 'password';

    // Si se especifico un usuario y contraseña, proceda con la validación
    // de lo contrario, un mensaje de error es retornado
    if( username && password ) {

      // Si los usuarios y las contraseñas coinciden, proceda con la generación del token
      // de lo contrario, un mensaje de error es retornado
      if( username === mockedUsername && password === mockedPassword ) {
        
        // Se genera un nuevo token para el nombre de usuario el cuál expira en 24 horas
        let token = jwt.sign( { username: username },
          config.secret, { expiresIn: '24h' } );
        
        // Retorna el token el cuál debe ser usado durante las siguientes solicitudes
        res.json( {
          success: true,
          message: 'Authentication successful!',
          token: token
        } );

      } else {
        
        // El error 403 corresponde a Forbidden (Prohibido) de acuerdo al estándar HTTP
        res.send( 403 ).json( {
          success: false,
          message: 'Incorrect username or password'
        } );

      }

    } else {

      // El error 400 corresponde a Bad Request de acuerdo al estándar HTTP
      res.send( 400 ).json( {
        success: false,
        message: 'Authentication failed! Please check the request'
      } );

    }

  }

  index( req, res ) {
    
    // Retorna una respuesta exitosa con previa validación del token
    res.json( {
      success: true,
      message: 'Index page'
    } );

  }

}

// Punto de entrada del servidor
function main () {

  // Especifica el tipo de aplicación, instacia el objeto encargado de la generación del token y el puerto del servidor 
  let app = express();
  let handlers = new HandlerGenerator();
  const port = process.env.PORT || 8000;

  // Indica los submodulos externos a ser usados por express
  app.use( bodyParser.urlencoded( { extended: true } ) );
  app.use( bodyParser.json() );

  // Especifica las rutas/endpoints de la aplicación junto con la lógica que deben procesar
  // Para el método GET, se especifica una cadena de handlers, handlers.index no se ejecutará a menos que la repuesta de middleware.checkToken sea exitosa
  app.post( '/login', handlers.login );
  app.get( '/', middleware.checkToken, handlers.index );

  // Indica el puerto por el que el servidor debe escuchar las solicitudes
  app.listen( port, () => console.log( `Server is listening on port: ${port}` ) );

}

main();
``` 

Dentro de la función `main()` se inicializa la aplicación y se especifican dos endpoints:
- `POST /login`: Debe ser usado para enviar los datos de autenticación (usuario y contraseña) en formato JSON el cuerpo de solicitud. Dentro de la respuesta, si los datos proporcionados por el cliente son correctos, se retornará el token que deberá ser almacenado por el cliente en local o session storage. 
- `GET /`: Endpoint genérico el cuál incluye una cadena de handlers a ser ejecutados en cascada durante su llamado. El primero corresponde a la verificación del token, si es adecuado la aplicación procederá a llamar la siguiente función de la cadena.

Este tutorial no incluye la conexión con bases de datos para realizar la verificación del nombre de usuario y contraseña, por lo que al iniciar la aplicación solo estará habilitado para generar tokens usando `admin` y `password` como credenciales.

Adicionalmente, durante el llamado al método jwt.sign() se están especificando 3 parámetros. El primero corresponde al payload en formato JSON a ser usado para generar el token. En este caso solo se está enviando el nombre de usuario, pero usted adicionalmente puede incluir la contraseña así como información adicional para hacer más robusta la generación. El segundo parámetro corresponde a la secret key de la que ya hemos hablado previamente y que debe ser especificada en la variable de entorno o el archivo `config.js`. El tercer parámetro corresponde a configuraciones adicionales para la generación del token, en este caso solo estamos especificando el tiempo de expiración. Para mayor detalle con respecto a las opciones de configuración disponibles puede consultar la [documentación oficial](https://github.com/auth0/node-jsonwebtoken).


### Reto
Modifique la aplicación desarrollada en los tutoriales anteriores para que involucre autenticación usando JWT. Para esto debe:
- Modificar el servidor / backend para conectarse con una base de datos (tipo SQL o MongoDB) la cual contiene los usuarios y contraseñas de la aplicación. Implemente un mecanismo adicional para no tener que almacenar las contraseñas como texto plano ya que es considerada una mala práctica en el diseño de sistemas de autenticación.
- Cree un total de 3 roles en la aplicación dentro de un esquema de autorización adecuado para el acceso de diferentes niveles de información. Al menos 1 de los roles debe estar en la capacidad de modificar información y persistirla para el consumo por parte de los demás roles.
- Diseñe un mecanismo para que un usuario pueda estar logueado solo una vez. Queda a su decisión establecer si el backend debe rechazar la nueva solicitud de ingreso a la aplicación o permitirla y cancelar la autenticación previa.
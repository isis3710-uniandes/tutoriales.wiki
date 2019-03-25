Este tutorial se encuentra desarrollado para Node.js y el código fuente se encuentra disponible [aquí](https://github.com/isis3710-uniandes/tutoriales/tree/master/node/jwt). Si tiene algún aspecto de este tutorial no es claro, puede dirigirse a la fuente original en el siguiente [link](https://medium.com/dev-bits/a-guide-for-adding-jwt-token-based-authentication-to-your-single-page-nodejs-applications-c403f7cf04f4).

JWT es un estándar para compartir información entre un cliente y un servidor de forma segura. El mecanismo de trabajo es el siguiente:
-  El cliente realiza una solicitud de autenticación al servidor enviando, en la mayoría de los casos, un usuario y una contraseña.
- El servidor valida que los datos de autenticación coincidan con sus registros, genera un token y lo retorna al usuario en forma de cadena de texto.
- El cliente debe asegurarse de almacenar ese token para futuras solicitudes a través de mecanismos como local storage o session storage.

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


[Auth0](https://auth0.com) es una plataforma de autenticación y autorización que puede ser usada en páginas web, aplicaciones móviles e incluso dispositivos IoT. Una de sus principales ventajas es su integración con las APIs de Google, Facebook, Github, entre otros, con el fin de que un usuario no deba crear una cuenta desde cero pudiendo usar el mismo nombre de usuario y contraseña ya usados en estas plataformas de terceros.

El presente tutorial muestra los aspectos básicos de la utilización de Auth0 con React con el fin de asegurar las diferentes secciones que conforman una página web. Ingresando a la [página oficial](https://auth0.com) también podrá encontrar tutoriales para usar Auth0 desde el backend, con el fin proteger el acceso a la información contenida en el servidor, desde Meteor, para que pueda ser integrada en todos los aspectos de una aplicación multiplataforma, entre muchos otros.

Para empezar a usar Auth0 primero debe crear una cuenta en la [página oficial](https://auth0.com). Con la creación de la cuenta se creará una Defatult App. Asegúrese de tener acceso al Client ID y Domain como se muestran a continuación: 

![](https://cdn2.auth0.com/docs/media/articles/dashboard/client_settings.png)

En la misma pantalla previa usted debe ingresar la Callback URL. Esta dirección será usada por el servicio de Auth0 para direccionar una vez la autenticación ha sido exitosa. De forma similar, puede ingresar la Allowed Logout URL, dirección a la que será dirigido el usuario una vez decide hacer Logout.

### Integración de Auth0 en React

Al igual que muchas otras librerías, Auth0 está disponible a través de CDN y puede ser incluida en el archivo `index.html` como se muestra a continuación. Si lo desea, también puede descargar la librería usando NPM: `npm install --save auth0-js`.

```html
<script src="https://cdn.auth0.com/js/auth0/9.10/auth0.min.js"></script>
```

Una vez creados los elementos básicos de la aplicación React, cree un servicio el cual administrará y coordinará la autenticación del usuario:

```javascript
import auth0 from 'auth0-js';


export default class Auth {
  auth0 = new auth0.WebAuth({
    // Estos valores deben ser cambiados por los proporcionados en la Default App al momento de crear la cuenta en Auth0
    domain: 'YOUR_DOMAIN', 
    clientID: 'YOUR_CLIENT_ID',
    redirectUri: 'http://localhost:3000/callback',
    responseType: 'token id_token',
    scope: 'openid'
  });

  login() {
    this.auth0.authorize();
  }
}
``` 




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

import history from '../history';

export default class Auth {
  
  accessToken;
  idToken;
  expiresAt;
  
  auth0 = new auth0.WebAuth({
    // Estos valores deben ser cambiados por los proporcionados en la Default App al momento de crear la cuenta en Auth0
    domain: 'YOUR_DOMAIN', 
    clientID: 'YOUR_CLIENT_ID',
    redirectUri: 'http://localhost:3000/callback',
    responseType: 'token id_token',
    scope: 'openid'
  });
  
  constructor() {
    this.login = this.login.bind(this);
    this.logout = this.logout.bind(this);
    this.handleAuthentication = this.handleAuthentication.bind(this);
    this.isAuthenticated = this.isAuthenticated.bind(this);
    this.getAccessToken = this.getAccessToken.bind(this);
    this.getIdToken = this.getIdToken.bind(this);
    this.renewSession = this.renewSession.bind(this);
  }  

  login() {
    this.auth0.authorize();
  }

  handleAuthentication() {
    this.auth0.parseHash((err, authResult) => {
      if (authResult && authResult.accessToken && authResult.idToken) {
        this.setSession(authResult);
      } else if (err) {
        history.replace('/home');
        console.log(err);
        alert(`Error: ${err.error}. Check the console for further details.`);
      }
    });
  }

  getAccessToken() {
    return this.accessToken;
  }

  getIdToken() {
    return this.idToken;
  }

  setSession(authResult) {
    // Set isLoggedIn flag in localStorage
    localStorage.setItem('isLoggedIn', 'true');

    // Set the time that the access token will expire at
    let expiresAt = (authResult.expiresIn * 1000) + new Date().getTime();
    this.accessToken = authResult.accessToken;
    this.idToken = authResult.idToken;
    this.expiresAt = expiresAt;

    // navigate to the home route
    history.replace('/home');
  }

  renewSession() {
    this.auth0.checkSession({}, (err, authResult) => {
       if (authResult && authResult.accessToken && authResult.idToken) {
         this.setSession(authResult);
       } else if (err) {
         this.logout();
         console.log(err);
         alert(`Could not get a new token (${err.error}: ${err.error_description}).`);
       }
    });
  }
  
  // Remueve el token de usuario
  logout() {
    // Remove tokens and expiry time
    this.accessToken = null;
    this.idToken = null;
    this.expiresAt = 0;

    // Remove isLoggedIn flag from localStorage
    localStorage.removeItem('isLoggedIn');

    this.auth0.logout({
      return_to: window.location.origin
    });

    // navigate to the home route
    history.replace('/home');
  }
  
  // Verifica si el usuario se encuentra autenticado
  isAuthenticated() {
    // Check whether the current time is past the
    // access token's expiry time
    let expiresAt = this.expiresAt;
    return new Date().getTime() < expiresAt;
  }

}
``` 

```javascript
import createHistory from 'history/createBrowserHistory'

export default createHistory()
```

Creando el anterior servicio ya estará habilitado para controlar la autenticación del usuario desde el script principal de la aplicación:

```javascript
import React, { Component } from 'react';
import { Navbar, Button } from 'react-bootstrap';
import './App.css';

class App extends Component {
  goTo(route) {
    this.props.history.replace(`/${route}`)
  }

  login() {
    this.props.auth.login();
  }

  logout() {
    this.props.auth.logout();
  }

  componentDidMount() {
    const { renewSession } = this.props.auth;

    if (localStorage.getItem('isLoggedIn') === 'true') {
      renewSession();
    }
  }

  render() {
    const { isAuthenticated } = this.props.auth;

    return (
      <div>
        <Navbar fluid>
          <Navbar.Header>
            <Navbar.Brand>
              <a href="#">Auth0 - React</a>
            </Navbar.Brand>
            <Button
              bsStyle="primary"
              className="btn-margin"
              onClick={this.goTo.bind(this, 'home')}
            >
              Home
            </Button>
            {
              !isAuthenticated() && (
                  <Button
                    bsStyle="primary"
                    className="btn-margin"
                    onClick={this.login.bind(this)}
                  >
                    Log In
                  </Button>
                )
            }
            {
              isAuthenticated() && (
                  <Button
                    bsStyle="primary"
                    className="btn-margin"
                    onClick={this.logout.bind(this)}
                  >
                    Log Out
                  </Button>
                )
            }
          </Navbar.Header>
        </Navbar>
      </div>
    );
  }
}

export default App;
```

Recuerde que cuando creó la cuenta en Auth0 diligenció un campo denominado Callback URL el cuál se llamaría en respuesta exitosa de la autenticación del usuario. Ese componente `callback.js` se debe ver reflejado en su código de la siguiente forma:

```javascript
import React, { Component } from 'react';
import loading from './loading.svg';

class Callback extends Component {
  render() {
    const style = //...

    return (
      <div style={style}>
        <img src={loading} alt="loading"/>
      </div>
    );
  }
}

export default Callback;
```

Finalmente, para que la aplicación React esté completa, debe crear el archivo `routes.js` el cual será el encargado de administrar el enrutamiento entre las diferentes páginas creadas hasta el momento: la página principal `App.js`, el componente de callback el cuál será mostrado mientras el proceso de autenticación se encuentra en curso y la página `home` que se desplegará una vez la autenticación se haya realizado con éxito:

```javascript
import React from 'react';
import { Route, Router } from 'react-router-dom';
import App from './App';
import Home from './Home/Home';
import Callback from './Callback/Callback';
import Auth from './Auth/Auth';
import history from './history';

const auth = new Auth();

const handleAuthentication = (nextState, replace) => {
  if (/access_token|id_token|error/.test(nextState.location.hash)) {
    auth.handleAuthentication();
  }
}

export const makeMainRoutes = () => {
  return (
    <Router history={history} component={App}>
      <div>
        <Route path="/" render={(props) => <App auth={auth} {...props} />} />
        <Route path="/home" render={(props) => <Home auth={auth} {...props} />} />
        <Route path="/callback" render={(props) => {
          handleAuthentication(props);
          return <Callback {...props} /> 
        }}/>
      </div>
    </Router>
  );
}
```

### Reto

* Modifique el código anterior para que esté en la capacidad de manejar al menos dos perfiles de usuario los cuales permitirán tener acceso a diferentes vistas.
* Implemente una interfaz para la creación de nuevos usuarios. Estos usuarios deberán estar en la capacidad de conectar la aplicación con sus cuentas de Google, Facebook o Github.

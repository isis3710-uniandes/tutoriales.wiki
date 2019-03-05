## Configuración del back

- Ejecute el comando `express --view=pug app-back`. Esto creará una nueva carpeta que contiene la estructura de un nuevo proyecto en express.

- Ingrese a la carpeta `app-back` y ejecute `npm install` para instalar las dependencias necesarias.

- Abra el archivo packcage.json y modifique el atributo `scripts` de la siguiente forma:

```json
"scripts": {
    "start": "nodemon ./bin/www"
  },
```
- Abra al archivo bin/www y modifique la línea 15 para que el servidor escuche peticiones en el puerto 3001

```javascript
var port = normalizePort(process.env.PORT || '3001');
```

- Abra el archivo `app.js` y modifique esta línea `app.use(express.static(path.join(__dirname, 'public')));` por `app.use(express.static(path.join(__dirname, 'front/build')));`

- Ejecute `npm start`. Esto iniciará un servidor web para el back. Compruebe que todo está correcto ingresando a http://localhost:3001. Aparecerá una página con el mensaje "Express - Welcome to Express".


## Configuración del front

- Estando dentro de la carpeta `app-back` ejectute el comando `create-react-app front`. Esto crea una nueva carpeta en la que se va a desarrollar el proyecto del front.

- Modifique el archivo `package.json` que está en la carpeta `front` e incluya esta nueva línea:  `"proxy": "http://localhost:3001",`.

- Borre todo el contenido de la carpeta `front/src`

- Cree un nuevo archivo en `front/src` denominado `comments.js` e incluya el siguiente código:

```javascript
import React from 'react';

export default class Comment extends React.Component {
	render() {
		return (
			<div>
				Este es un comentario
			</div>
		);
	}
}

```

- Cree un nuevo archivo en `front/src` denominado `index.js` e incluya el siguiente código:

```javascript
import React from "react";
import ReactDOM from "react-dom";
import Comment from "./comment"

ReactDOM.render(<Comment/>, document.getElementById("root"));

```
- Ejecute el comando npm start. Esto iniciará un nuevo servidor web que escucha peticiones en el puerto 3000

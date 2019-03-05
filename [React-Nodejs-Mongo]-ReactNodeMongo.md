## Configuración del back

- Ejecute el comando `express --view=pug app-back`. Esto creará una nueva carpeta que contiene la estructura de un nuevo proyecto en express.

- Ingrese a la carpeta `app-back` y ejecute `npm install` para instalar las dependencias necesarias.

- Abra el archivo packcage.json y modifique el atributo `scripts` de la siguiente forma:

```json
"scripts": {
    "start": "nodemon ./bin/www"
  },
```
- Abra al archivo `bin/www` y modifique la línea 15 para que el servidor escuche peticiones en el puerto 3001

```javascript
var port = normalizePort(process.env.PORT || '3001');
```
- Ejecute `npm start`. Esto iniciará un servidor web para el back. Compruebe que todo está correcto ingresando a http://localhost:3001. Aparecerá una página con el mensaje "Express - Welcome to Express".


## Configuración del front

- Estando dentro de la carpeta `app-back` ejectute el comando `create-react-app front`. Esto crea una nueva carpeta en la que se va a desarrollar el proyecto del front.

- Borre todo el contenido de la carpeta `front/src`

- Cree una nueva carpeta denominada `components`.

- Cree un nuevo archivo en `front/src/components` denominado `job.js` e incluya el siguiente código:

```javascript
import React from 'react';

export default class Job extends React.Component {
	render() {
		return (
			<div>
				This is a job offer.
			</div>
		);
	}
}

```

- Cree un nuevo archivo en `front/src` denominado `index.js` e incluya el siguiente código:

```javascript
import React from "react";
import ReactDOM from "react-dom";

import Job from "./components/job";

ReactDOM.render(<Job/>, document.getElementById("root"));

```
- Ejecute el comando `npm start`. Esto iniciará un nuevo servidor web que escucha peticiones en el puerto 3000. Se deberá abrir una nueva ventana del browser con la url `http://localhost:3000/` que mostrará el mensaje "This is a job offer".

- Hasta el momento se tiene un servidor que se está ejecutando en el puerto 3001 y un cliente se está ejecutando en el puerto 3000

## Integración front-back

- En la carpeta `front` ejecute el comando `npm run build`. Esto compilará el proyecto `front` y creará una nueva carpeta denominada `build`.

- Vaya al directorio raiz, abra el archivo `app.js` y modifique la línea 20 por `app.use(express.static(path.join(__dirname, 'front/build')));`. Con esta modificación, todas las páginas que están en este directorio serán servidas al cliente como páginas estáticas. 

- Si ahora ingresa en un navegador a la url `http://localhost:3001`, podrá ver la página "estática" constuida en React.

- Finalmente, ingrese a la carpeta `front`, modifique el archivo `package.json` e incluya esta nueva línea: `"proxy": "http://localhost:3001",`. Esto permitirá que todas las las peticiones que se hagan en el cliente y que tengan la forma "/ruta", serán resueltas en el servidor que corre en el puerto 3001.

 










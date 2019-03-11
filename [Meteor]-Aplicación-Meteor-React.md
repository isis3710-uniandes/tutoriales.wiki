El presente tutorial es una versión reducida de la guía ofrecida en la [web oficial](https://www.meteor.com/tutorials/react/creating-an-app) para la creación de una aplicación básica usando Meteor y React.

En primer lugar ejecute el siguiente comando el cual creará la estructura básica de la aplicación:

```
meteor create simple-todos
```

Una vez creada, ingrese a la carpeta de la aplicación e inicie el servidor:

```
cd simple-todos
meteor
```

Podrá acceder a la aplicación mediante la URL [http://localhost:3000](http://localhost:3000).

Por defecto, el comando de creación de aplicaciones no instala las dependencias requeridas para el uso del framework React dado que inicialmente Meteor se desarrollo para usar su propio motor de templates llamado Blaze. Usted puede optar por usar Blaze y React de forma simulatena dentro de la misma aplicación, sin embargo, en este tutorial no están cubiertos temas referentes al uso de Blaze. Para remover Blaze e indicar a Meteor el uso de templates HTML estáticos ejecute lo siguientes comandos:

```
meteor npm install --save react react-dom
meteor add static-html
```

El siguiente paso consiste en configurar el template principal ubicado en la carpeta `client` y el cual ahora es estático, para que se renderice usando React. Remplace los archivos `main.html` y `main.js` con el código dispuesto a continuación:

```html
<head>
  <title>Todo List</title>
</head>
 
<body>
  <div id="render-target"></div>
</body>
```

```javascript
import React from 'react';
import { Meteor } from 'meteor/meteor';
import { render } from 'react-dom';
 
import App from '../imports/ui/App.js';
 
Meteor.startup(() => {
  render(<App />, document.getElementById('render-target'));
});
```

En términos generales, se le está indicando a la aplicación que debe crear un elemento DIV con id `render-target` y que sobre este se renderizará todo el código dispuesto en el archivo `../imports/ui/App.js`. Usted debe crear manualmente dicha ruta y el archivo `App.js` incluyendo el fragmento de código siguiente:

```javascript
import React, { Component } from 'react';
 
import Task from './Task.js';
 
// App component - represents the whole app
export default class App extends Component {
  getTasks() {
    return [
      { _id: 1, text: 'This is task 1' },
      { _id: 2, text: 'This is task 2' },
      { _id: 3, text: 'This is task 3' },
    ];
  }
 
  renderTasks() {
    return this.getTasks().map((task) => (
      <Task key={task._id} task={task} />
    ));
  }
 
  render() {
    return (
      <div className="container">
        <header>
          <h1>Todo List</h1>
        </header>
 
        <ul>
          {this.renderTasks()}
        </ul>
      </div>
    );
  }
}
``` 

Como se puede observar, la funcionalidad básica de la aplicación involucra listar al usuario un conjunto de tareas. Para hacerlo, la aplicación React hace uso de un componente adicional llamado `Task.js` el cuál es el encargado de construir cada tarea de forma individual a partir de la transmitida desde el componente principal:

```javascript
import React, { Component } from 'react';
 
// Task component - represents a single todo item
export default class Task extends Component {
  render() {
    return (
      <li>{this.props.task.text}</li>
    );
  }
}
```

Finalmente, si lo desea, puede modificar los estilos de la aplicación. Sin embargo esto lo debe hacer desde el archivo `main.css` dispuesto en la carpeta `client`:

```css
/* CSS declarations go here */
body {
  font-family: sans-serif;
  background-color: #315481;
  background-image: linear-gradient(to bottom, #315481, #918e82 100%);
  background-attachment: fixed;
 
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
 
  padding: 0;
  margin: 0;
 
  font-size: 14px;
}
 
.container {
  max-width: 600px;
  margin: 0 auto;
  min-height: 100%;
  background: white;
}
 
header {
  background: #d2edf4;
  background-image: linear-gradient(to bottom, #d0edf5, #e1e5f0 100%);
  padding: 20px 15px 15px 15px;
  position: relative;
}
 
#login-buttons {
  display: block;
}
 
h1 {
  font-size: 1.5em;
  margin: 0;
  margin-bottom: 10px;
  display: inline-block;
  margin-right: 1em;
}
 
form {
  margin-top: 10px;
  margin-bottom: -10px;
  position: relative;
}
 
.new-task input {
  box-sizing: border-box;
  padding: 10px 0;
  background: transparent;
  border: none;
  width: 100%;
  padding-right: 80px;
  font-size: 1em;
}
 
.new-task input:focus{
  outline: 0;
}
 
ul {
  margin: 0;
  padding: 0;
  background: white;
}
 
.delete {
  float: right;
  font-weight: bold;
  background: none;
  font-size: 1em;
  border: none;
  position: relative;
}
 
li {
  position: relative;
  list-style: none;
  padding: 15px;
  border-bottom: #eee solid 1px;
}
 
li .text {
  margin-left: 10px;
}
 
li.checked {
  color: #888;
}
 
li.checked .text {
  text-decoration: line-through;
}
 
li.private {
  background: #eee;
  border-color: #ddd;
}
 
header .hide-completed {
  float: right;
}
 
.toggle-private {
  margin-left: 5px;
}
 
@media (max-width: 600px) {
  li {
    padding: 12px 15px;
  }
 
  .search {
    width: 150px;
    clear: both;
  }
 
  .new-task input {
    padding-bottom: 5px;
  }
}
```





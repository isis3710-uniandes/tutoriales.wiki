Para comenzar, ejecute el siguiente comando el cual creará la estructura básica de la aplicación:

```
meteor create myapp
```

Una vez creada, ingrese a la carpeta de la aplicación e inicie el servidor:

```
cd myapp

meteor
```

Podrá ingresar a la aplicación mediante la URL [http://localhost:3000](http://localhost:3000).

Borre todo el contenido de la carpeta client y cree un archivo `main.html` con el siguiente contenido:

```html
<head>
    <title>My first app in meteor</title>
</head>
<body>
    <h1>Hello world!</h1>
</body>
```

Dentro de la misma carpeta _client_ cree el archivo `main.js` con el siguiente contenido:

```javascript
import './main.html';
```
### Plantillas

Meteor usa Blaze como motor de plantillas. Las plantillas se escriben usando el lenguaje Spacebars. Vamos a modificar el archivo `main.html` para incluir una nueva plantilla.

```html
<head>
    <title>My first app in meteor</title>
</head>
<body>
    <h1>Using templates</h1>
    {{> profile}}
</body>

<template name="profile">
    <p>Name: Juan Rodríguez</p>
    <p>Age: 25</p>
</template>
```

En el fragmento anterior se está creando una plantilla denominada _profile_, la cual se incluye en el cuerpo de la página principal.

### Pasando datos a las plantillas

En el siguiente ejemplo, el nombre y la edad para el perfil se van a pasar como parámetros a la plantilla al momento de su inclusión:

```html
<head>
    <title>My first app in meteor</title>
</head>
<body>
    <h1>Using templates</h1>
    {{> profile name="Juan Rodríguez" age=25}}
</body>

<template name="profile">
    <p>Name: {{name}}</p>
    <p>Age: {{age}}</p>
</template>
```

### Usando condicionales en las plantillas

En el siguiente ejemplo, solo se mostrará el párrafo correspondiente a la edad, si ese parámetro fue pasado a la plantilla. Compruebe esto quitando el parámetro _age_ del llamado a la plantilla.

```html
<head>
    <title>My first app in meteor</title>
</head>
<body>
    <h1>Using templates</h1>
    {{> profile name="Juan Rodríguez" age=25}}
</body>

<template name="profile">
    <p>Name: {{name}}</p>
    {{#if age}}
    <p>Age: {{age}}</p>
    {{/if}}
</template>
```

### Usando helpers

Cada plantilla puede tener funciones (denominadas _helpers_). Existen dos funciones predefinidas que son llamadas cuando la plantilla es creada y renderizada.

Para usar los helpers predefinidos de una plantilla, edite el archivo `main.js` así y verifique la consola del navegador.

```javascript
import './main.html';

  Template.profile.created = ()=>{
    console.log("Created the profile template");
  }

  Template.profile.rendered = ()=>{
    console.log("Rendered the profile template");
  }
```
Ahora puede agregar un nuevo helper que se encagará de retornar un string.

```javascript

/*otros elementos del archivo*/

Template.profile.helpers({
    exampleHelper: () => {
        return "string returned by exampleHelper";
    }
});
```

Para usar el helper, modifique el archivo main.html así:

```html
<head>
    <title>My first app in meteor</title>
</head>
<body>
    <h1>Using templates</h1>
    {{> profile name="Juan Rodríguez" age=25}}
</body>

<template name="profile">
    {{exampleHelper}}
</template>
```


### Iterando sobre un array

En el siguiente ejemplo se usará un helper que retorna un array. Usando el block helper {{#each}} se hará una iteración sobre el array para mostrar los datos. Para ello, modifique el archivo `main.js` así:

```javascript
Template.profile.helpers({
    /*other helpers*/
    exampleHelper: () => {
        return "string returned by exampleHelper";
    },

    profileList: ()=>{
      return [
            {
                name: "Juan Rodríguez", age: 25
            },
            {
                name: "María Gómez", age: 30
            },
            {
                name: "Esteban Martínez", age: 15
            },
            {
                name: "Luisa Sánchez", age: 19
            }
        ] 
    }
});

```
Ahora modifique el arhivo `main.html` así:

```html
<head>
    <title>My first app in meteor</title>
</head>

<body>
    <h1>Using templates</h1>
    {{> profile}}
</body>

<template name="profile">
    {{#each profileList}}
    <p>Name: {{name}}</p>
    <p>Name: {{age}}</p>
    {{/each}}
</template>
```

### Pasar datos a un helper

El siguiente ejemplo ilustra cómo pasar datos a un helper. Modifique el arhcivo `main.js` así:

```javascript
Template.profile.helpers({
    /*other helpers*/

  passingData: (myString1, myString2) => {
    console.log(`These are the strings ${myString1} ${myString2}`);
  }
}
```

Ahora modifique el archivo `main.html` así:

```html
<head>
    <title>My first app in meteor</title>
</head>

<body>
    <h1>Using templates</h1>
    {{> profile}}
</body>

<template name="profile">
   {{passingData "string 1" "string2"}}
</template>
```

### Manejando eventos

Ahora se va a agregar un evento a una plantilla. En este ejemplo se incluye un botón que mostrará un número aleatorio cada vez que se le hace click. Para esto necesitamos agregar el módulo session al proyecto. En la consola ejecute: `meteor add session`.

Modifique el arhcivo `main.js` así:

```javascript
Template.profile.helpers({
  /* Other helpers */
  randomHelper: () => {
        return Session.get("randomNumber");
    }
});

Template.profile.events({
    'click button': (e, i) => {
        console.log("Button clicked");
        Session.set("randomNumber", Math.random(0, 99));
    }
});
```

Ahora modifique el archivo `main.html` así:

```html
<template name="profile">
    <button>Random</button>
    {{randomHelper}}
</template>
```

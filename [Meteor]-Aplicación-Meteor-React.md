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






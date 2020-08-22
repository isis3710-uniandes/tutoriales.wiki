# Instalación Node.js, ESLint y Prettier

##  Node.js

Instalamos [Node.js](https://nodejs.org/en/)

Seleccionamos la versión que dice _**“LTS - Recommended for most users”**_. La diferencia entre una versión _LTS_ (Long Term Support) y una _Actual_, es que la versión LTS tiene por lo menos soporte durante 16 meses, mientras que la versión Actual solo tiene soporte durante 8 meses con features y actualizaciones constantes. Por lo cual, se considera mejor utilizar la versión LTS. 

Procedemos con la instalación de Node.js. Es importante añadir Node.js al PATH en las variables de entorno. Esta es una opción que viene en el instalador. Si no lo hicieron durante la intalación, se añade como cualquier otra variable de entorno dependiendo en donde hayan instalado Node.

Ejecutamos el siguiente comando en cualquier command prompt: _**"node -v”**_ si aparece la versión de Node, habremos instalado correctamente Node.js. Con la instalación de Node.js habremos también instalado el gestor de paquetes `npm`, que puede ser verificado con la línea _**“npm -v"**_.

![Node -v](https://i.imgur.com/646gws0.png)

```diff
! Nota: Tmbién se puede utilizar Yarn en lugar de npm.
```
_**Instalamos las dependencias de prettier y eslint (esto se hace por cada proyecto, para esto se paran en la carpeta root del proyecto y abren una terminal ahí)**_

Para npm: En el proyecto que deseamos instalar ESLint, corremos _**“npm i prettier eslint-config-prettier –save-dev” **_

Para Yarn: En el proyecto que deseamos instalar ESLint, corremos _**“yarn add --dev prettier eslint-config-prettier”**_

## Instalación ESLint para Visual Studio Code (Errores o warnings señalados en el código)

Abrimos el Marketplace de Visual studio code

![market place](https://i.imgur.com/NXvrycQ.png)

Buscamos ESLint (de dirk baeumer) y lo instalamos
Ahora en nuestra carpeta del proyecto (en root) creamos un archivo **_“.eslintrc.json”_** , en este archivo van las configuraciones de eslint.

Aunque se pueden añadir muchas configuraciones, una configuración utilizada en el curso es la siguiente:

```
{
	  "env": {
	    "browser": true,
	    "commonjs": true,
	    "es6": true,
	    "node": true
	  },
	  "extends": "eslint:recommended",
	  "globals": {
	    "Atomics": "readonly",
	    "SharedArrayBuffer": "readonly"
	  },
	  "parserOptions": {
	    "ecmaVersion": 2018,
	    "sourceType": "module"
	  },
	  "rules": {
	    "indent": ["warn", 2, { "SwitchCase": 1 }],
	    "linebreak-style": ["error", "windows"],
	    "quotes": ["error", "double"],
	    "semi": ["error", "always"],
	    "no-console": "warn",
	    "no-var":"error",
	    "no-undef": 0
}

```

Dado el caso en que utilicen mac, deberán cambiar la línea **linebreak-style**  donde dice **windows **a **unix**.

```diff
+ Importante: Reiniciamos VS code. A veces no es necesario pero algunas veces falla por este motivo por lo cual es mejor hacerlo. El plugin del Marketplace se queda para siempre, las direcciones de npm y yarn se tienen que hacer por cada proyecto (a menos que lo instalen global, sin embargo, muchos proyectos tienen diferentes ESLint y prettier diferentes por lo cual no es recomendado).
```

## Instalación prettier para Visual Studio Code (Identación y beautify del código)


1. Abrimos el marketplace de visual studio code

![Market place](https://i.imgur.com/GCZeX4G.png)

2. Buscar prettier e instalarlo (Prettier – Code formatter)

3. Poner prettier como default formatter.

Para esto oprimimos Ctrl/cmd + shift + p -> Buscamos “Settings” y seleccionamos la opción: Preferences: Open Settings (JSON).

![Settings (JSON)](https://i.imgur.com/wdDY2vW.png)

Seguido de esto nos aparecerá un archivo JSON con las configuraciones de VS code. 

Poner las siguientes líneas de código

```
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}

```

El editor.defaultFormatter aplicará para todos los lenguajes, si quieren poner lenguaje por lenguaje los ponen entre brackets tal y como esta javascript ([html], [css], etc…)

Para identar cada vez que se guarde un archivo se realiza lo siguiente: 

Se abre Ctrl/Cmd + shift + P -> Prefrences: Open Workspace Settings

![Workspace preferences](https://i.imgur.com/iOVmPv3.png)

Buscan **"Format on save"** y le dan en el checkbox que aparece

![Format on save](https://i.imgur.com/fOGxtSA.png)


4. Creamos un archivo .prettierrc.json

En este archivo van las configuraciones de prettier, para efectos del curso una de las configuraciones es:

```
{
	  "semi": true,
	  "tabWidth": 2,
	  "singleQuote": false,
	  "trailingComma": "all"
}

```

```diff
+ Importante: Reiniciamos VS code. A veces no es necesario pero algunas veces falla por este motivo por lo cual es mejor hacerlo. El plugin del Marketplace se queda para siempre, las direcciones de npm y yarn se tienen que hacer por cada proyecto (a menos que lo instalen global, sin embargo, muchos proyectos tienen diferentes ESLint y prettier diferentes por lo cual no es recomendado).
```

Si hicieron todo el procedimiento correcto, podrán ver errores en los archivos javascript del proyecto y al hacer CTRL/CMD + SHIFT + F verán como se reorganiza su código o al guardarlo. 

```diff
! Nota: También pueden utilizar beautify para el HTML
```



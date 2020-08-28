## Hooks en React

Para crear una aplicación con react use el comando `npx create-react-app my-app`

Si usa VS Code, instalar la extensión Simple React Snippets (by Burke Holland)

## Componente como una función

Borre todo el contenido de la carpeta `src`.

Cree un archivo `src/app.js` con el siguiente contenido:

```javascript
import React, { useState } from "react";

function App() {
  let [name, setName] = useState("Maria");

  let handleClick = () => {
    setName("Juan");
  };

  return (
    <div>
      <h1>Hola mundo {name}</h1>
      <button onClick={handleClick}>Saludar</button>
    </div>
  );
}

export default App;
```

Cree un archivo `src/index.js` con el siguiente contenido:

```javascript
import React from "react";
import ReactDOM from "react-dom";

import App from "./app";

ReactDOM.render(<App />, document.getElementById("root"));
```

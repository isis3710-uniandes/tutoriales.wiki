Este tutorial se encuentra desarrollado para Node.js y el código fuente se encuentra disponible [aquí](https://github.com/isis3710-uniandes/tutoriales/tree/master/node/jwt). Si tiene algún aspecto de este tutorial no es claro, puede dirigirse a la fuente original en el siguiente [link](https://medium.com/dev-bits/a-guide-for-adding-jwt-token-based-authentication-to-your-single-page-nodejs-applications-c403f7cf04f4).

JWT es un estándar para compartir información entre un cliente y un servidor de forma segura. El mecanismo de trabajo es el siguiente:
-  El cliente realiza una solicitud de autenticación al servidor enviando, en la mayoría de los casos, un usuario y una contraseña.
- El servidor valida que los datos de autenticación coincidan con sus registros, genera un token y lo retorna al usuario en forma de cadena de texto.
- El cliente debe asegurarse de almacenar ese token para futuras solicitudes a través de mecanismos como local storage o session storage.


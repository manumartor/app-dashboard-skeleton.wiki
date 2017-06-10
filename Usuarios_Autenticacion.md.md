# Control de acceso de usuarios #

Para controlar el acceso de usuarios a la aplicación y que solo puedan acceder aquellos que previamente se hayan registrado se ha desarrollado un módulo a medida (app-auth).

En el modulo se han desarrollado una serie de servicios para controlar toda la lógica de acceso, un controller para la página y proceso de login y se define un $on para cada vez que cambia la ruta de navegación de la aplicación ($locationChangeStart) compruebe que siga habiendo datos de usuario en una variable interna de angular y si no lo hay que redirija al usuario al login

Servicios:
- login: recibe el email y password introducidos por el usuario, los manda al servidor y contesta con lo que le diga el servidor
- isLogged: comprueba si hay datos de usuario guardados
- setCredentials: si el login es ok genera un token the Authentication Base lo añade a las headers html, a las cookies y lo guarda en una variable interna de angular
- clearCredentials: cuando se invoca borra los headers, cookies y variable de autenticación

Además de comprobar que sigue existiendo las variables cada vez que se cambia de página también se comprueba si existen cookies cada vez que se inicia o reinicia la aplicación para que si existen dar el usuario como logeado y añadir la variable interna de angular y el header de Auth Base a las cabeceras http
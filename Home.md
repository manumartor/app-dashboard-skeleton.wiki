## app-dashboard-skeleton Development Wiki ##

Plantilla base para una aplicación JQuery+Bootstrap+AngularJS completamente cross brosers and cross devices estilo dashboard principal y gatgets o mini aplicaciones corriendo dentro de ella en forma de modulos complementarios.

Se ha cuidado mucho todo lo referente a la velocidad de funcionamiento de la aplicación para que sea lo más optima y fluida posible, a la par que lo más vistosa posible con una estetica muy cuidada y pulida y efectos de animación de la aplicación también muy cuidados, pulidos y controlados para que hagan más amena la experiencia del usuario pero sin que se convierta en una limitación cuando se esta ejecutando en dispositivos muy precarios o desde conexiones muy lentas. Para ella se controla la velocidad de conexión del usuario, y en la medida de lo posible el rendimiento y capacidades del dispositivo que lo esta soportado y se ajusta el funcionamiento de la aplicación, para intentar ofrecer en todo momento la experia más satisfactoria.

Librerias utilizadas y versiones: 

* JQuery v.1.12.4
* Bootstrap v.3.3.7
* Font-Awesome v.4.7.0
* AngularJS v.1.6.4
* AngularCSS v.1.0.8

Los modulos AngularJS creados como parte del core de la app son: 

* app-auth: Autenticación y gestión de acceso de usuarios a la aplicación
* app-ui: Gestor de todo lo relacionado con la interfaz gráfica

Los modulos AngularJS de terceros que se han utilizados son: 

* angularCSS: para carga los estilos de forma parcial

Para minimizar el tiempo que tarda la aplicación en mostrarle algo mínimamente al usuario, para que este sepa que esta viva y cargando, se implementa un sistema de autocarga, con un sistema de autocarga nos referimos a un sistema en el que se minimiza al máximo todo el código html de la página index.html para que cargue super rápido, y lo antes posible mostrarle al usuario un mensaje de "Cargando..." y a partir de ahí todo el resto de los js y css tanto de las librerias externas como internas necesarias por la aplicación se van cargando desde un primer JS, que mediante JQuery los inyecta en el document.body, y una vez todo cargado es cuando se invoca mediante la función bootstrap el inicio de AngularJS y empieza toda la mágia.
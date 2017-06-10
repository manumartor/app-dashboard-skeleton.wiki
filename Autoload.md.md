## autolad.js ##

Para minimizar el tiempo que tarda la aplicación en mostrarle algo mínimamente al usuario para que este sepa que esta viva y cargando se ha implementa un sistema de autocarga, con un sistema de autocarga nos referimos a un sistema en el que se minimiza al máximo todo el código html de la página index.html para que cargue super rápido, y lo antes posible mostrarle al usuario un mensaje de "Cargando..." y a partir de ahí todo el resto de los js y css tanto de las librerias externas como internas necesarias por la aplicación se van cargando desde un primer JS, que mediante JQuery los inyecta en el document.body, y una vez todo cargado es cuando se invoca mediante la función bootstrap el inicio de AngularJS y empieza toda la magia.

## HTML ##

Lo único que se ha dejado en el HTML es el css de Bootstrap porque se necesita en el momento cero, y el css propio de la app. En el body solo se carga una capa cubriendo todo el fondo y encima el mensaje de cargando y debajo la capa que utiliza angular para las vistas. Y por último abajo de todo solo se cargan los js de la librería JQuery y el js de autoload.

## autoload JS ##

La magia de este JS se hace de manera muy sencilla declarando a nivel global una función que se le pasa una lista con rutas de ficheros que cargar y una callback a ejecutar cuando finalice para que la carga sea asincrona.

Y la manera de cargar cada ruta es mediante la instrucción append de JQuery, que en función de si es un css que entonces se añade el código:

`
<link rel="stylesheet" type="text/css" href="' + value + '">
`

O si es js añade el código: 

`
<script type="text/javascript" src="' + value + '"></script>
`

Entonces una vez que el documento esta ready llamamos a esta función primero cargando todas las librerias de terceros y cuando termina en el callback cargamos la libreria propia de angular y las librias angular de terceros y cuando esto termina en el callback lo siguiente que cargamos son los js propios de la aplicación y cuando esto terminar por último en el callback lo que hacemos es lanzar la aplicación mediante el bootstraping de angularjs.

Esto tiene la ventaja que en los modulos que hagamos a medida para la aplicación podemos separar toda la declaración de angular en distintos ficheros para hacerlos más cómodo y cargar desde cada fichero de cada modulo para tenerlo allí localizado. Y no tenerlos todos declarados en el html que tarde mucho en dar esa primera respuesta, ni tenerlos en el autoload que haga el array inmenso. Así en el autoload solo tenemos la llamada a los modulos y en cada modulo en concreto tenemos la llamada a los distintos ficheros de los que se compone este.

## Bootstraping AngularJS ##

Y por último lo único que hacemos es invocar el inicio de la librería angular mediante su función de bootstraping.

`
angular.bootstrap(document, ['app']);
`
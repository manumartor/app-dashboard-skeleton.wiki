# app-config: Sistema de configuración #

Hay una serie de parámetros genéricos de la aplicación que como desarrolladores podemos personalizar modificando el fichero config.json y acceder a ellos de una manera muy rápida mediante servicios angularjs

## Fichero config.json ##

Las variables que se pueden configurar desde el fichero son:

`
  {
    "app_version": "1.0.0",
    "app_name": "io.maio.maioman",
    "app_title": "MaIOMan",
    "app_ws": "http://maiocloud.martor.es/appapi/v1/",
    "debug": 1,
    "fs_maxSize": "2G",
    "uiAnimation_enable": 1,
    "cache_enable": 1,
    "tempCache_enable": 1,
    "tempCache_liftTime": 60000,
    "lang_default": "es",
    "bandwidth_Enable": 1
  }
`

La carga este fichero en memoria se hace en fichero autoload.js justo antes de lanzar la aplicación, mediante $.ajax de lee el fichero y mediante .config() de ww-config que llama al servicio loadCfg del provider $appCfg se carga en el modulo. Y a partir de hay cuando se lanza la aplicación ya tenemos todo el cfg de fichero cargado y accesible desde los servicios angular.

## DB config ##

Como también se quiere que la configuración pueda ser personalizada para cada usuario, en el mismo servicio de $appCfgProvider.loadCfg() después de cargar el fichero, se cargará todas las personalizaciones que hayan guardadas en la table app_config y sobre escribirán las anteriores.

De igual manera cuando se llame al servicio $appCfg.setCfg() además de modificar las variables que hay cargadas en memoria también se puede seleccionar mediante el último parámetro "permanent" si se almacenará el dato de manera permanente, y esto lo que hace a mayores guardar o modificar el dato en la fila en la tabla app_config de la base de datos para tenerla personalizada en un futuro.

## modulo ww-config ##

Y para acceder a estos parámetros cargados en memoria se ha desarrollado un módulo específico para ello, que se compone de 2 servicios accesible tanto desde $appConfigProvider como desde $appConfig:

* setCfg: para modificar el valor de alguna de las variables
* getCfg: para recuperar el valor de una variable y si no la encuentra que devuelva el valor del 2n parámetro que se le pase o en su defecto false

## Otras consideraciones ##

Hay una serie de variables que son opcionales porque a nivel de aplicación ya tiene definida un valor por defecto mediante constantes o values. Los valores opcionales son: 

`
  {
    "logger_toConsoleEnable": 1,
    "logger_toFileEnable": 1,
    "history_enable": 1,
    "uiMask_enable": 1
  }
`

La manera como se hace esto es permitiendo pasarle un segundo parámetro opcional al servicio $appCfg.getCfg(key, def) donde le pasamos el valor default definido en una .constant() o .value()

Ejemplo:

app-ui.module.js

`
    /**
     * Define app-ui module
     **/
    angular.module('app.ui', [])
    /**
     * Define cfg constants and values
     **/
    .constant('$cfgAppUIMaskEnable', 1)
    ...
`

app-ui.provider.js

`
    /**
     * Define $appUIProvider provider
     **/
    angular.module('app.ui')
    .provider('$appUI', ['$cfgAppUIMaskEnable', '$appCfgProvider', function($cfgAppUIMaskEnable, $appCfgProvider){
      console.log('Provider app-ui::$appAuthProvider ini');
      //mask config;
      var showMaskEnable = $appCfgProvider.getCfg('uiMask_enable', $cfgAppUIMaskEnable);
    ...
`

Y luego también hay que tener en cuenta que hay más opciones de configuración no accesibles desde el config.json que solo que puedan cambiar modificando directamente los .constant() y los .value()
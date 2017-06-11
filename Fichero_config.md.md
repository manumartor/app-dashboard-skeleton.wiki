# app-config Sistema de configuración #

Hay una serie de parámetros genéricos de la aplicación que como desarrolladores podemos personalizar modificando el fichero config.json

`
  {
    "app_version": "1.0.0",
    "app_name": "io.maio.maioman",
    "app_title": "MaIOMan",
    "app_ws": "http://maiocloud.martor.es/appapi/v1/",
    "debug": 1,
    "fs_maxSize": "2G",
    "logger_toFile": 1,
    "uiAnimation_enable": 1,
    "cache_enable": 1,
    "tempCache_enable": 1,
    "tempCache_liftTime": 60000,
    "lang_default": "es",
    "bandwidth_Enable": 1
  }
`

Y para acceder a estos parámetros se ha desarrollado un módulo específico para ello, que se compone de 2 servicios accesible tanto desde $appConfigProvider como desde $appConfig:

* setCfg: para modificar el valor de alguna de las variables
* getCfg: para recuperar el valor de una variable y si no la encuentra que devuelva el valor del 2n parámetro que se le pase o en su defecto false

También una serie de variables que son opcionales porque a nivel de aplicación ya tiene definida un valor por defecto mediante constantes o values. Los valores opcionales son: 

`
  {
      "history_enable": 1,
      "uiMask_enable": 1
  }
`

La manera como se hace esto es permitiendo pasarle un segundo parámetro opcional al servicio $appCfg.getCfg(key, def) donde le pasamos el valor default definido en una .contant() o .value()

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
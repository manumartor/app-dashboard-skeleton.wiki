# app-config Fichero de configuración #

Hay una serie de parámetros genéricos de la aplicación que como desarrolladores podemos personalizar modificando el fichero config.json

Y para acceder a estos parámetros se ha desarrollado un módulo específico para ello, que se compone de 2 servicios accesible tanto desde $appConfigProvider como desde $appConfig:

* setCfg: para modificar el valor de alguno de las variables
* getCfg: para recuperar el valor de una variable y si no la encuentra que devuelva el valor del 2n parámetro que se le pase o en su defecto false
# Módulo History #

El porque de crear este módulo...

History surge de la necesidad de saber cual es la ruta de navegación previa para en la página 404 poder mostrar la procedencia.

Es un módulo simple con 2 servicios y en la ruta se define un $on para $locationChangeSuccess que guarda en un array para cada movimiento cual es la ruta actual.

Servicios:

* setHistory: se llama en cada movimiento para hacer el push en la array
* getLastHistory: devuelve cual fue la anterior ruta
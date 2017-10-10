# Entorno de Desarrollo

Para facilitar el montaje del entorno de desarrollo se utiliza la tecnología Vagrant. Con la cual con unos simple comandos por consola se monta una maquina virtual preparada y lista para servir la aplicación en un entorno de desarrollo y listo para editar el código y ver los resultados.

## Versiones utilizadas:
- Vagrant v.1.9.7
- Ubuntu v.16.04 x64
- Apache v.2.4
- PHP v.7.0
- Composer
- MySQL v.5.7
- NodeJS v.6.11.2
- Bower v.1.8.0
- Gulp v.3.9.1
- Phonegap v.
- AndroidSDK v.24.2
- karma v.1.7.0
- Protractor v.5.1.2
- Java v.
- Jmeter v.
- Chromium v.61.0.3163.100
- Firefox v.56.0
- SublimeText2

## Descripción de la máquina virtual
- S.O.: Linux Ubuntu 16.06 x64
- RAM: 4Gb
- HDD: 30Gb

## Como se monta el entorno
1. Clonar el repositorio git: https://github.com/manumartor/app-dashboard-skeleton.git

` #!/bin/bash

$ git clone https://github.com/manumartor/app-dashboard-skeleton.git

$ cd app-dashboard-skeleton
`

2. Arrancar la máquina virtual y el dns

` #!/bin/bash

$ vagrant up

$ vagrant dns --install
`

3. Abrir el navegador y acceder a la url: http://app-desktop.maio.test

4. Editar el código de la carpeta $public y actualizar el navegador
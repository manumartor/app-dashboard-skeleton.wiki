# Entorno de Desarrollo

Para facilitar el montaje del entorno de desarrollo se utiliza la tecnología Vagrant. Con la cual con unos simple comandos por consola se monta una maquina virtual preparada y lista para servir la aplicación en un entorno de desarrollo y listo para editar el código y ver los resultados.

## Versiones utilizadas:
- Vagrant v.
- Ubuntu v.16.04 x64
- Apache v.2.4
- PHP v.7.0
- Composer v.
- MySQL v.5.7
- NodeJS v.
- Bower v.
- Gulp v.
- Phonegap v.
- karma v.
- Protractor v.
- Jmeter v.
- Chorimiun
- Firefox
- SublimeText2

## Descripción de la máquina virtual
- S.O.: Linux Ubuntu 16.06 x64
- RAM: 4Gb
- HDD: 30Gb

## Como se monta el entorno
1. Clonar el repositorio git: https://github.com/manumartor/app-dashboard-skeleton.git

`$ git clone https://github.com/manumartor/app-dashboard-skeleton.git
$ cd app-dashboard-skeleton`

2. Arrancar la máquina virtual y el dns

`$ vagrant up
$ vagrant dns --install`

3. Abrir el navegador y acceder a la url: http://app-desktop.maio.test

4. Editar el código de la carpeta $public y actualizar el navegador

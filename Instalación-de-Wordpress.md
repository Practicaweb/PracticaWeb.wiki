Antes que nada hay que limpiar el equipo. Para ello:
* Desinstalamos Xampp
* Desinstalamos MariaDB
* Eliminamos la carpeta C:\xampp si existe

Una vez realizado esto procedemos a la instalación de las herramientas que nos permiten usar Wordpress. En este caso: Xampp ([https://www.apachefriends.org/xampp-files/7.1.31/xampp-windows-x64-7.1.31-2-VC14-installer.exe](https://www.apachefriends.org/xampp-files/7.1.31/xampp-windows-x64-7.1.31-2-VC14-installer.exe))

Tambiién descargaremos Wordpress pero no haremos nada con el, de momento. ([https://wordpress.org/latest.zip](https://wordpress.org/latest.zip))

Para poder usar Wordpress hay que realizar unos pasos previos. El primero es iniciar Xampp, iniciaremos los servicios de Apache y MySQL.

Después debemos crear el usuario que utilizará Wordpress. Para ello abrimos [http://127.0.0.1/phpmyadmin/](http://127.0.0.1/phpmyadmin/) vamos a la sección de usuarios y creamos un usuario con todos los permisos para que Wordpress no tenga problemas al trabajar con la base de datos.

Cuando lo hayamos hecho deberemos crear una nueva base de datos con la que trabajará Wordpress. 

Ahora comenzaremos con la instalación de Wordpress:
1º Cogemos todos los archivos que hay en htdocs y meterlos en una carpeta nueva en la que no molesten.

2º Descomprimir el contenido de la carpeta Wordpress en htdocs

3º Arrancamos el panel de control de XAMPP y ejecutamos el servidor Apache y el servidor MySQL

4º Abrimos el navegador y vamos a la dirección [127.0.0.1](127.0.0.1) Si todo va bien, deberíamos ver la página de bienvenida de Wordpress.

En la página de bienvenida de Wordpress introduciremos los datos del usuario que creamos previamente, la base de datos, nombre del sitio, etc.

Por motivos de seguridad, no se publicará en la Wiki esos detalles ya que es visible para todos.
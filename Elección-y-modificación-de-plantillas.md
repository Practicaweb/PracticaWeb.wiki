
-----------------------------------------------
--> AHORA QUEREMOS PONERLES UNA PLANTILLA NUEVA (instale sydney--> (1)https://wordpress.org/themes/sydney/ -->  (2)https://athemes.com/theme/sydney/)
-----------------------------------------------

1)	descargar el .zip de la plantilla que te guste

2)	ir a wordpress --> apariencias --> temas --> añadir nuevo --> subir .zip de la plantilla

3)  una vez la tiene subida y seleccionada ya te aparece en el theme de la carpeta de wordpress en htdoc

4) 	debes ver todas las acciones que te recomienda la plantilla
	en sidney, por ejemplo, estaba la opcion de descargar contenido
-------------------------------------------------------
PUES YA TIENES TU PLANTILLA DENTRO DE LA CARPETA THEMES
-------------------------------------------------------

--------------------------------------
--> AHORA QUEREMOS CREAR EL TEMA CHILD
--------------------------------------
	Importanteeeeeeeee!!!!!!!!!!!!!!!!
	Copias todas las carpetas del theme en el theme child
	vas al fichero style.css que has copiado y dejas solo el encabezado
	el encabezado lo puedes modificar poniendo tus datos.

	de todas maneras lee lo siguiente:

1) 	dentro de la carpeta themes creamos el hijo del tema que instalamos como plantilla

	crear carpeta child_nombrePlantilla
		dentro crear ficheros:
			style.css
			index.php

2) 	cumplimentar style.css
		buscar aqui:
			C:\xampp\htdocs\wordpress\wp-content\themes\miPlantilla
			escoger el .css que estara casi al final
				
			copio todo el encabezado del .css del padre
			
	ejemplo del .css:
	-----------------
	/*
	Theme Name: insta_plantilla
	Theme URI: direccion donde se puede descargar el tema https://athemes.com/theme/sydney
	Author: hellovickya
	Author URI: https://hellovickya.com
	Description: Creando plantillas personalizadas con --> Sydney is a powerful business theme that provides a fast way for companies or freelancers to create an awesome online presence. As well as being fully compatible with Elementor, Sydney brings plenty of customization possibilities like access to all Google Fonts, full color control, layout control, logo upload, full screen slider, header image, sticky navigation and much more. Also, Sydney provides all the construction blocks you need to rapidly create an engaging front page.
	Version: podemos poner que nuestra version es la 1.0 --> 1.55
	License: GNU General Public License v2 or later
	License URI: http://www.gnu.org/licenses/gpl-2.0.html
	Text Domain: sydney
	Tags: two-columns, right-sidebar, custom-colors, custom-background, custom-header, custom-menu, featured-images, sticky-post, theme-options, threaded-comments, translation-ready

	This theme, like WordPress, is licensed under the GPL.
	Use it to make something cool, have fun, and share what you've learned with others.
	Sydney is based on Underscores http://underscores.me/, (C) 2012-2015 Automattic, Inc.

	(añadir nombre de la carpeta padre)
	templaste: sydney
	*/

	@import url('../sydney/style.css');	
	
	-----------------
	
3)	ahora vamos con el 'index' para cargar el loop del menu navbar que cargue todas las entradas
		C:\xampp\htdocs\wordpress\wp-content\themes\sydney (index.php)
			este fichero se copia completo en nuestro fichero index.php de la carpeta child
	"esta plantilla en particular pedia importar unos ficheros, es buscarlos dentro de todas las
	carpetas de la plantilla, en este caso estaban en 
	C:\xampp\htdocs\wordpress\wp-content\themes\sydney\demo-content"

----------------------------	
AHORA QUEREMOS MODIFICAR CSS
----------------------------
https://www.esthersola.com/modificar-los-estilos-funciones-child-theme/
https://www.silocreativo.com/como-modificar-anadir-css-tema-wordpress/
https://www.hostinger.es/tutoriales/anadir-css-personalizado-wordpress/
https://miposicionamientoweb.es/cambiar-estilo-css-plantilla-wordpress/
--> MAS INTERESANTES:
---------------------
	https://decodecms.com/usar-el-inspector-de-codigo-para-modificar-un-theme-wordpress/
	https://decodecms.com/agregar-css-en-wordpress-de-manera-correcta/

	

INSTALACIÓN:
https://miposicionamientoweb.es/como-instalar-wordpress-local/

crear hijo
https://www.youtube.com/watch?v=G7jVhZ6d30c&list=PLnu7qBSbbKIuTiazEFgm_KHlgfKY9qqjq&index=1
https://gonzalonavarro.es/blog/crear-un-child-theme-wordpress/
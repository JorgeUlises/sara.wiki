En este artículo se realiza una serie de pasos de como se genera la extensión menuSARA y como se instala en el framework.

1. El paquete debe estar comprimido en .tar.gz y dentro de este se debe encontrar:
```bash
|-- menuSARA
    |-- composer.json
    |-- data
    |-- Extension.php
    |-- INSTALL.TXT
    |-- LICENSE.TXT
    `-- README.TXT
```

Como se aprecia, se tiene un directorio que debe ser único con el nombre de la extensión.

* El archivo "composer.json" contiene una información breve sobre la extensión (se basa en el esquema Composer https://getcomposer.org/doc/04-schema.md):

```json
{
	"name" : "jorgeulises/menuSARA",
	"description": "This is a very cool package!",
	"type": "extension",
	"keywords": ["menu", "perfil", "rol"],
	"license": "(LGPL-2.1 or GPL-3.0+)",
	"require" : {
		"frameworksara/sara" : "~1.1"
	},
	"authors" : [
		{
			"name" : "Jorge Ulises",
			"email" : "juusechec@correo.udistrital.edu.co"
		}
	]
}
```

* En el directorio "data" se encuentran todos los archivos necesario para la instalación, bien sea recursos como imágenes, plugins, bloques, documentación y demás.

* En el archivo "Extension.php" se alojan las instrucciones en lenguaje PHP para la instalación del paquete, parches al core, creación, copia y eliminación de archivos.

* En el fichero "INSTALL.TXT" opcionalmente se situa información de cómo se instala la extensión al requerir cosas especiales como dependencias en el sistema operativo y demás.

* En el fichero "LICENSE.TXT" el texto de la licencia.

* En el fichero "README.TXT" información útil para la persona que aquiere la extensión.

2. Se crea la opción de Instalación del paquete en el módulo "development/plugin" que está en los bloques de SARA.
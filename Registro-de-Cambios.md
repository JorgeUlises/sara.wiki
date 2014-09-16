**Versión 0.1.1 - 10/03/2013**
* La tabla variable_sesion cambia el campo sesion_id por sesionID
* La tabla variable_sesion agrega un campo expiracion para facilitar el borrado en lote de sesiones expiradas.
* Se arreglan algunas hojas de estilo

**Versión 0.1.0 - 09/03/2013**
* Clases y bloques mejor ordenados.
* Uso de patrones de software
* Ahora la variable configuración "desaparece" y estos datos se manejan a través de un ejemplar de la clase Configurador, por obvias razones es singleton y utiliza los métodos de acceso getVariableConfiguracion() y setVariableConfiguracion() para gestionar las variables.
* Ahora cada bloque puede tener su propio js y su propio css.
* La página ya no utilizan tablas para su estructura sino que utiliza <div>.
*Los subsistemas ahora se renombran a perfiles para aclarar que estos agrupan páginas es un esquema de seguridad restringida. Es decir, todas las páginas de un perfil deben estar agrupadas.
* SARA ahora si puede ser instalado en postgresql, mysql u oracle
* Un mejor manejo del maquetado. Si una sección no tiene bloques no se presenta.
* Los bloques pueden agruparse en la carpeta bloques utilizando el campo grupo de la tabala bloque
* Las clases se han agrupado conforme a la funcionalidad que describen.
* La clase pagina se reescribió totalmente y se constituye ahora en un componente que utiliza varias clases (ArmadorPagina, ProcesadorPagina, entre otras), esto hace que la depuración sea más rápida
* Se evita la página en blanco que salía después de procesar un bloque.
* SARA tiene un repositorio OFICIAL por lo que se espera que todos trabajemos sobre la misma versión.

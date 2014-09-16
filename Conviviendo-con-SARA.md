* [Trabajando con formularios](https://github.com/cartago/sarasource/wiki/formularios)
* [Trabajando con AJAX](https://github.com/cartago/sarasource/wiki/ajax)


Ejecutar una clausula SQL a una conexión
------------------------------
Si la conexión no existe, trata de crearla a partir de los datos almacenados en la tabla dbms


```php

//configuracion es el nombre de la conexión principal de SARA - se crea de forma automática tomando los
//datos de config.inc.php
$conexion="configuracion";
$esteRecursoDB=$this->miConfigurador->fabricaConexiones->getRecursoDB($conexion);
$esteRecursoDB->ejecutarAcceso($cadenaSql,"acceso");

```

Crear una nueva conexión
------------------------------
A partir de los datos guardados en la tabla dbms:
```php
$conexion="principal";
$this->miConfigurador->fabricaConexiones->setRegistroDB($conexion,"tabla");

```
Que hace:

1. Busca un registro en la tabla dbms cuyo nombre sea: principal

2. Si lo encuentra crea una conexión con los datos del registro. 

3. La conexión se registra en el arreglo $misConexiones del objeto fabricaConexiones declarado en la clase Configurador. 

A partir de ese momento ya esta disponible para todos los scripts que creen un objeto de la clase Configurador.
 
Ruta del Bloque
------------------------------
Las rutas de los bloques se guardan en el objeto de la clase Configurador:
```php
$this->miConfigurador->getVariableConfiguracion("rutaUrlBloque");
$this->miConfigurador->getVariableConfiguracion("rutaBloque");

```

Armando formularios
--------------------------------------------------

De forma predeterminada SARA coloca una división para contener cada uno de los controles de un formulario. Si se quiere evitar este comportamiento solo basta con definir:

```php
$atributos["sinDivision"]="true";
```
Para los campos que se desee.

## Marcar campos obligatorios
Si se quiere colocar un asterisco frente a un campo obligatorios basta con definir:
```php
$atributos["etiquetaObligatorio"]="true";
```
## Pasar datos entre páginas
Puede hacerse a través de variables de sesión, o a través de un campo oculto pasado por REQUEST. Este campo DEBE llamarse formSaraData pues es el que está registrado como campo especial en el código fuente de SARA.

Simplemente colocar al final de cada formulario:
```php
//-------------Control cuadroTexto con campos ocultos-----------------------
//Para pasar variables entre formularios o enviar datos para validar sesiones
$atributos["id"]="formSaraData"; //No cambiar este nombre
$atributos["tipo"]="hidden";
$atributos["obligatorio"]=false;
$atributos["etiqueta"]="";
$atributos["valor"]=$valorCodificado;
$atributos["sinDivision"]="true";
echo $this->miFormulario->campoCuadroTexto($atributos);
```
Y listo, los valores codificados que tenga la variable $codificado, serán tratados por el script como si fuesen campos del formulario.

## Manejo de funciones js
SARA permite que cada bloque defina sus propias funciones javascript. Estas deben ir en un carpeta llamada css, la cual contiene un archivo denominado Script.php cuya función es definir cuales funciones se registran.

Se tienen dos arreglos: $funcion y $ embebido, en el primero se guardan las rutas de los archivos .js a incluir y en el segundo se define si el contenido debe ser incrustado (inline) o no (link). Para el caso de las páginas que utilizan jquery, si es necesario, debe existir un archivo llamado ready.js. El contenido de todos los ready.js de los bloques se colocarán en el cuerpo de la función $(document).ready(function() {..}

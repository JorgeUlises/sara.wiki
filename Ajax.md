SARA es compatible con jquery ajax y este es por tanto el mecanismo recomendado para gestionar peticiones AJAX.

El procedimiento es:

1. Crear un archivo llamado **ajax.php** y colocarlo en la carpeta **script**.
2. Crear un archivo llamado **procesarAjax.php** y colocarlo en la carpeta **funcion**.
3. Agregar un llamado a procesarAjax.php en la clase Funcion.php del bloque.
4. Asegurarse que se procesan las variables en bloque.php

##ajax.php

El archivo ajax.php se utiliza para registrar la función, o las funciones, javascript que se invocan para gestionar las peticiones ajax. Se recomienda revisar la documentación de jquery ajax, para comprender la estructura de dichas funciones.

Es necesario registrar su inclusión en el archivo **Script.php**. (Agregando la línea: include("ajax.php");)

### Atributo url

El atributo **url** que espera dicha función, corresponde a un enlace estándar a una página SARA, que tiene codificadas las siguientes variables:

1. pagina=[nombre de la pagina que contiene el bloque]
2. action=index.php
2. procesarAjax=true
3. bloqueNombre=[nombre_del_bloque]
4. bloqueGrupo=[grupo_del_bloque(carpeta donde está el bloque)]
5. funcion=[nombre de la función PHP que va a procesar la petición, debe existir en procesarAjax.php]

##  procesarAjax.php

Conjunto de funciones que procesan la petición Ajax. Debe retornar un string con el formato requerido por la respuesta ajax ( text, html, xml, json, jsonp, o script).

## bloque.php
En el archivo bloque.php asegurarse que se toman las variables que vienen por ajax. 
Desde la versión 1.0.0.1 esto se incluye en el bloqueBase, sin embargo en vesiones anteriores debe colocarse.

```php

if(isset($_REQUEST["procesarAjax"])){
    $estaClase="Bloque".$_REQUEST["bloqueNombre"];
    $unBloque["nombre"]=$_REQUEST["bloqueNombre"];
    $unBloque["grupo"]=$_REQUEST["bloqueGrupo"];
}else{
    $estaClase="Bloque".$unBloque["nombre"];
    $this->miConfigurador->setVariableConfiguracion("esteBloque",$unBloque);
}
```

## Frontera.php
En la clase Frontera.php debe agregarse un llamado a procesarAjax.php. Usualmente es algo como:
```php

function procesarAjax(){
    include_once($this->ruta."funcion/procesarAjax.php");
}


function action() {
.
.
.
if (isset ( $_REQUEST ['procesarAjax'] )) {
        $this->procesarAjax();
    }else {
        ....
    }
}
.
.
.
}
```

Ejemplo:
## Caso:
Cuando un usuario digita una cadena en un cuadro de texto, se realiza una petición ajax para mostrar un listado de sugerencias a partir de los datos almacenados en una base de datos. Se utiliza jQuery y el plugin autocomplete

### Archivo ajax.php
```php
<?php
/**
 * 
 * Importante: Si se desean los datos del bloque estos se encuentran en el arreglo $esteBloque
 */
//URL base
$url=$this->miConfigurador->getVariableConfiguracion("host");
$url.=$this->miConfigurador->getVariableConfiguracion("site");
$url.="/index.php?";

//Variables
$cadenaACodificar="pagina=".$this->miConfigurador->getVariableConfiguracion("pagina");
$cadenaACodificar.="&procesarAjax=true";
$cadenaACodificar.="&action=index.php";
$cadenaACodificar.="&bloqueNombre=".$esteBloque["nombre"];
$cadenaACodificar.="&bloqueGrupo=".$esteBloque["grupo"];
$cadenaACodificar.=$cadenaACodificar."&funcion='nombre'";

//Codificar las variables
$enlace=$this->miConfigurador->getVariableConfiguracion("enlace");
$cadena=$this->miConfigurador->fabricaConexiones->crypto->codificar_url($cadenaACodificar,$enlace);

//URL definitiva
$urlFinal=$url.$cadena;

//Registra la función javascript suponiendo que existe un control de texto cuyo id es entrada
?>
<script type='text/javascript'>
$("#entrada").autocomplete({
	source: function( request, response ) {
		$.ajax({
			url: "<?php echo $urlFinal?>",
			dataType: "json",
			data: {
				featureClass: "P",
				style: "full",
				maxRows: 12,
				buscar: request.term
			},
			 success: function(data) {
				 response($.map(data, function( item,i ) {
				 return item;
				 }));
				 }
		});
	},
	
	minLength: 3,
	autofocus:true,

	open: function() {
		$( this ).removeClass( "ui-corner-all" ).addClass( "ui-corner-top" );
	},
	close: function() {
		$( this ).removeClass( "ui-corner-top" ).addClass( "ui-corner-all" );
	},

	select: function(event, ui) {
        event.preventDefault();
        $(elem).val(ui.item.label);
	},

    focus: function(event, ui) {
        event.preventDefault();
        $(elem).val(ui.item.label);
    }    
    
	
});
};
```

Archivo procesarAjax.php

```php
<?php
//Realizar la búsqueda
$conexion = "gearbox";
$esteRecursoDB = $this->miConfigurador->fabricaConexiones->getRecursoDB($conexion);
$cadena_sql = $this->sql->cadena_sql("buscarTipoSuministro", $_REQUEST["buscar"]);
$registro = $esteRecursoDB->ejecutarAcceso($cadena_sql, "busqueda");
//Armar la respuesta JSON
if ($registro) {
	$respuesta = '[';
	foreach ($registro as $fila) {
		$respuesta.='{';
		$respuesta.='"label":"' . $fila[1] . '",';
		$respuesta.='"value":"' . $fila[0] . '"';
		$respuesta.='},';
	}
	$respuesta = substr($respuesta, 0, strlen($respuesta) - 1);
	$respuesta.=']';
	echo $respuesta;
} else {
	echo '[{"label":"No encontrado","value":"-1"}]';
}
?>
```













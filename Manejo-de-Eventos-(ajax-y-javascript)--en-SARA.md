Los eventos son características determinadas que permite realizar una acción sin necesidad de recargar una página html.

Los eventos generalmente en html son declarados de la siguiente manera:

< id=ejemplo name=myejemplo type=text (evento)=(accion que desea ejecutar en ajax o javascript) >

En el framework SARA se pueden realizar manejo de eventos por medio de peticiones de ajax y javascript. 

A continuación se presentan los requisitos para iniciar :

1. Tener una correcta instalación de framework SARA.
2. Tener un formulario con tres tipos de controles para ejecutar los ejemplos.

EJEMPLO 1:

En el primer ejemplo se ejecuta un evento sencillo, al realizar cualquier cambio sobre el control, se presenta un mensaje, el control es un cuadro texto.

1. Creando el formulario

2. Creando un control cuadro de texto en Sara.

        >   //-------------Control CuadroTexto-----------------------
>         <?php
>    $esteCampo = "personaje";
>    $atributos ["id"] = $esteCampo;
>    $atributos ["etiqueta"] = $this->lenguaje->getCadena ( $esteCampo );
>    $atributos ["titulo"] = $this->lenguaje->getCadena ( $esteCampo . "Titulo" );
>    $atributos ["tabIndex"] = $tab ++;
>    $atributos ["obligatorio"] = true;
>    $atributos ["tamanno"] = "";
>    $atributos ["tipo"] = "";
>    $atributos ["estilo"] = "jqueryui";
>    $atributos ["columnas"] = "1";
>    $atributos ["validar"] = "required";
>    echo $this->miFormulario->campoCuadroTexto ( $atributos );
>   unset ( $atributos );
>   ?>
> //-------------Fin Control CuadroTexto-----------------------

Para este caso el "id" del control es "personaje".

Este campo se observaría en la pagina de la siguiente manera: 

image:: https://www.dropbox.com/s/jwj6c5i9l16npb0/Primera%20Evento.jpeg [Control Cuadro Texto]


3. Declarando el evento

La declaración del evento se realiza en el archivo: 

nombreBloque/script/ready.php;  //donde nombre bloque es el bloque en el que se
                                //se está trabajando;

Para este ejemplo se utilizará el evento "onchange", el cual ejecutará una acción cuando se realice un "cambio" de estado en el control, que para este ejemplo el cambio de estado es la inserción de caracteres en el campo de texto. 

Una de las formas para asociar un evento a un control es utilizando el "id" del control,
como se presenta a continuación:

$("#id").Evento asociado(function() {
		Acción que se lanzara cuando se accione en Evento asociado
		});>


Para el ejemplo:

	$("#personaje").change(function() {
		alert ("MI PRIMER EVENTO");
		});

Donde:
- El id del control es "personaje",
- El evento asociado al control es "change",
- y la acción que se ejecuta cuando se realiza el evento sobre el control es "function()", que en este caso presenta un mensaje emergente mediante el comando "alert"

image:: https://www.dropbox.com/s/5f22adgpphq6h7m/Evento.jpeg [Mi Primer Evento]


EJEMPLO 2:

En el siguiente ejemplo en vez crear una ventana de alerta afectaremos los atributos de otro control a partir de un evento aplicado a un control.

En este caso se planteara  dos controles,  agregaremos un Control cuadro texto vació y aplicaremos la edición este, que al modificar el primer campo haga una consulta de bases de datos y la respuesta de esta se visualice en el otro campo, el cual no esta habilitado la edición.

El código del Control adicionaL es el siguiente:


//-------------Control cuadroTexto-------------------------------------

$esteCampo = "resultado";
$atributos["id"] = $esteCampo;
$atributos["etiqueta"] = $this->lenguaje->getCadena($esteCampo);
$atributos["titulo"] = $this->lenguaje->getCadena($esteCampo . "Titulo");
$atributos["tabIndex"] = $tab++;
$atributos["obligatorio"] = false;
$atributos["tamanno"] = "20";
$atributos["tipo"] = "";
$atributos["estilo"] = "jqueryui";
$atributos["columnas"] = "1"; //El control ocupa 32% del tamaño del formulario
$atributos["validar"] = "required";
$atributos["categoria"] = "";
$atributos["deshabilitado"] = true;
echo $this->miFormulario->campoCuadroTexto($atributos);
unset($atributos);

//-------------Fin Control cuadroTexto-------------------------------------


El formulario de visualizaría de la siguiente manera:

image:: https://www.dropbox.com/s/pshr99ooi24e2wy/Formulario2%2B.jpg [Formulario Segundo Ejemplo]

El siguiente paso es haber registrado correctamente una base de datos  en el  framework de SARA la cual en nuestro caso  contendrá una tabla llamada 'personajes' y sera de esta forma:

image:: https://www.dropbox.com/s/lurfq2rwlhi16gb/Tablabase.jpg [Tabla Personajes]

Nuestro primer campo tiene como Id : 'personajes' y el segundo como 'resultado', los pasos seguir son : 

1. Crear un archivo php, en este caso se llama 'MiScriptAjax.php', que incluye el siguiente código :  

<?php
$valor = "evento";
$cadenaFinal = $cadenaACodificar . "&funcion=" . $valor;
$enlace = $this->miConfigurador->getVariableConfiguracion ( "enlace" );
$estaUrl = $url . $this->miConfigurador->fabricaConexiones->crypto->codificar_url ( $cadenaFinal, $enlace );
?>

Y dentro de las sentencias <"script"> y <"/script"> el siguiente código :


function modificar(elem, request, response){
	$.ajax({		
                url: "<?php echo $estaUrl?>",
		dataType: "json",
	        data: {
		     	personaje:	$("#personaje").val()
                       },
 
		success: function(data) { 
			if(data[0]!="Personaje no Valido"){
				$("#resultado").val(data[0].identificacion);
				}else{
					$("#resultado").val(data[0]);
					}
		}					 
	});
};

La primera parte del código hace referencia a la configuración de las variables de la url por la cual se enviarán mas adelante los parámetros, y la segunda parte es la correspondiente a la función que va hacer el envió de los parámetros y obtención, la cual ejecutara el evento de cambio del estado de  control 'personajes'. A la función se le asigno el nombre 'modificar'.

2. Se registrara en el archivo ready.php el evento que ejecutara la función anterior, a diferencia del ejemplo anterior agregaremos la definición de la función que se ejecutara con el evento, el código es el siguiente: 
	
	$("#personaje").change(function() {
        alert("Evento Ejecutado");

	modificar();
		});

El mensaje de alerta permite verificar que se esta ejecutando el evento.

3.El archivo procesarAjax.php esta ubicado dentro de la carpeta funcion del bloque, este tiene como función  procesar las peticiones ajax, en nuestro  ejemplo esta sera la que me permita hacer la consulta de base de datos sobre la tabla 'personajes'. El archivo 'MiScriptAjax.php' enviará los parámetros por medio de tipo de dato Json a través de URL, también se esta capturando el contenido del control 'personaje', que permitirá hacer la consulta de base de Datos, esto ocurre en la lineas de código: 

              $.ajax({
		url: "<?php echo $estaUrl?>",
		dataType: "json",
		data: {
			personaje:	$("#personaje").val()		
		}

		
Luego de esto es enviado a través de la URL y es enviado al archivo procesarAjax.php que contiene en siguiente codigo :

<?php
$conexion = "estructura";
$esteRecursoDB = $this->miConfigurador->fabricaConexiones->getRecursoDB($conexion);

$cadena_sql = $this->sql->cadena_sql("buscarIdentificacion", $_REQUEST['personaje']);
$registro = $esteRecursoDB->ejecutarAcceso($cadena_sql, "busqueda");

if ($registro){
	$respuesta=json_encode($registro);
	echo $respuesta;
}else{
	$registro[0]="Personaje no Valido";
	$respuesta=json_encode($registro);
	echo $respuesta;
}
?>


En la primera parte del código se declaran los parámetros de conexión  a la base de datos, obtiene y ejecuta la cadena sql de la consulta. En la segunda parte se crea un condicional de acuerdo al resultado de la base de datos representándola en el tipo de dato json  (json_encode). 

El resultados del archivo 'procesarAjax.php' son enviados y capturados de nuevo por el archivo 'MiScriptAjax.php' que se da por medio del código:  

success: function(data) { 			
			if(data[0]!="Personaje no Valido"){
				$("#resultado").val(data[0].identificacion);
			    }else{
				$("#resultado").val(data[0]);
		                 } 
	                }

El cual en primera instancia a través success permite capturar los datos enviados que en nuestro caso los capturo con el nombre de data, luego  permitiendo modificar el contenido del control resultado enviando el resultado a este a través de: 

$("#resultado").val(data[0]);

El resultado final se muestra continuación:

image:: https://www.dropbox.com/s/sbeamsnba0hqgk1/Ejemplo2.png [Ejemplo 2]

image:: https://www.dropbox.com/s/nyg7bthwid054jb/Ejemplo2.1.jpeg [Ejemplo 2]

image:: https://www.dropbox.com/s/trvohke1ggrkb2n/Ejemplo.2.4.png [Ejemplo 2]

En este Caso Ingresamos el nombre de un personaje que no esta en la base de datos Haciendo la excepción "Personaje No Valido".

image:: https://www.dropbox.com/s/dg1xsciv5cuhj2l/Ejemplo2.5.png [Ejemplo 2]


EJEMPLO 3:

El tercer ejemplo que vamos a elaborar sera de mayor complejidad, luego que en este se encadenaran diversos eventos, que modificaran el estado de tres controles; el primer control sera el mismo del primer ejemplo el cual recibirá el nombre del personaje, el segundo control sera uno que permita seleccionar y por ultimo el tercero será control de cuadro texto en el que se visualiza una información.

El código de los controles en el tercer ejemplo (recordemos  que el primer control es exactamente al de primer ejemplo) : 

1. Control de selección 

// -------------Control Lista Desplegable-----------------------

$esteCampo = "seleccion";

$atributos ["id"] = $esteCampo;

$atributos ["tabIndex"] = $tab ++;

$atributos ["seleccion"] =0; // 9

$atributos ["evento"] = 2;

$atributos ["limitar"] = false;

$atributos ["tamanno"] = 0;

$atributos ["estilo"] = "jqueryui";

$atributos ["etiqueta"] = $this->lenguaje->getCadena ( $esteCampo );

$atributos ["cadena_sql"] = $this->sql->cadena_sql ( "buscarPaisesConocidos" );

$atributos ["baseDatos"] = "estructura";

echo $this->miFormulario->campoCuadroLista ( $atributos );

unset ( $atributos );


2.Control Cuadro Texto : 

 
//-------------Control cuadroTexto--------------------------------

$esteCampo = "resultado";

$atributos["id"]=$esteCampo;

$atributos["tabIndex"]=$tab++;

$atributos["obligatorio"]=false;

$atributos["etiqueta"]=$this->lenguaje->getCadena($esteCampo);

$atributos["columnas"]=40;

$atributos["filas"]=7;

$atributos["estilo"]="jqueryui";

echo $this->miFormulario->campoTextArea($atributos);

unset($atributos);


Los controles se visualizarían de la siguiente manera en el formulario : 

image:: https://www.dropbox.com/s/4cwzwt1rzw706zi/Ejemplo_3.jpg [Ejemplo 3]

El id de cada uno de los eventos son los siguientes :
 a. Id Control Cuadro texto : 'personaje'.
 b. Id Control Cuadro Selección : 'seleccion'.
 c. Id Control Cuadro texto (Descripción): 'resultado'.

Inicialmente queremos que al ingresar a nuestro formulario  no se puedan manipular  controles 'seleccion' y 'resultado', lo cual se logra agregándole  el atributo 'disable' esto lo haremos dentro de archivo 'ready.php' en donde registramos nuestro eventos y sera de la siguiente manera :

$('#seleccion').attr('disabled','');


$('#resultado').attr('disabled',''); 


El principal evento en en el tercer ejemplo sera el asociado a control 'personaje', luego que este es que desencadenara los próximos eventos, antes de esto crearemos las funciones que se elaboraran dentro del archivo 'MiScriptAjax.php', que son las que se accionaran al ejecutar cualquier tipo de evento al que lo asociemos. 

La primera función a la que nos referiremos sera al de ejemplo numero dos, la cual tiene como nombre  'modificar()', momificaremos y se visualizara de la siguiente manera:



function modificar(elem, request, response){

	<?php

	$valor = "pais";

	$cadenaFinal = $cadenaACodificar . "&funcion=" . $valor;

	$enlace = $this->miConfigurador->getVariableConfiguracion ( "enlace" );

	$estaUrl = $url . $this->miConfigurador->fabricaConexiones->crypto->codificar_url ( $cadenaFinal, $enlace );

	?>

	$.ajax({

		url: "<?php echo $estaUrl?>",

		dataType: "json",

		data: {

			personaje:	$("#personaje").val(),

			pais:	$("#seleccion").val()	

		},

		success: function(data) { 
			
			if(data[0]!="Personaje no Valido"){

				$('#seleccion').html('');

				$("<option value='0'>Seleccione Pais</option>").appendTo("#seleccion");

      $.each(data , function(indice,valor){


				$("<option value='"+data[ indice ].pais+"'>"+data[ indice ].pais+"</option>").appendTo("#seleccion");

      });

                $('#seleccion').attr('disabled','');

				$('#seleccion').removeAttr('disabled');

				 $('#resultado').attr('disabled','');

				}else{

					$("#resultado").val(data[0]);

					$('#seleccion').html('');

				$("<option value='1'>Sin Resultado</option>").appendTo("#seleccion");

					$('#seleccion').attr('disabled','');

					 $('#resultado').attr('disabled','');

		} 

	}
		
			 
	});

};


El código dentro de la sentencia php, hace referencia a los datos que se enviaran después de la url, en la cual incluiremos '$valor', en el cual  se enviara la por medio de '&funcion', la cual sera analizada en procesar ajax más adelante, la siguiente parte hace referencia a la forma que se enviaran los datos a procesaraAjax  que lo recibira como un '$_REQUEST['variable enviada']'. El 'succes' hace referencia   directamente a la respuesta emitida por porcesarAjax, la cual permitirá desplegar los siguientes eventos:

1. Eliminar el contenido del control 'seleccion':


		$('#seleccion').html('');


2.  Crear las opciones  dentro de nuestro control de selecionar ('seleccion') que vendrán dentro de la variable 'data'.


  $.each(data , function(indice,valor){


            $("<option value='"+data[ indice ].pais+"'>"+data[ indice ].pais+"</option>").appendTo("#seleccion");

  });



3. Desbloquear el control 'seleccion' que inicialmente tenia el atributo 'disabled'.


  			$('#seleccion').removeAttr('disabled');


Luego se elabora una condición la cual en caso de que 'data' contenga la en  valor : 'Personaje no Valido', que ejecutara: 


				$("#resultado").val(data[0]);

				$('#seleccion').attr('disabled','');

				$('#seleccion').html('');

				$("<option value='1'>Sin Resultado</option>").appendTo("#seleccion");

				 $('#resultado').attr('disabled','');

  
Lo cual evaluara el valor 'Personaje no Valido' en el control 'resultado', eliminara el contenido de las opciones existentes en el control 'seleccion', evaluara 'Sin Resultado' en el control 'seleccion' y bloqueara este control, también manteniendo el atributo del control cuadro texto 'disabled'.


La siguiente función de MiScriptAjax.php  dependerá directamente  de la dirección que tomo de la función modificar , luego que esta habilita o no  el control 'seleccion' y agrega las opciones a esta.La función toma el nombre de 'seleccionar', la cual se ejecutara cuando se accione un evento sobre el control 'seleccion', la función es la siguiente: 


function seleccionar(elem, request, response){

	<?php

			$valor = "descripcion";

			$cadenaFinal = $cadenaACodificar . "&funcion=" . $valor;

			$enlace = $this->miConfigurador->getVariableConfiguracion ( "enlace" );

			$estaUrl = $url . 

$this->miConfigurador->fabricaConexiones->crypto->codificar_url ( $cadenaFinal, $enlace );

			?>

	$.ajax({

		url: "<?php echo $estaUrl?>",

		dataType: "json",

		data: {

			personaje:	$("#personaje").val(),

			pais:	$("#seleccion").val()		

		},

		success: function(data) {


			$("#resultado").val(data[0].descripcion);

			 $('#resultado').attr('disabled','');
     
			
	}
		
	});

};

La primera parte de código referida a las sentencias de php, permiten enviar atravez de la url la variable '$funcion' en donde más adelante se analizara  por procesarAjax, la segunda parte hace referencia al 'succes' que tomaría el mismo enfoque que se tomo en la primera función del archivo 'MiScriptAjax.php', esta modificara el contenido del control 'resultado'.


Lo correspondiente al 'procesarAjax.php' es la parte más compleja de este ejemplo puesto que esta es la recibe y procesa las peticiones  Ajax, haciendo las consultas correspondientes a base de datos y retornando los resultados de estas. 

La estructuración del 'procesarAjax.php', parte del valor obtenido atravez de la variable '$funcion' que es enviada por 'MiScriptAjax.php', esta es la que permite una serie de consultas de base de datos en donde se definieron variables globales '$registro1' y '$registro2',las cuales son las que se retornan atravez de las funciones que son creadas las cuales dependiendo del valor de '&funcion' que es determinado por las funciones de 'MiScriptAjax.php' , las cuales a su vez son determinadas por los eventos asociados a cada control  nuestro caso seria :

Evento Change -> Control Cuadro texto ('personaje')-> MiScriptAjax.php ( modificar())->&funcion='pais'-> procesarAjax.php (paispersonaje()) ->MiScriptAjax.php (modifica el control 'seleccion')

Esto mismo ocurre con el control 'seleccion',esta en envia un valor '&funcion = descripcion' el cual modifica el control de 'resultado'.

Los eventos registrados en el el 'ready.php' son los siguientes: 


                 $("#personaje").change(function() {
	         modificar();
		 });
 
***change es un evento asociado al cambio de estado del control.

**Opcionalmente podríamos utilizar  keypress que hace referencia al presionar una tecla, en nuestro caso por cada letra presionada se ejecutara el evento.


$('#seleccion').attr('disabled','');


$('#resultado').attr('disabled',''); 	


*** Se le adicionan en comienzo el atributo 'disabled', mantiene bloqueado los controles 'seleccion' y 'resultado', mientras no ocurra un evento con el control personaje´.

   $("#seleccion").change(function() {
      seleccionar();
      });
**Change evento que se ejecuta al cambio de estado del control.


En link del siguiente video se observara como ha sido el resultado de nuestro tercer ejemplo:

[ Ejemplo # 3](https://vimeo.com/76655414)

Es este video se muestra la diferencia entre usar los eventos keypress y change.Tambien se observa que por ejemplo los personaje 'carlos' y 'juan', al no estar registrados no permite visualizar ninguna información relacionadas con estos.

 En el siguiente link  se muestran  los tipos de eventos que se pueden asociar, para la utilización de estos eventos es necesario omitir el 'on' que antecede cada evento:

[Definición y Listado de Eventos.](http://www.htmlquick.com/es/reference/events.html)











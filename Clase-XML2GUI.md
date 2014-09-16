## Descripcción

Es una clase que Convierte un XML especifico a interfaz gráfica usando la clase _FormularioHtml_ 

## ¿Cómo se usa?

### La clase

solo hay que instanciar la clase _XML2GUI_ y llamar el método _convertir_ que recibe como parámetro un XML como _string_

```
<?php
include_once("core/builder/XML2GUI.class.php");

$xml = file_get_contents("php://input");

$miConvertidor=new XML2GUI();
$miConvertidor->convertir($xml);

?>
```

En este ejemplo el XML viene de un POST y se asigna la _cadena_ del POST al método _convertir_

**Nota: si se usa la clase _SimpleXML_ o _DOMDocument_ se debe usar el método _saveXML_** 

Ejemplo:
```
include_once("core/builder/XML2GUI.class.php");

$xmlFile =$dom = new DOMDocument('1.0', 'UTF-8');

//se crea el elemento raiz
$root=$xmlFile->createElement('XML2GUI');

//Formulario para crear los parámetros
//se crea el formulario
$nombreFormulario="parametros";
$formulario=$xmlFile->createElement('formulario');
$formulario->setAttribute("contenedor","si");
$formulario->setAttribute("id",$nombreFormulario);
$formulario->setAttribute("nombreFormulario",$nombreFormulario);

//campo nombre - campoCuadroTexto
$esteCampo="nombre";
$esteNodo=$xmlFile->createElement('campoCuadroTexto');
$atributos['id']=$xmlFile->createElement('id',$esteCampo);
$atributos['etiqueta']=$xmlFile->createElement('etiqueta',utf8_encode($this->lenguaje->getCadena($esteCampo)));
$atributos['titulo']=$xmlFile->createElement('titulo',utf8_encode($this->lenguaje->getCadena($esteCampo."Titulo")));
$atributos['tabIndex']=$xmlFile->createElement('tabIndex',$tab++);
$atributos['obligatorio']=$xmlFile->createElement('obligatorio',true);
$atributos['tamanno']=$xmlFile->createElement('tamanno',30);
$atributos['estilo']=$xmlFile->createElement('estilo');
$atributos['validar']=$xmlFile->createElement('validar','required');
foreach ($atributos as $att) $esteNodo->appendChild($att);
$formulario->appendChild($esteNodo);
unset($atributos);
unset($esteNodo);

//se agregan elementos a raíz
$root->appendChild($formulario);
$xmlFile->appendChild($root);

//convierte
$miConvertidor=new XML2GUI();
$miConvertidor->convertir($xmlFile->saveXML());

```
### El XML

ya que se usan los métodos de la clase _FormularioHtml_ los nombres de los nodos de los XMLs son los nombres de los metodosde esta misma que usa esta clase.

para comenzar es necesario establecer como contenedor principal la etiqueta _XML2GUI_

```
<?xml version="1.0" encoding="UTF-8"?>
<XML2GUI>
</XML2GUI>
```

adentro van los diferentes elementos, existen 3 tipós 

   1. los contenedores

    son los objetos que en la clase _FormularioHtml_ reciben como parámetro _tipo_ y _atributos_ estos son:
      
      *  marcoFormulario
      *  marcoAgrupacion
      *  marcoAgrupacion
      *  formulario
      *  agrupacion
      *  division

    la etiqueta tiene que tener alguno de estos nombres y como atributos recibe los mismos que recibe el
    método correspondiente de la clase. adicionalmente tiene que tener el atributo _contenedor="si"_   
    ejemplo:

    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <XML2GUI>
       <formulario contenedor="si" id="forma2" tipoFormulario="multipart/form-data" metodo="POST"
       nombreFormulario="forma2">
		<division contenedor="si" id="division">
		</division>
	</formulario>
     </XML2GUI>
    ```

   aquí hay un formulario (form) y contiene una división (div).

   2. los objetos

    son los objetos que en la clase _FormularioHtml_ reciben como parámetro _atributos_ estos son:

      *  recaptcha
      *  campoCuadroTexto
      *  campoFecha
      *  cuadroMensaje
      *  campoMensaje
      *  campoTextArea
      *  campoBoton
      *  campoBotonRadial
      *  campoCuadroSeleccion
      *  campoImagen
      *  campoCuadroLista
      *  campoTexto
      *  campoMensajeEtiqueta
      *  campoMapa
      *  listaNoOrdenada
    
       los atributos son etiquetas contenidas, donde el nombre de la etiqueta es el nombre del atributo y 
       el valor que contiene la etiqueta es el valor que contiene el atributo.

      ejemplo:

    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <XML2GUI>
       <formulario contenedor="si" id="forma2" tipoFormulario="multipart/form-data" metodo="POST"
       nombreFormulario="forma2">
		<division contenedor="si" id="division">
			<campoMensaje>
				<id>idMensaje</id>
				<tamanno>pequenno</tamanno>
				<mensaje>este mensaje</mensaje>
			</campoMensaje>
		</division>
	</formulario>
     </XML2GUI>
    ```

    usando el ejemplo anterior, dentro de la division (div), se encuentra un campo mensaje (span), donde 
    ``_<id>idMensaje</id>_`` es la etiqueta que relaciona el id del elemento ``_<tamanno>pequenno</tamanno>_`` es
    el atributo tamaño del método campoMensaje y así mismo con los demás.

    si se requiere saber exactamente los atributos de cada objeto consultar la clase _FormularioHtml_ y ver 
    los parámetros que reciben cada uno de los métodos.

   3. el espacio

    se debe agregar la eiqueta _campoEspacio_ para agregar un espacio, agregandolo al ejemplo anterior

    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <XML2GUI>
       <formulario contenedor="si" id="forma2" tipoFormulario="multipart/form-data" metodo="POST"
       nombreFormulario="forma2">
		<division contenedor="si" id="division">
                        <campoEspacio></campoEspacio>
			<campoMensaje>
				<id>idMensaje</id>
				<tamanno>pequenno</tamanno>
				<mensaje>este mensaje</mensaje>
			</campoMensaje>
		</division>
	</formulario>
     </XML2GUI>
    ```

## Probar el XML

para probar el XML es posible usar una herramienta de la carpeta DEVELOPMENT, para cual es necesario acceder a la URL _http://``<<nombre del sitio sara>>``/development/XML2GUI/_  allí se mostrará una interfaz en la cual es posible cargar XML desde una URL o editarlo directamente; se envía el XML y retorna la interfaz gráfica. 
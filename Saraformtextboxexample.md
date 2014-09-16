```php
$esteCampo="fecha";
$atributos["id"]=$esteCampo;
$atributos["etiqueta"]="Fecha de Ingreso:";
$atributos["tabIndex"]=1;
$atributos["obligatorio"]=true;
$atributos["tamanno"]="";
$atributos["tipo"]="";
$atributos["titulo"]="Fecha de ingreso del trabajador.";
$atributos["estilo"]="jqueryui";
$atributos["validar"]="required, minSize[3]";
$atributos["categoria"]="fecha"; //Para evitar un error al validar un datepicker
echo $this->miFormulario->campoCuadroTexto($atributos);
```
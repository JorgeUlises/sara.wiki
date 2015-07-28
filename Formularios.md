Los bloques en SARA pueden ser construidos de la manera en que el programador prefiera. Las siguientes instrucciones aplican si se desean crear formularios al estilo SARA.

Un formulario se construye declarando cada uno de los controles que contiene pasando los atributos en un arreglo.

# Controles
## Cuadro de texto
Se crea al momento de invocar el método campoCuadroTexto() de un objeto de la clase FormularioHtml.

Permite definir los siguientes atributos:

* id: String. Identificador del control en el formulario. 
* name: String. Atributo name del control.  Identifica el control en el arreglo $_REQUEST. La ausencia de este atributo o una cadena vacía produce que el id se utilice como atributo name.
* etiqueta: String. Etiqueta que acompaña al control.
* titulo: String. Atributo title del control. Asocia un tooltip con el valor de este atributo.
* maximoTamanno: Cantidad máxima de caracteres que recibe el control. El valor predeterminado es 100.
* valor: String. Atributo value del control. Valor predeterminado que aparece en el control.
* deshabilitado: String(true/false). Determina si el control es de solo escritura. La ausencia de este atributo o una cadena vacía determinan que el control está habilitado.
* tabIndex: Indica la posición que ocupa el control al momento de recorrer el formulario con la tecla TAB.
* obligatorio: String (true/false). Indica si diligenciar el control es obligatorio.
* tamanno: Entero. Cantidad de caracteres que podrá visualizar el control.
* tipo: String. Tipo del control. Tipos básicos pueden ser: "text", "password". Una cadena vacía "" toma el valor predeterminado de "text".
* estilo: String. Especifica el estilo a aplicar al control (inline). Una cadena vacia indica el estilo predeterminado del control en SARA. La cadena "jqueryui", indica que debe utilizarse los estilos definidos en los CSS de jqueryui.
* validar: String. Cadena que contiene las reglas de validación respecto al plugin jqueryValidatorEngine. El total de reglas y como definirlas se puede consultar en: http://posabsolute.github.io/jQuery-Validation-Engine/
* data-validation: Cadena que contiene las reglas de validación respecto al plugin ketchup. El total de reglas y como definirlas se puede consultar en: http://demos.usejquery.com/ketchup-plugin/

[Ejemplo para crear un cuadro de texto](saraFormTextBoxExample)

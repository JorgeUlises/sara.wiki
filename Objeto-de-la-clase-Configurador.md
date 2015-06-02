El objeto de la clase Configurador es quizás el objeto más importante de SARA. El tiene toda la información de las variables globales que utiliza el aplicativo:

1. Variables de configuración.
2. Datos del bloque actual. 
3. Rutas absolutas al bloque actual y url del bloque actual.
4. Una referencia al objeto de la clase FabricaConexiones, que contienen todos los datos de las conexiones abiertas a bases de datos. Ese objeto también tiene una referencia a un objeto Crypto que permite realizar codificaciones y decodificaciones de cadenas.
5. Referencia a un objeto de la clase global Lenguaje. Con lo que se tiene acceso al locale general del aplicativo (cadenas de texto por lenguaje que aplican para todo el aplicativo).
6. Una referencia a la última conexión a base de utilizada.

Un estudio detallado de dicha clase se recomienda. (core/manager/Configurador/)


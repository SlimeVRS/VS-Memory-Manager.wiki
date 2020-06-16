* **Creación de punteros**:

Permite al usuario crear punteros de diferente tipo de datos (int, string, char, bool, long, double y float).

* **Control de la app a traves de consola**:

Permite al usuario crear punteros locales y remotos en la consola con solo ejecutar el proyecto.

* **Conexion al server mediante una contraseña**:

Con una contraseña, IP y puerto específico, el usuario puede ingresar al servidor  visualizar el heap visualizer.

* **Disminuir contador de forma remota al Garbage Collector**:

Si el puntero es remoto, el contador del GC disminuirá de forma remota, actualizando su información con la memoria remota y por último, al servidor.

* **Agregar una instancia remota al Garbage Collector**:

Al crear un puntero de forma remota, este se agregará al GC actualizando su información con la memoria remota y por último, al servidor.

* **Generar un archivo JSON**:

El Garbage Collector permite la creación de un archivo JSON para que el usuario pueda acceder a el de forma rápida.

* **Reducir el contador del Garbage Collector**:

Al eliminar una instancia del GC, su contador también disminuirá actualizando su información con la memoria remota y por último, al servidor.

* **Aumentar el contador del Garbage Collector**:

Al crear una instancia del GC, su contador también aumentará actualizando su información con la memoria remota y por último, al servidor.

* **Agregar instancias al Garbage Collector**:

Al crear una instancia, esta será agregada al Garbage Collector actualizando su información con la memoria remota y por último, al servidor.

* **Conexion entre Cliente-Servidor**:

Permite al usuario conectarse al servidor y extraer el GC del mismo utilizando un aIp, puerto y contraseña específica.
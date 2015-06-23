# REST

La librería REST no posee requisitos específicos de Toba y puede utilizarse de manera standalone en otros sistemas. Para las versiones de Toba 2.5 y 2.6 se encuentra ubicada en [php/lib/rest](https://repositorio.siu.edu.ar/svn/toba/trunk_versiones/2.6/php/lib/rest). En cambio, a partir de la versión 2.7 de Toba, la misma se encuentra dentro de la carpeta php/vendor/siu-toba/rest, haciendo referencia a [SIU-Toba/rest](https://github.com/SIU-Toba/rest) mediante el esquema de composer.

## Creación de una API REST

La definición de una API REST se basa en convenciones y no requiere especificar metadatos.

###Definición de Recursos

Toda información que pueda ser nombrada es un Recurso, por ejemplo: documentos, imagenes, colecciones de otros recursos, tablas definidas en una base de datos, etc.
Los recursos a publicar/compartir para un determinado proyecto deben indicarse mediante una clase PHP dentro de la carpeta /proyectos/nombre_proyecto/php/rest/. Por Ejemplo:

    php/rest/recurso_personas.php: se publica en  http://../rest/personas
    php/rest/personas/recurso_personas.php: se publica en  http://../rest/personas
    php/rest/recurso_deportes.php: se publica en  http://../rest/deportes 

Las clases de los recursos deben tener el prefijo 'recurso_', por ejemplo, para el recurso 'personas', se debe definir la clase recurso_personas.php. Cualquier otra clase definida sin dicho prefijo, no será interpretada como recurso.

Cada acceso al recurso tiene asociado un método en la clase del mismo, recibiendo como parámetros la parte dinámica de la URL. Por ejemplo, para el siguiente recurso se utiliza el parametro id como identificador:

    function get($id) equivale a GET /rest/{id}: retorna un recurso puntual
    function delete($id) equivale a DELETE /rest/{id}: elimina un recurso puntual
    function put($id) equivale a PUT /rest/{id}: modifica parte de los atributos del recuso 
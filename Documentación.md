#Documentación de APIs REST

La documentación se genera en base a los annotations del código y el método _get_modelos() de cada clase. Los modelos se utilizan para definir tipos de datos compuestos (Persona, Docente, Recibo, etc) y luego pueden referenciarse desde las anotaciones de cada método. Por ejemplo, para indicar que el método get_list() de la clase recurso_personas retorna una lista de **Persona**, o para indicar el formato del objeto que espera el método post_list() es una **Persona**.

##Anotaciones de los métodos

A continuación se muestra un método anotado de ejemplo y se detallan los tipos de anotaciones y su función:

```php
    /**
     * GET /cursos
     *
     * @param_query $estado string (defecto: A) [A\B] Filtra cursos activos o en baja
     *
     * @param_query $limit integer (defecto: 20) Limitar a esta cantidad de registros
     * @param_query $page integer página
     * @param_query $order string (defecto: +curso) +/-[curso,nombre] Ordena por el/los campos
     *
     * @notes  Los cursos agrupan comisiones y ofrecen consultas convenientes para sistemas externos, como los alumnos que deberían conformar el curso.
     *   Los Filtros se definen como 'condicion;valor' donde 'condicion' puede ser: <br/>
     *     [entre| es_mayor_que| desde| es_mayor_igual_que| es_menor_que| es_menor_igual_que| hasta| es_igual_a| es_distinto_de| contiene| no_contiene|   
     *     comienza_con| termina_con]
     *	
     * @summary       Lista de Cursos
     * @response_type array {"$ref":"Curso"}
     * @errors 200 Exito
     * @errors 400 Error en los parámetros
     */
	function get_list()

```

###Parámetros
Hay 3 tipos de parámetros en una API.

 * **Identificador de recursos**: es el que aparece en la URL de la API. Por ejemplo _GET /personas/{id_persona}_. El valor del mismo se obtiene del **nombre del parámetro en el propio código php**. En el caso mencionado, la declaración sería _recurso_personas::get($id_persona) {}_.

 * **Parámetros de la url (query string)**: son aquellos especificados luego del **"?"**, por ejemplo _GET /personas?param1=abc&param2=xyz_. Para especificarlos en la documentación se usa la anotación **@param_query $[nombre] [tipo] [descripcion]**

 * **Parámetros del cuerpo del mensaje (body)**: son aquellos enviados con formato json en el cuerpo del mensaje. Generalmente son del tipo de algún modelo (objeto) y se representan con la anotación **@param_body $[nombre] [Modelo|tipo] [descripcion]**

##Otros

 * **@notes** se utiliza para documentar comentarios destinados a los consumidores de la API
 * **@summary** una descripción breve que se muestra en el listado global de lo métodos junto a cada uno.
 * **@response_type** el tipo de la respuesta. Puede ser un tipo simple, o si es un arreglo (el formato de Swagger es: **array {"$ref":"[ID_Modelo]"}**)
 * **@errors** se utiliza para indicar los distintos estados y descripciones de la respuesta. Si denomina errors porque asi lo era en la versión anterior de Swagger pero se utilizan para indicar también los casos de éxito.




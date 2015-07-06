# Testing

El testeo automatizado se basa en la librería PHPUnit. Cada operación que desea testear puede tener sus particularidades y será necesario testearla de diferentes maneras. Es recomendable leer la referencia de PHPUnit para entener el funcionamiento básico. En particular, es importante comprender el funcionamiento de los 'Test Doubles' o 'Mocks'. http://phpunit.de/manual/current/en/index.html

Por otro lado, es necesario cierto conocimiento de la librería de REST para poder 'mockear' los aspectos que no se desean testear (no se desean controlar), y focalizarse en los aspectos del negocio que se requieren probar automatizadamente. Se provee una clase base con funcionalidades comunes en php/lib/rest/toba/rest_test_case.php, de la cual se pueden extender los casos de test. Para operaciones más avanzadas se deberá investigar el funcionamiento de la librería y crear mocks propios para reemplazar las dependencias que se requieran.

##Estructura

###Instalación recomendada

Se recomienda instalar [PHPUnit](http://phpunit.de) globalmente de la siguiente manera (linux):

```bash
#Debian/Ubuntu
sudo apt-get install phpunit

#Sino
wget https://phar.phpunit.de/phpunit.phar
chmod +x phpunit.phar
mv phpunit.phar /usr/local/bin/phpunit
```
###Ejecutar Tests

Para correr los tests se debe ejecutar por medio de un archivo de configuración que se encargar de cargar los autoload de Toba y la librería. El mismo se ubica por convención adentro de la carpeta /test de cada proyecto

```bash
phpunit -c test/php-unit.xml 
```


###Convenciones

 * Crear la carpeta 'test' a la altura de php, metadatos, www, etc., de forma tal que sea 'gemela' de php (es decir, imite la estructura de dicha carpeta).
 * Crear los archivos bootstrap_test.php y php-unit.xml en la carpeta /test para inicializar los tests (Copiar y configurar los ejemplos desde toba referencia).
 * Para testear una clase [clase], crear un archivo [clase]Test.php en la carpeta gemela, dentro de /test
 * Para cada clase de test; Si es un test de la API REST extender la clase php/lib/rest/toba/rest_test_case.php o hija, sino hacerlo de PHPUnit_Framework_TestCase o hija.
 * El nombre de los métodos de test, comienzan con test, y luego una referencia al método que testea y/o al aspecto que testea, por ejemplo testGetListFiltro, testGetList, etc.



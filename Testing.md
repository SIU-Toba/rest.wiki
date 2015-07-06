# Testing

El testeo automatizado se basa en la librería PHPUnit. Cada operación que desea testear puede tener sus particularidades y será necesario testearla de diferentes maneras. Es recomendable leer la referencia de PHPUnit para entener el funcionamiento básico. En particular, es importante comprender el funcionamiento de los 'Test Doubles' o 'Mocks'. [http://phpunit.de/manual/current/en/index.html]

Por otro lado, es necesario cierto conocimiento de la librería de REST para poder 'mockear' los aspectos que no se desean testear (no se desean controlar), y focalizarse en los aspectos del negocio que se requieren probar automatizadamente. Se provee una clase base con funcionalidades comunes en php/lib/rest/toba/rest_test_case.php, de la cual se pueden extender los casos de test. Para operaciones más avanzadas se deberá investigar el funcionamiento de la librería y crear mocks propios para reemplazar las dependencias que se requieran.

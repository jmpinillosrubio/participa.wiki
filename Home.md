# Introducción
Planteada la necesidad en el momento actual de poner en marcha un sistema que permita realizar una votación telemática segura con un sistema de verificación en dos pasos que permita garantizar por un lado la autenticidad del voto y de su emisor, y por otra parte que impida la existencia de votos repetidos y tras revisar los sistemas comerciales existentes, se adopta una solución sencilla escrita en PHP que utiliza un sistema de verificación mediante SMS y que solo permite votor a las personas que figuren en el censo de la aplicación. 

# Configuración
El sistema funciona de la siguiente manera, antes de lanzar la votación, en la etapa de configuración, se debe introducir en el fichero _dni.txt_, la lista de los números de documento sin la letra, a los que se les permitirá efectuar la votación. Además, se debe introducir en el fichero _telefonos.txt_, al igual que en el anterior, uno por línea, la lista de teléfonos móviles que cada persona utilizará para la verificación. De esta forma, al asociar el DNI con el teléfono, se evita la posibilidad de que una persona que conozca el DNI suplante a otra utilizando un móvil distinto. 

Una vez preparado de esta forma el sistema de votación, la pregunta que se lanzará, se introduce en el fichero pregunta.txt y las posibles respuestas, una por línea, en el fichero respuestas.txt. 

De esta forma, la aplicación ya se encuentra configurada para su funcionamiento. 

# Proceso de votación
El proceso de votación se realiza de la siguiente manera, 

Al acceder a la página se solicita el DNI (sin letra) y el teléfono móvil que se utilizará para la verificación. En este punto hay que recordar que estos datos deben figurar en el censo (dni.txt y telefonos.txt).

![](https://github.com/jmpinillosrubio/participa/raw/main/01Acceso.PNG)

El sistema verifica que los datos se encuentren en los dos ficheros del censo y cuando se comprueba, se revisa que ese número de DNI no haya votado previamente, entonces muestra la siguiente página en la que se solicita un código de verificación al teléfono móvil indicado. 

![](https://github.com/jmpinillosrubio/participa/raw/main/02Verificacion.PNG)

En el siguiente paso, tras verificar que el código recibido en el teléfono, coincide con el introducido, pasamos a la página de votación. 

![](https://github.com/jmpinillosrubio/participa/raw/main/03Votación.PNG)

Una vez realizada la votación, esta finaliza indicando a la persona que acaba de votar el número con el que queda registrada su votación. 

![](https://github.com/jmpinillosrubio/participa/raw/main/04Fin.PNG)

# Sistema de seguridad del proceso
Tanto al intentar acceder como en el momento en el que la votación se graba, el sistema verifica diferentes aspectos, que el DNI se encuentra en el censo, que el teléfono se encuentra en el censo, que el Hash del DNI no está registrado como votación ya realizada previamente, y el código enviado al teléfono móvil.

De esta forma, se pretende garantizar por un lado que no existen votos repetidos de la misma persona, que solo pueden votar las personas que estén en el censo y que se realiza la verificación a través del teléfono móvil. 

## Almacenamiento de los votos realizados
Para poder garantizar el anonimato de los votos, se utiliza un procedimiento relativamente sencillo pero que resulta completamente eficaz. Cuando se profuce la votación, de foma simultanea al almacenamiento del voto emitido, el sistema calcula el Hash MD5 del DNI, convirtiendo este en un código de 32 caracteres hexadecimales que se almacena en un fichero para posteriormente verificar el voto. Este código al proceder de una función Hash no es reversible, es decir, no se puede obtener el DNI tomando como base este código pero sí se puede obtener este código nuevamente tomando el DNI como base, para poder verificar sí se ha votado previamente. Esta verificación se realiza convirtiendo el DNI introducido en el primer paso en en este formato y realizando la busqueda para comprobar si ha votado previamente. Como medida de seguridad adicional, cada vez que se registra una nueva votación, el fichero que contiene los votos se "barajea"de forma que el orden en el que se almacenan los votos no coincide en ningún caso con el orden de los DNI registrados. De esta forma no existe una correlación entre el Hash de los DNIs almacenados y los votos emitidos, resultando imposible asociar el Hash del DNI a un voto determinado, pero sí permite comprobar si ya ha votado. 

## Envío de SMS
Se ha decidido adoptar este sistema por su facilidad de uso para las perosnas que vote, pero modificando el fichero "_verificacion.php_" sería perfectamente posible cambiarlo por un sistema de envío de correos electrónicos o utilizar un bot de telegram para el envío de los mensajes. 

En cuanto al envío de sms, se utiliza una llamada curl a la página de 360nrs, debiendo utilizar el usuario y contraseña de API asignado, aunque como indicamos, esta parte del código se puede modificar para integrar la API de cualquier otro tipo de servicio o el servicio phpmail para el envío de correo electrónico. 


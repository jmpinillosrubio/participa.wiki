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



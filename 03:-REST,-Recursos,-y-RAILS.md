_Antes de que REST llegara a mí (y todo lo demás) casi nunca sabía donde poner las cosas. -Jonas Nicklas on the Ruby on Rails mailing list_.

Con la versión 1.2, Rails introdujo soporte para diseñar APIs consistentes con el estilo REST. Representational state transfer (REST) es un tópico complejo en teoría de la información, y una exploración profunda de él va más allá del alcance de este capítulo. (Ver http://www.ics.uci.edu/~fielding/pubs/dissertations/top.htm, en particular capítulos 5 y 6, además http://rest.blueoxen.net/cgi-bin/wiki.pl). Nosotros tocaremos algunos conceptos clave. En cualquier caso las facilidades para REST en Rails serán utiles para usted incluso si no es un experto o devoto de REST.

La razón principal es que uno de los problemas inherentes que todos los desarrolladores enfrentan es decidir como nombrar y organizar los recursos y acciones de sus aplicaciones. Las más comunes acciones de toda aplicación con base de datos calzan bien dentro del paradigma REST.

##3.1 REST en pocas palabras

REST es descrito por su creador, Rot T. Fielding, como un estilo arquitectónico de redes, específicamente el estilo manifiesto en la arquitectura de la World Wide Web. En efecto, Fielding no es sólo el creador de REST sino también uno de los autores del protocolo HTTP mismo. REST y la web tienen una relación cercana.

Fielding describe REST como una serie de restricciones impuestas sobre la interacción de componentes de un sistema. Básicamente, usted comienza con la proposición de máquinas que pueden hablar con otras, y comienza a reglar ciertas prácticas en unos y otros imponiendo restricciones que incluyen (entre otras) las sigueintes:

* Uso de una arquitectura cliente-servidor
* Comunicaciones sin estados
* Señalización explicita de cahes de respuesta
* Uso de los metodos de requerimientos HTTP: GET, POST, PUT y DELETE

La World Wide Web permite comunicaciones compiladas en REST. Y también permite violaciones a los principios de REST; las restricciones no están siempre ahí a menos que usted las ponga. Para este capítulo, la cosa más importante que debe comprender es que REST está diseñado para ayudarlo a proveer servicios usando el idioma nativo y los constructos de HTTP. Usted encontrará, si las busca, muchas discusiones comparando REST con, por ejemplo, SOAP -la idea clave de los argumentos pro-REST es que HTTP ya lo habilita a proveer servicios, así que no es necesario un nivel semántico sobre él, sólo usar lo que HTTP ya te da.

Una de las ventajas de REST es que crece relativamente bien para sistemas grandes, como la web. Otra es que alienta (manda incluso) el uso de identificadores de larga vida estables (URIs). Las máquinas las unas con las otras enviando requerimientos y respuestas etiquetadas con esos identificadores. Los mensajes consisten en representaciones (manifestaciones en texto, XML, formato gráfico, etc.), recursos (descripciones conceptuales de alto nivel de contenidos), o simplemente encabezados HTTP.

Idealmente al menos, cuando usted le pregunta a una máquina por una representación JSON de un recurso -digamos Romeo y Julieta- usted usará el mismo identificador y el mismo metadata de requerimiento indicando que usted necesita JSON, y usted tendrá la misma respuesta. Y si no es la misma respuesta, hay una razón -como, el recurso que usted esta recuperando es cambiable ("La actual transcripción para Estudiante #3994" por ejemplo).

##3.2 Recursos y representaciones

El estilo REST caracteriza la comunicación entre componentes de sistemas (donde un componente es, un web browser o un servidor) como una serie de requerimientos para los cuales una respuesta son representaciones de recursos.

Un recurso, en este contexto, es un "mapeo conceptual" (Fielding). Los recursos mismo no están atados a una base de datos, un modelo, o un controlador. Ejemplos de recursos incluyen los siguientes:

* La hora del día (actual)
* El historial de prestamos de un libro de la biblioteca
* El texto completo de _El Principito_
* Un mapa de la playa Jacksonville
* El inventario de un almacen

Un recurso puede ser singular o plural, cambiable (como la hora del día) o fijo (como el texto del _El Principito_). Es básicamente una descripción de alto nivel de una cosa que usted está tratando de obtener cuando envía un requerimiento.

Lo que usted obtiene no es nunca el recurso mismo sino una representación de él. Esto es donde REST se transforma en los innumerables tipos de contenido y resultados reales que son las cosas de la web. Un recurso puede, en un punto dado, estar disponible en un número de representaciones (incluso cero). Entonces su sitio puede ofrecer una versión en texto del _El Principito_ pero también una versión en audio. Estas dos versiones pueden ser entendidas como el mismo recurso y pueden ser recuperadas vía el mismo identificador (URI). La diferencia en el tipo de contenido -una representación versus la otra- puede ser negociada separadamente en el requerimiento.

##3.3 REST en Rails

El soporte de REST en Rails consiste en métodos para definir recursos en el sistema de ruteo, diseñado para imponer un estilo´, orden y lógica particular en sus controladores y, consecuentemente, en la forma en que el mundo ve su aplicación. Esto es más que una simple convención de nombres (que también la hay). En el largo esquema de cosas, los beneficios que le trae usar el soporte REST de Rails caen en dos categorías:

* Conveniencia y buanas prácticas automáticas para usted
* Una completa interface REST de los servicios de su aplicación para todos los demás

Usted puede cosechar el primer beneficio incluso si usted no está preocupado por el segundo. De hecho, ese va a ser nuestro foco aquí: lo que el soporte REST en Rails puede hacer por usted en el sentido de hacer más agradable su código y su vida como desarrollador Rails más simple.

Yo no pretendo minimizar la importancia de REST mismo ni la seriedad del esfuerzo de proveer servicios basados en REST. Más bien, esto es un expediente; no podemos hablar de todo, y en esta sección del libro es primariamente acerca del ruteo y cómo hacerlo, así que vamos a favorecer la visión de REST en Rails desde esta perspectiva.

Volviendo a temas prácticos, el foco del resto de este capítulo será mostrar cómo REST soporta el trabajo en Rails, abriendo la puerta a un estudio futuro y práctica, incluyendo el estudio de las disertaciones de Fielding y los principios teóricos de REST. No cubriremos todo aquí, pero lo que cubriremos será compatible con un tópico más amplio.

La historia de REST en Rails comienza con CRUD

##3.4 Ruteo y CRUD

El acrónimo CRUD (create, read, update y delete) es el resumen clásico del espectro de operaciones en una base de datos. Es también una especia de grito de guerra para los practicantes de Rails. Porque nosotros nos dirigimos a nuestras bases de datos a través de abstracciones, estamos propensos a olvidar lo fácil que es. Esto se manifiesta principalmente en nombres excesivamente creativos para las acciones del controlador. Hay una tentación de llamar sus acciones add_item y replace_email_address y cosas como esa. Pero no las necesitamos y usualmente no debieramos hacerlo. Cierto, el controlador no mapea a la base de datos en la forma en que el modelo lo hace. Pero las cosa se simplifican cuando usted nombra sus acciones después de las operaciones CRUD o como cierre a los nombres que esas operaciones puede tener.

Su sistema e ruteo no lo forzará a implementar la funcionalidad CRUD de su aplicación en una forma consistente. Usted puede crear una ruta que mapea una acción con cualquier nombre de acción. Elegir nombres CRUD es una disciplina. Excepto cuando usted usa las facilidades REST ofrecidas por Rails, esto pasa automáticamente.

REST en Rails considera la estandarización de los nombres de las acciones. De hecho, el corazón del soporte REST de Rails es una técnica para crear grupos de rutas nombradas automáticamente -las rutas nombradas que son agrupadas para apuntas a un conjunto predeterminado de acciones.

La lógica es:  es bueno dar nombres basados en CRUD a sus acciones. Es conveniente y elegante usar rutas nombradas. El soporte REST en Rails le da rutas nombradas que apunta a nombres de acciones basados en CRUD. Luego, usar las facilidades REST le permite acceder rápido a algunas buenas prácticas.

_Atajo_ difícilmente describe como un pequeño trabajo que usted hace le produce tanta ganancia. Si usted pone
```
resources :auctions
```

dentro de su archivo _config/routes.rb_, usted habrá creado cuatro rutas nombradas, la cuales, en una forma que se describirá en esta capítulo, conecta con siete acciones del controlador. Y esas acciones tienen nombres tipo CRUD como usted podrá ver.

###3.4.1 Recursos REST y Rails

Como la mayoría de Rails, el soporte para aplicaciones REST es "dogmático" (opinionated); esto es, ofrece una forma particular de diseñar una interface REST, y cuanto más usted juegue en ella, mayor conveniencia cosechará de ella. La mayoría de las aplicaciones Rails están paradas en una base de datos y Rails asume que REST tiende a asociar un recurso muy parecido a un modelo Active Record o un stack modelo/controlador.

De hecho, usted escuchará a personas usar la terminología vagamente. Por ejemplo, ellos dirán que han creado un _book resource_. Lo que quieren decir, en la mayoría de los casos es que ellos han creado un modelo _Book_, un controlador book con un conjunto de acciones CRUD, y algunas rutas nombradas pertinentes al controlador (cortesía de `resources :books`). Usted puede tener un modelo y controlador _Book_, pero que es lo que realmente presenta al mundo como su recurso, en el sentido REST, existe un alto nivel de abstracción: _El Principito_, historia de prestamos, etc.

La mejor forma de obtener un manejo del soporte REST de Rails es ir desde lo que se sabe a lo que no se sabe. En este caso, desde el tópico de rutas nombradas al tópico más especializado de REST.

###Desde las rutas nombradas al soporte REST


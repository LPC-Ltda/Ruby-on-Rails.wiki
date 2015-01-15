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


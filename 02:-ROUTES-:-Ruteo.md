"_Soñé mil nuevos caminos... Desperté y camine por el de siempre." (Proverbio Chino)

El sistema de ruteo en Rails es el sistema que examina el URL de un requerimiento entrante y determina que acción se debe ser tomada por la aplicación. Y hace un poco más que esto. El ruteo de Rails puede ser un hueso duro de roer. Pero resulta que la mayor tenacidad residen en un pequeño número de conceptos. Después de que tienen un puñado de ellos, el resto cae amablemente.

Este capítulo le introducirá en las principales técnicas para definir y manipular rutas. El siguiente capítulo construirá sobre este conocimiento para explorar las facilidades que Rails ofrece para soportar la escritura de aplicaciones que cumplen con los principios de transferencia representacional de estados (REST). Como usted verá, estas facilidades pueden ser de tremenda utilidad para usted incluso si usted no planea escalar las alturas de la teoría REST. Ambos capítulos asumen un conocimiento básico del patrón MVC y de controladores Rails.

Algunos de los ejemplos de estos dos capítulos están basados en una pequeña aplicación de subastas. Los ejemplos son simplificados para que ellos sean comprensibles por si mismos. La idea básica es que hay subastas y que cada subasta comprende la subasta de un ítem. Hay usuarios y ellos envían ofertas.

Gatillar una acción del controlador es el evento principal en el ciclo de vida de una conección a una aplicación Rails. Por lo tanto, hace sentido que el proceso por el cual Rails determina que controlador y cual acción ejecutar deba ser muy importante. Este proceso se encarna en el sistema de ruteo.

El sistema de ruteo mapea URLs en acciones. Esto se hace aplicando reglas que usted especifica usando una sintaxis especial en el archivo _config/routes.rb_. En realidad, esto es sólo código Ruby plano, pero que usa métodos y parámetros especiales, una técnica a veces referida como un lenguaje interno de dominio especifico (DSL). Si usted está usando los generadores de Rails, se agrega código al archivo de rutas automáticamente, y usted tiene un comportamiento razonable. Pero no cuesta mucho trabajo escribir reglas personalizadas y cosechar los beneficios de la flexibilidad del sistema de ruteo.

##2.1 Los dos propósitos del ruteo

El sistema de ruteo hace dos cosas: mapea requerimientos a métodos de acciones del controlador, y habilita la generación dinámica de URLs para su uso como argumentos de métodos como link_to y redirec_to.

Cada regla -o usando el término común, ruta- especifica un patrón, el cual puede ser usado tanto como un template que coincide con URLs y como un modelo para su creación. El patrón puede ser generado automáticamente basado en las convenciones, como en el caso de los recursos REST. Los patrones también pueden contener una mezcla de sub-strings estáticos, slashes (imitanto la sintaxis de una URL), y parámetros posicionales _segment key_ que sirven como "receptores" para los valores correspondientes en las URLs.

Una ruta también puede incluir uno o más llaves de segmentos modificables, en forma de par llave/valor accequibles a la acción del controlador en un hash vía el parámetro _params_. Una pareja de llaves (_:controler_ y _:action_) determinan que controlador y acción serán invocadas. Otras llaves presentes en la definición de la ruta simplemente quedan escondidas para propósitos de referencia.

Poniendo algo de carne en los huesos de esta definición, aquí hay un ejemplo de ruta:
```
get 'recipes/:ingredient' => "recipes#index"
```

En este ejemplo, usted encuentra lo siguiente:

* Verbo HTTP de método restrictivo (_get_)
* String estático (_recipes_)
* Slash (/)
* Llave de segmento (_:ingredient_)
* Mapeo a la acción del controlador

Las rutas tienen una sintaxis muy rica -esta no es la más compleja (ni la más simple)- porque tienen que hacer mucho. Una ruta simple, como la del ejemplo, tiene que proveer suficiente información para hacerla coincidir con una URL existente y para construir una nueva. la sintaxis de la ruta se las ingenia para dirigir ambos procesos.

##2.2 El archivo _routes.rb_
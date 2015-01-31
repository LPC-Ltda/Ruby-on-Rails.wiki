>Cada vez que cosificar algo, usted puede crear algo que encarna un concepto, le da poder para trabajar con ella con más fuerza. Esto es exáctamente lo que va a pasar con `has:many :trough`  -Josh Susser

Las asociaciones de Active Record le permiten expresar declarativamente relaciones entre clases modelo. El poder y legibilidad del API Asociaciones es una parte importante de lo que hace especial trabajar con Rails.

Este capítulo cubre los diferentes tipos distintos tipos de asociatividad de Active Record disponibles mientras ilumina casos de uso y personalizaciones disponibles para cada una de ellas. También miraremos las clases que nos dan acceso a las relaciones mismas.

##7.1 La jerarquía de asociaciones

Las asociaciones típicamente aparecen como métodos en los objetos modelo de Active Record. Por ejemplo, el método `timesheets` puede representar las timsheets asociadas con un `user` dado.
```
user.timesheets
```

Sin embargo, la gente se puede confundir acerca del tipo de objeto por asociación con estos métodos. Esto es porque ellos tiene una forma de enmascaramiento como los antiguos objetos Ruby planos. Por ejemplo, en las versiones previas de Rails, una colección de asociación parecería que retorna un arreglo de objetos, cuando de hecho el tipo retornado es realmente un association proxy. A partir de Rails 4, si le preguntamos a una colección de asociación cual es el tipo de retorna le contará que e un _ActiveRecord::Associations::CollectionProxy_:
```
>> user.timesheets
=> #<ActiveRecord::Association:CollectionProxy []>
```

Esto está mintiendole, aunque muy inocentemente. Los métodos de asociación para asociaciones `has_many` son realmente instancias de _HasManyAssociation_.

El _CollectionProxy_ actua como intermediario entre el objeto que posee la asociación y el objeto actual asociado. Los métodos que son desconocidos para el proxy son enviados al objeto objetivo mediante `method_missing`.

Afortunadamente no es la forma de Ruby preocuparse por la clase actual de un objeto. Qué mensajes responde un objeto es mucho más significante.

La clase padre de todas las asociaciones `has_many` es `CollectionAssociation` y la mayoría de los métodos que define trabajan en forma similar. Antes de profundizar en los detalles de los proxies de asociación,  profundicemos en el tipo más fundamental de asociación usada en las aplicaciones Rails: el par `has_many`/`belongs_to`, usado para definir relaciones uno-a-muchos.

##7.2 Relaciones uno-a-muchos


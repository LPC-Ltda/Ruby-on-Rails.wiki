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
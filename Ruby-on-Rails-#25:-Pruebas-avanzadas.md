Ruby on Rails hereda de Ruby el módulo Test::Unit, el que nos permitirá la automatización de las pruebas que realizaremos cobre distintas acciones en nuestras aplicaciones a través de métodos implementados por nosotros. Debido a que las pruebas son automáticas nos facilitan concentrarnos en su implementación, lo que aporta certidumbre al proyecto.

Cada vez que generamos en Rails nuestros archivos, éste ha ido creando los archivos necesarios para los test.

Hay una diferencia en la sintaxis de los test de Ruby y Rails

[Sintáxis Rails]
<pre>
test "metodo test" do
 ...
 ...
end
</pre>

[Sintáxis Ruby]
<pre>
def test_nueva_persona
 ...
 ...
end
</pre>

### Carpetas TEST

### Fixtures

En ella están los archivos con extensión YAML correspondientes a cada uno de los modelos creados. Para una tabla productos, Rails generará un archivo productos.yml, cuya misión es cargar los datos de prueba para dicha tabla.

[productos.yml]
<pre>
one:
 nombre: MyString
 precio: 1
two:
 nombre: Mystring
 precio: 1
</pre>

### Functional / Controllers

Archivos de prueba de los controladores

[home_controller]
<pre>
require 'test_helper'

class HomeControllerTest &lt; ActionController::TestCase
  test "should get index" do
    get :index
    assert_response :success
  end

  test "should get quienes_somos" do
    get :quienes_somos
    assert_response :success
  end

  test "should get contacto" do
    get :contacto
    assert_response :success
  end

end
</pre>

### Integration

Aquí se realizan pruebas de funcionalidades independientes de controladores y modelos, por ejemplo, probar una tarea donde se pruebe que el registro de la aplicación funciona.

### Performance

Pruebas de rendimiento, la idea es ofrecer al usuario tiempos de espera aceptables

### Unit

Pruebas de los modelos, se crea en la medida que se crean las tablas

### test_helper.rb

Es la configuración por defecto de las pruebas

### Unit Testing

si creamos el scaffold de una tabla

[Consola]
<pre>
rails g scaffold noticia titulo:string cuerpo:text
</pre>

genera un archivo noticia_test.rb

[noticia_test.rb]
<pre>
require 'test_helper'

class NoticiaTest &lt; ActiveSupport::TestCase
 #
 #
 #
end
</pre>

Nuestra clase NoticiaTest hereda de ActiveSupport::TestCase, y esta a su vez de Test::Unit

### Ejecutar Pruebas

[Consola]
<pre>
rake db:test:load
</pre>

Con este comando logramos copiar el esquema de nuestra base de datos desarrollo en la base de datos test, y por ende subir los datos ejemplos ubicados en nuestra carpeta fixtures.

[Consola]
<pre>
ruby -I test test/unit/noticia_test.rb
</pre>

Se ejecuta la prueba directamente

[Consola]
<pre>
rake test:units
</pre>

### Más Opciones

- Copiado

rake db:test:clone - Copia la base de datos del entorno desarrollado en las pruebas. Puede compararse a la realización de dos comandos: db:schema:dump y db:test:load

- Migraciones

rake db:test:prepare - Comprueba si tenemos migraciones pendientes que ejecutar
rake db:test:purge - Elimina la base de datos test

### Aserciones Ruby

- assert(boolean,[msj]) - Asegurarnos que el objeto o expresión sea verdadero pudiendo indicarle un mensaje que se mostrará si falla. El mensaje se muestra si falla

- assert_equal(obj1, obj2, [msj]) obj1 y obj2 son iguales (obj1==obj2), mensaje se muestra si falla

- assert_not_equal(obj1, obj2, [msj]) obj1 y obj2 no son iguales

- assert_same(obj1, obj2, [msj]) (obj1.equal?(obj2))

- assert_not_same(obj1, obj2, [msj])

- assert_nil(obj, [msj]) es nulo

- assert_not_nil(obj, [msj])

- assert_match(expresion regular, string, [msj])

- assert_no_match(expresion regular, string, [msj])

- assert_in_delta(esperado, actual, delta, [msj])

[Ejemplo]
<pre>
precio = 110
assert_in_delta(100.0, precio, 20.0, "El precio deberá estar entre 80 y 120")
</pre>

- assert_throws(símbolo, [msj]) {bloque} - Que el bloque nos devuelva el símbolo indicado

[Ejemplo]
<pre>
assert_throws(:simbolo, "Vacío") { throw :simbolo if [].empty? } #Afirmación correcta
</pre>

- assert_raise(excepcion, excepcion2 ...) {bloque} Que dentro del bloque se lanzan las excepciones indicadas como parámetros

- assert_nothing_raised(excepcion, excepcion2 ...) {bloque}

- assert_instance_of(clase, obj, [msj]) Que el objeto pertenezca a la clase

- assert_kind_of(clase, obj, [msj]) - pertenece a la clase o desciende de ella

- assert_respond_to(obj, metodo, [msj]) - El objeto tiene el método

- assert_operator(obj1, operador, obj2, [msj]) - que los dos objetos relacionados por el operador darán como resultado verdadero.

- assert_send(array, metodo, valor) - que utilizando el método sobre el array será verdadero

- flunk([msj]) - que falla, lo podemos utilizar para los métodos de prueba aun sin terminar

### Aserciones Rails

- assert_valid(registro) - asegurarnos de la existencia de un objeto ESTA EN DESUSO ahora se usa assert(registro.valid?)

- assert_difference(expresion, diferencia=1, mensaje=nil) {bloque} Que el valor devuelto por el bloque junto con la expresión indicada numérica es igual a la diferencia. ???

- assert_no_difference(expresion, diferencia=1, mensaje=nil) {bloque}

### Functional Testing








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







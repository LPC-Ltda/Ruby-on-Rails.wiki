##7.1 Iteración B: Validando!

Partamos validando 
* que todos los string contengan algo antes de que la fila sea agregada. 
* que el precio sea un número positivo válido.
* que el título sea único
* que la url de la imagen sea válida
```
class Product < ActiveRecord::Base
  validates :title, :description, :image_url, presence: true
  validates :price, numericality: {greater_than_or_equal_to: 0.01}
  validates :title, uniqueness: true
  validates :image_url, allow_blank: true, format: {
    with %r{\.(gif|jpg|png)\Z}i, message: 'must be a URL for GIF, JPG, or PNG image.'
  }
end
```

El método `validates()` es el validador estándar de Rails. Puede chequear uno o más campos de modelo contra una o más condociones.

`presence: true` le cuenta al validador que chequee que cada campo nombrado esté presente y su contenido no esté vacío.

No le pedimos que sea mayor que cero porque si se ingresa '0.001' lo aceptará y aparecerá como cero.

Usamos la opción `allow_blank` para evitar múltiples mensajes de error cuando el campo esté en blanco.

Ahora corrimos nuestro test
```
$ rake test
```

Arroja dos errores uno en _should create product_ y otro en _should update product_. La solución es dar data de prueba válida en `test/controllers/products_controller_test.rb

>[rails40/depot_b/test/controllers/products_controller_test.rb]

```
require 'test_helper'
class ProductsControllerTest < AcionController::TestCase
  setup do
    @product = products(:one)
    # Nuevo
    @update = {
      title: 'Lorem Ipsum',
      description: 'Wibbles are fun!',
      image_url: 'lorem.jpg',
      price: 19.95
    }
    # Fin Nuevo
  end

  test "should get index" do
    get :index
    assert_response :success
    assert_not_nil assigns(:products)
  end

  test "should get new" do
    get :new
    assert_response :success
  end

  test "should create product" do
    assert_difference('Product.count') do
      # Nuevo
      post :create, product: @update
    end

    assert_redirected_to product_path(assigns(:product))
  end

  #...
  test "should update product" do
    # Nuevo
    patch :update, id: @product, product: @update
    assert_redirected_to product_path(assigns(:product))
  end

  #...
end
```

##7.2 Iteración B2: Unit Testing y modelos


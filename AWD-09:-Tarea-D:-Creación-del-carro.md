##9.1 Iteración D1: Buscando un carro

Su aplicación necesita dar seguimiento a todos los ítems agregados al carro por el comprador. Para hacer esto, ponemos el carro en la base de datos y almacenamos su identificador único, `cart.id`, en la sesión. Cada vez que venga un requerimiento, podemos recuperar el identificador de la sesión y usarlo para encontrar el carro en la base de datos.

Creemos un carro
```text
$ rails generate scaffold Cart
  ...
$ rake db:migrate
== CreateCarts: migrating ===========================================================
-- create_table(:carts)
  -> 0.0012s
== CreateCarts: migrated (0.0014s) ==================================================
```

Rails hace que la sesión actual luzca como un hash al controlador, así que almacenaremos el ID del carro en la sesión indexado por el símbolo `_cart_id`.

>[rails40/depot_f/app/controllers/concerns/current_cart.rb]

```ruby
module CurrentCart
  extend ActiveSupport::Concern

  private
  
    def set_cart
      @cart = Cart.find(session[:cart_id])
    rescue ActiveRecord::RecordNotFound
      @cart = Cart.create
      session[:cart_id] = @cart.id
    end
end
```

Ponemos el método `set_cart()` en un módulo `CurrentCart` y lo marcamos como privado. Este tratamiento nos permite compartir código común entre controladores y prevenir que Rails lo haga disponible como método de un controlador.

##9.2 Iteración D2: Conectando productos a carros

Un carro continen un conjunto de productos.
```text
$ rails generate scaffold LineItem product:references cart:belongs_to
  ...
$ rake db:migrate
  ...
```

Esto genera

>[rails40/depot_f/app/models/line_item.rb]

```ruby
class LineItem < ActiveRecord::Base
  belongs_to :product
  belongs_to :cart
end
```

A nivel de modelo no hay diferencia entre una simple referencia a una relación `belong_to`. Ambas son implementadas usando el método `belongs_to`.

Necesitamos agregar

>[rails40/depot_f/app/models/cart.rb]

```ruby
class Cart < ActiveRecord::Base
  has_many :line_items, dependent: :destroy
end
```

La parte `dependent: :destroy` indica que la existencia de líneas depende de la existencia del carro. Si destruimos el carro, borrándolo de la base de datos, deseamos que Rails destruya todas las líneas asociadas al carro.


>[rails40/depot_f/app/models/products.rb]

```ruby
class Product < ActiveRecord::Base
  has_many :line_items

  before_destroy :ensure_not_referenced_by_any_line_item

  #...

  private

    # ensure that there are no line items referencing this product
    def ensure_not_referenced_by_any_line_item
      if line_items.empty?
       return true
      else
        errors.add(:base, 'Line Items Present')
        return false
      end
    end
end
```

Definimos un método enganchado "hook" llamado `ensure_not_referenced_by_any_line_item`. Si el método hook retorna false, la fila no será destruida.

Los errores pueden ser asociados a un atributo individual, pero en este caso asociamos el error al objeto base.

##9.3 Iteración D3 Agregando un botón

No hay necesidad de crear un nuevo controlador ni una nueva acción. Usamos el `create()` del controlador. Esta opción determina la URL a usar (/line_items) y el método HTTP (POST).

Si usamos un `link_to` por defecto usa HTTP GET, Desamos usar un POST por lo que usaremos un botón y el método `button_to`.

Como se trata de `create()` usamos la ruta `line_items_path(id:)`.

>[rails40/depot_f/app/views/store/index.html.erb]

```erb
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>

<h1>Your Pragmatic Catalog</h1>

<% cache ['Store', Product.latest] do %>
  <% @products.each do |product| %>
    <% cache ['entry', product] do %>
      <div class="entry">
        <%= image_tag(product.image_url) %>
        <h3><%= product.title %></h3>
        <div class="price_line">
          <span class="price"><%= number_to_currency(product.price) %></span>
          <%= button_to 'Add to Cart', line_items_path(product_id: product) %>
        </div>
      </div>
    <% end %>
  <% end %>
<% end %>
```

Hay un último tema de formateo. `button_to` crea un `<form>` HTML, y ese formulario contiene un `<div>` HTML. Ambos son elementos block que aparecen en la línea siguiente. Si queremos que aparezcan en la misma línea debemos hacer algo de magia CSS para hacerlos inline.

>[rails40/depot_f/app/assets/stylesheets/store.css.scss]

```scss
p, div.price_line {
  margin-left: 100px;
  margin-top: 0.5em;
  margin-bottom: 0.8em;

  form, div {
    display: inline;
  }
}
```

Por último debemos cambiar el método `create()`, para que espere un ID de producto como parámetro del formulario.

>[rails40/depot_f/app/controller/line_items_controller.rb]

```ruby
class LineItemsController < ApplicationController
  include CurrentCart
  before_action :set_cart, only: [:create]
  before_action :set_line_item, only: [:show, :edit, :update, :destroy]

  # GET /line_items
  #...

  def create
    product = Product.find(params[:product_id])
    @line_item = @cart.line_items.build(product: product)

    respond_to do |format|
      if @line_item.save
        format.html { redirect_to @line_item.cart, notice: 'Line item was successfully created.' }
        format.json { render action: 'show', status: :created, location: @line_item }
      else
        format.html { render action: 'new' }
        format.json { render json: @line_item.errors, status: :unprocessable_entity }
      end
    end
  end

end
```

Usamos el objeto `params` para obtener el parámetro `:product_id` desde el requerimiento. Usamos variables locales porque no necesitamos pasar el valor a una vista.

Luego pasamos el producto que encontramos dentro de `@cart.line_items.build`.

Grabamos el line item resultante dentro de una variable de instancia llamada @line_item.

EL resto de este método se hace cargo de manejar los errores. Una vez que la line_item es creada se redirecciona a nuestro carro en lugar de volver sobre el line item. Para eso agregamos `.cart` al final del line item.

Agregemos el test funcional correspondiente

>[rails40/depot_g/test/controllers/line_items_controller_test.rb]

```ruby
test "should create line_item" do
  assert_difference('LineItem.count') do
    post :create, product_id: products(:ruby).id
  end

  assert_redirected_to cart_path(assigns(:line_item).cart)
end
```

Si bien no hemos hablado del método `assigns` hasta el momento, lo hemos usado porque es generado automáticamente por el comando scaffold. Este método nos da acceso a las variables de instancia que han sido (o pueden ser) asignadas por el controlador para ser usadas en las vistas.

```text
$ rake test test/controllers/line_items_controller_test.rb
```

Ahora hacemos que el carro muestre algo

>[rails40/depot_f/app/views/carts/show.html.erb]

```erb
<% if notice %>
<p id="notice"><%= notice %>
<% end %>

<h2>Your Pragmatic Cart</h2>
<ul>
  <% @cart.line_items.each do |item| %>
    <li><%= item.product.title %></li>
  <% end %>
</ul>
```
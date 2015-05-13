Necesitamos reconocer cuando los clientes agregan más de una unidad del mismo ítem al carro.

##10.1 Iteración E1: Creando un carro más inteligente

Creamos un contador en la tabla `line_items`:

```
$ rails generate migration add_quantity_to_line_items quantity:integer
```
Modificamos la migración asignándole un valor por defecto

>[rails40/depot_g/db/migrations/20121130000004_add_quantity_to_line_items.rb]

```ruby
class AddQuantityToLineItems < ActiveRecord::migration
  def change
    add_column :line_items, :quantity, :integer, default: 1
  end
end
```

```text
$ rake db:migrate
``` 

Ahora necesitamos un método `add_product()` más inteligente en su `Cart`.

>[rails40/depot_g/app/models/cart.rb]

```ruby
def add_product(product_id)
  current_item = line_items.find_by(product_id: product_id)
  if current_item
    current_item.quantity += 1
  else
    current_item = line_items.build(product_id: product_id)
  end
  current_item
end
```

El método `find_by` es una versión aerodinámica del método `where`.

Ahora modificamos el controlador de line items para usar este método.

>[rails40/depot_g/controllers/line_items_controller.rb]

```ruby
def create
  product = Product.find(params[:product_id])
  @line_item = Cart.add_product(product.id)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to @line_item.cart, notice: 'Line_item.cart, notice: 'Line item was succesfully created.' }
      format.json { render action: 'show', status: :created, location: @line_item }
    else
      format.html { render action: 'new' }
      format.json { render json: @line_item.errors, status: :unprocessable_entity }
    end
  end
end
```

Un último cambio para que la vista `show` muestre esta información

>[rails40/depot_g/app/views/show.html.erb]

```erb
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>

<h2>Your Pragmatic Cart</h2>
<ul>
  <% cart.line_items.each do |item| %>
    <li><%= item.quantity %> &times; <%= item.product.title %></li>
  <% end %>
</ul>
```

Hacemos una migración para hacer/deshacer este cambio de estructura

>[rails40/depot_g/db/migrate/20121130000005_combine_items_in_cart.rb]

```ruby
class CombineItemsInCart < ActiveRecord::migration
  def up
    # Replace multiple items for a single product in a cart with a single item
    Cart.all.each do |cart|
      # count the number of each product in the cart
      sums = cart.line_items.groups(:product_id).sum(:quantity)
      
      sums.each do |product_id, quantity|
        if quantity > 1
          # remove individuals items
          cart.line_items.where(product_id: product_id).delete_all

          # replace with a single item
          item = cart.line_items.build(product_id: product_id)
          item.quantity = quantity
          item.save!
        end
      end
    end
  end

  def down
    # split items with quantity > 1 into multiple items
    LineItem.where("quantity>1").each do |line_item|
      # add individual items
      line_item.quantity.times do
        LineItem.create cart_id: line_item.cart_id, product_id: line_item.product_id, quantity: 1
      end

      # remove original item
      line_item.destroy
    end
  end
end
``` 

```text
$ rake db:migrate
```

Se puede ver el estatus de las migraciones con 
```text
$ rake db:migrate:status
```

Si tipeamos directamente un carro que no existe en la URL, despliega un error.

##10.2 Iteración E2: Manejando errores

el error señala la línea donde ocurre el problema, y nos cuenta le excepción levantada.
```ruby
@cart = Cart.find(params[:id])
```

>[rails40/depot_h/app/controllers/cart_controller.rb]

```ruby
class CartController < ApplicationController
  before_action :set_cart, only: [:show, :edit, :update, :destroy]
  rescue_from ActiveRecord::RecordNotFound, with: :invalid_cart
  # GET /carts
  # ...
  private
  # ...
  def invalid_cart
    logger.error "Atempt to access invalid cart #{params[:id]}"
    redirect_to store_url, notice: 'Invalid cart'
  end
end
```

Ahora no se puede ingresar directamente una url para ver un carro que no existe

Como siempre su controlador es su primera línea de defensa. Continuemos y removamos `cart_id` de la lista de parámetros que es permitida.

>[rails40/depot_h/app/controllers/line_items_controller.rb]

```ruby
# Never trust parameters from the scary internet, only allow the white
# list through.
def line_item_params
  params.require(:line_item).permit(:product_id)
end
```

Si corremos el test del controlador veremos este cambio en acción, lo que se resuelve limpiando el caso de prueba.

>[rails40/depot_h/controllers/line_items_controller_test.rb]

```ruby
test "should update line item" do
  patch :update, id: @line_item, line_item: { product_id: @line_item.product_id }
  assert_redirected_to line_item_path(assigns(:line_item))
end
```

Luego limpiamos los log y volvemos a correr el test.

```text
rake log:clear LOGS=test
rake test:controllers
```

##10.3 Iteración E3: Terminando el carro

>[rails40/depot_h/app/views/carts/show.html.erb]

```erb
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>
<h2>Your Pragmatic Cart</h2>
<ul>
  <% @cart.line_items.each do |item| %>
    <li><%= item.quantity %> &times; <%= item.product.title %></li>
  <% end %>
</ul>
<%= button_to 'Empty cart', @cart, method: :delete, data: { confirm: 'Are you sure?' }
``` 

En el cntrolador modificamos el método `destroy`:

>[rails40/depot_h/app/controllers/carts_controller.rb]

```ruby
def destroy
  @cart.destroy if @cart.id == session[:cart_id]
  session[:cart_id] = nil
  respond_to do |format|
    format.html { redirect_to store_url, notice: 'Your cart is currently empty }
    format.json { head :no_content }
  end
end
``` 

y actualizamos el test correspondiente

>[rails40/depot_i/test/controllers/carts_controller_test.rb]

```ruby
test "should destroy cart" do
  assert_difference('Cart.count', -1) do
    session[:cart_id] = @cart.id
    delete :destroy, id: @cart
  end

  assert_redirected_to store_path
end
```

También podemos remover el mensaje flash que se genera automáticamente cuando un item es agregado

>[rails40/depot_i/app/controller/line_items_controller.rb]

```ruby
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product.id)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to @line_item.cart }
      format.json { render action: 'show', status: :created, location: @line_item }
    else
      format.html { render action; 'new' }
      format.json { render json: 'show', @line_item.errors, status: :unprocessable_entity }
    end
  end
end
``` 

Ademá cambiaremos el despligue del carro, desde usar una lista a usar una tabla

>[rails40/depot_i/app/views/carts/show.html.erb]

```erb
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>

<h2>Your Cart</h2>
<table>
  <% @cart.line_items.each do |item| %>
    <tr>
      <td><%= item.quantity %>&times;</td>
      <td><%= item.product.title %></td>
      <td class="item_price"><%= number_to_currency(item.total_price) %></td>
    </tr>
  <% end %>

  <tr class="total_line">
    <td colspan="2">Total</td>
    <td class="total_cell"><%= number_to_currency(@cart.total_price) %></td>
  </tr>
</table>

<%= button_to 'Empty cart', @cart, method: :delete, data: { confirm: 'Are you sere?' } %>
<%= button_to 'Empty cart', @cart, method: :delete, data: { confirm: 'Are you sure?' }
```

Para que esto funcione debemos agregar los métodos a los modelos `LineItem` y `Cart`

>[rails40/depot_i/app/models/line_item.rb]

```ruby
def total_price
  product.price * quantity
end
```

>[rails40/depot_i/app/models/cart.rb]

```ruby
def total_price
  line_items.to_a.sum { |item| item.total_price }
end
```

Y le agregamos un poco de estilo

>[rails40/depot_i/app/assets/stylesheets/carts.css.scss]
```scss
// Place all the styles related to the Carts controller here.
// They will automatically be included in application.css.
// You can use Sass (SCSS) here: http://sass-lang.com/
.carts {
  .item_price, .total_line {
    text-align: right;
  }
  .total_line .total_cell {
    font-weight: bold;
    border-top: 1px solid #595;
  }
}
```


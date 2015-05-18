##12.1 Iteración G1: Capturando una orden

Primero creamos el modelo order y actualizamos la table `line_items`.

```text
$ rails generate scaffold Order name address:text email pay_type
$ rails generate migration add_order_to_line_item order:references

$ rake db:migrate
```

El tipo de datos por defecto es `string`.

**Creando el formulario de captura de la orden**

Agregamos el botón `Checkout`

>[rails40/depot_o/app/views/carts/_cart.html.erb]

```erb
<h2>Your Cart</h2>
<table>
  <%= render(cart.line_items) %>

  <tr class="total_line">
    <td colspan="2">Total</td>
    <td class="total_cell"><%= number_to_currency(cart.total_price) %></td>
  </tr>
</table>

<%= button_to "Checkout", new_order_path, method: :get %>
<%= button_to 'Empty cart', cart, method: :delete, data: { confirm: 'Are you sure?' }
``` 

Lo primero que haremos es asegurarnos que haya algo en el carro. Esto requiere que tengamos acceso al carro. También necesitamos esto cuando creamos una orden.

>[rails40/depot_o/app/controllers/orders_controller.rb]

```ruby
class OrderController < ApplicationController
  inlcude CurrentCart
  before_action :set_cart, only: [:new, :create]
  before_action :set_order, only: [:show, :edit, :update, :destroy]

  # GET /orders
  #---
end
``` 

>[rails40/depot_o/app/controllers/orders_controller.rb]

```ruby
def new
  if @cart.line_items.empty?
    redirect_to store_url, notice: "Your cart is empty"
    return
  end

  @order = Order.new
end
```

Y agregamos un test

>[rails40/depot_o/test/controllers/orders_controller_test.rb]

```ruby
test "requires item in cart" do
  get :new
  assert_redirected_to store_path
  assert_equal flash[:notice], 'Your cart is empty'
end

test "should get new" do
  item = LineItem.new
  item.build_cart
  item.product = products(:ruby)
  item.save!
  session[:cart_id] = item.cart.id
  get :new
  assert_response :success
end
``` 


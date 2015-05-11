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


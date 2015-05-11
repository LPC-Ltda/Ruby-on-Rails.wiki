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


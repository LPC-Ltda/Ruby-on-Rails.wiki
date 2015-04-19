##6.1 Iteración A1: Creando una aplicación de mantenimiento de productos

**Creando una aplicación Rails**
```
$ rails new Depot
```

##6.2 Creando la base de datos

Si se usa SQLite3 no se necesita hacer nada.

**Generando el scaffold**

En Rails los modelos usan nombres en singular y las tablas en plural.

Para ingresar comando de varias líneas use un backslash al final de las líneas parciales (no en la última).
```text
$ rails generate scaffold Product \
    title:string description:text image_url:string price:decimal

  invoke  active_record
  create    bd/migrate/20121130000001_create_products.rb
  create    app/models/product.rb
  invoke    test_unit
  create      test/models/product_test.rb
  create      test/fixtures/products.yml
  invoke  resource_route
   route  resources :products
  invoke  jbuilder_scaffold_controller
  create    app/controller/products_controller.rb
  invoke    erb
  create      app/views/products
  create      app/views/products/index.html.erb
  create      app/views/products/edit.html.erb
  create      app/views/products/show.html.erb
  create      app/views/products/new.html.erb
  create      app/views/products/_form.html.erb
  invoke    test_unit
  create      test/controllers/products_controller_test.rb
  invoke    helper
  create      app/helpers/products_helper.rb
  invoke      test_unit
  create        test/helpers/products_helper_test.rb
  invoke    jbuilder
   exist      app/views/products
  create      app/views/products/index.json.jbuilder
  create      app/views/products/show.json.jbuilder
  invoke  assets
  invoke    coffee
  create      app/assets/javascripts/products.js.coffee
  invoke    scss
  create      app/assets/stylesheets/products.css.cscss
  invoke  scss
  create    app/assets/stylesheets/scaffolds.css.cscss
```

**Aplicando la migración**

Antes de aplicar la migración definimos que el campo _price_ tendra ocho dígitos significativos y dos después del punto decimal.

>[rails40/depot_a/db/migrate/20121130000001_create_products.rb]

```ruby
class CreateProducts < ActiveRecord::Migration
  def change
    create_table :products do |t|
      t.string :title
      t.text :description
      t.string :image_url
      t.decimal :price, precision: 8, scale: 2
    end
  end
end
```

```text
$ rake db:migrate

== CreateProducts: migrating ======================================================
-- create_table(:products)
  -> 0.0027s
== CreateProducts: migrated (0.0023s) =============================================
```

**Veamos la lista de productos**

```text
$ rails server
```
>[URL: localhost:3000/products]

Para agregar un nuevo producto modificaremos el formulario creado por el scaffold.

>[rails40/depot_a/app/views/products/_form.html.erb]

```
<%= form_for(@product) do |f| %>
  <%= if @product.errors.any? %>
    <div id="error_explanation">
      <h2><%= pluralize(@product.errors.count, "error") %>
      prohibited this product from being saved!:</h2>

      <ul>
      <% @product.errors.full_messages.each do |msg| %>
        <li><%= msg %></li>
      <% end %>
      </ul>
    </div>
  <% end %>

  <div class="field">
    <%= f.label :title %><br>
    <%= f.text_field :title %>
  </div>
  <div class="field">
    <%= f.label :description %><br>
    <%= f.text_area :description, rows: 6 %>
  </div>
  <div class="field">
    <%= f.label :image_url %><br>
    <%= f.text_field :image_url %>
  </div>
  <div class="field">
    <%= f.label :price %><br>
    <%= f.text_field :price %>
  </div>
  <div class="actions">
    <%= f.submit %>
  </div>
<% end %>
```
##8.1 Iteración C1: Crear el listado del catálogo

Creamos un nuevo controlador para interactuar con los clientes. Le llamamos `Store`.
```
$ rails generate controller Store index
  create  app/controllers/store_controller.rb
   route  get "store/index"
  invoke  erb
  create    app/views/store
  create    app/views/store/index.html.erb
  invoke  test_unit
  create    test/controllers/store_controller_test.rb
  invoke  helper
  create    app/helpers/store_helper.rb
  invoke    test_unit
  create      test/helpers/store_helper_test.rb
  invoke  assets
  invoke    coffee
  create      app/assets/javascripts/store.js.coffee
  invoke    scss
  create      app/assets/stylesheets/store.css.scss
```

Haremos que este index sea la ruta root del sitio:

>[rails40/depot_d/config/routes.rb]

```ruby
Depot::Application.routes.draw do
  get "store/index"
  resources :products

  # The priority is based upon order of creation:
  # first created -> highest priority.
  # see how all you routes lay out with "rake routes"

  # You can hav the root of your site routed with "root"
  root 'store#index', as: 'store'
  #...
end
```

>[rails40/depot_d/app/controllers/store_controller.rb]

```ruby
class StoreController < ApplicationController
  def index
    @products = Product.order(:title)
  end
end
```

>[rails40/depot_d/app/views/store/index.html.erb]

```erb
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>

<h1>Your Pragmatic Catalog</h1>

<% @products.each do |product| %>
  <div class="entry">
    <%= image_tag(product.image_url) %>
    <h3><%= product.title %></h3>
    <%= sanitize(product.description) %>
    <div class="price_line">
      <span class="price"><%= product.price %></span>
    </div>
  </div>
<% end %>
```

El uso del método `sanitize()` nos permite agregar en forma segura estilos HTML para realzar la descripción. Note que esta decisión abre un potencial agujero de seguridad (http://www.owasp.org/index.php/Cross-site_Scripting_%28XSS%29), pero como la descripción de productos es realizada por nuestro personal pensamos que el riesgo en mínimo.

Agreguemos una planilla de estilos:

>[rails40/depot_d/app/assets/stylesheets/store.css.scss]

```scss
// Place all the styles related to the Store controller here.
// They will automatically be included in application.css.
// You can use Sass (SCSS) here: http://sass-lang.com

.store {
  h1 {
    margin: 0;
    padding-bottom: 0.5em;
    font: 150% sans-serif;
    color: #226;
    border-bottom: 3px dotted #77d;
  }

  /* An entry in the store catalog */
  .entry {
    overflow: auto;
    margin-top: 1em;
    border-bottom: 1px dotted #77d;
    min-height: 100px;
  
    img {
      width: 80px;
      margin-right: 5px;
      margin-bottom: 5px;
      position: absolute;
    }

    h3 {
      font-size: 120%;
      font-family: sans-serif;
      margin-left: 100px;
      margin-top: 0;
      margin-bottom: 2px;
      color: #277;
    }

    p, div.price_line {
      margin-left: 100px;
      margin-top: 0.5em;
      margin-bottom: 0.8em;
    }

    .price {
      color: #44a;
      font-weight: bold;
      margin-right: 3em;
    }
  }
}
```

##8.2 Iteración C2: Agregando un layout de página

Modificaremos el layout de la aplicación para definir un banner y un sidebar

>[rails40/depot_e/app/views/layouts/application.html.erb]

```erb
<!DOCTYPE html>
<html>
<head>
  <title>Pragprog Books Online Store</title>
  <%= styelesheet_link_tag "application", media: "all", "data-turbolinks-track" => true %>
  <%= javascript_include_tag "application", "data-turbolinks-track" => true %>
  <%= csrf_meta_tags %>
</head>
<body class="<%= controller.controller_name %>">
  <div id="banner">
    <%= image_tag("logo.png") %>
    <%= @page_title || 'Pragmatic Bookshelf" %>
  </div>
  <div id="columns">
    <div id="side">
      <ul>
        <li><a href="http://www...">Home</a></li>
        <li><a href="http://www.../faq">Questions</a></li>
        <li><a href="http://www.../news">News</a></li>
        <li><a href="http://www.../contact">Contact</a></li>
      </ul>
    </div>
    <div id="main">
      <%= yield %>
    </div>
  </div>
</body>
</html>
```

Para hacer que esto funcione, primero renombre el archivo `application.css` a `application.css.scss`.

>[rails40/depot_e/app/assets/stylesheets/application.css.scss]

```
```
Recientemente, durante mi propio proyecto de ralis hubo un requisito para una función que convierte la página actual con todo el estilo existente a un formato pdf. Entonces, después de una investigación rápida, _wicked_pdf_ es el camino a seguir. Una lectura rápida de la página de github muestra que tiene una función muy extensa, pero desafortunadamente la guía de instalación y uso es muy breve y no puedo ejecutar la función de inmediato. Después de leer algunos artículos escritos y stackoveflow, así lo hago para que funcione correctamente.

Antes de eso abajo está la configuración de los rails
```ruby
ruby '2.4.1'
rails '5.1.1'
```

Los primeros pasos generalmente son seguir las instrucciones de la página de github.

## Paso 1: Instalar las gemas requeridas
```
gem 'wicked_pdf', '~> 1.1'
gem 'wkhtmltopdf-binary'
```

luego generar el inicializador
```
rails g wicked_pdf
```

## Paso 2 (opcional)

Necesitas registrar el tipo mime pdf. Esto se hace en el inicializador. Esto es necesario solo para versiones anteriores de rieles
```
#config/initializers/mime_types.rb
Mime::Type.register "application/pdf", :pdf
```

## Paso 3

Configure el controlador para representar el formato pdf. En esta configuración, tiene las opciones para configurar tantos elementos dependiendo de sus requisitos. Por el momento, solo unos pocos elementos deben configurarse para mí.
```ruby
#controllers/yours_controller.rb

def show
.
.
.
  respond_to do |format|
   format.html
   format.pdf do
     render pdf: "Your_filename",
     template: "yours_controller/show.html.erb"
     layout: 'pdf.html'

   end
  end
end
```

la configuración del template consiste en indicar a la aplicación qué plantilla se utilizará al renderizar el pdf, mientras que la configuración del layout es donde wicked_pdf utiliza el diseño principal de la aplicación que se va a representar. De hecho, no necesitará un nuevo archivo de diseño y, en su lugar, puede usar el archivo de diseño de la aplicación existente si desea que todo se reproduzca en el pdf.

## Paso 4

Crea y configura la parte de vista de la aplicación.

Primero, creamos el nuevo diseño del pdf para usarlo y usamos el asistente de wicked_pdf para hacer referencia a la hoja de estilos, la biblioteca de JavaScript o la imagen requerida. Para este ejemplo, solo usaré el ayudante de hojas de estilo.
```erb
#app/views/layouts/pdf.html.erb
<!DOCTYPE html>
<html>
<head>
<title>PDF</title>
  <%= wicked_pdf_stylesheet_link_tag "application" -%>
</head>
<body>

  <div class='container'>
    <%= yield %>
  </div>

</body>
</html>
```

En mi caso, el nombre del archivo css o scss es "aplication"

A continuación, podemos crear el link para generar el archivo pdf.
```erb
<%= link_to 'Create PDF document', youritem_path(@youritem, :format => :pdf) %>
```

## Paso 5

De acuerdo con el github oficial, este paso es esencial para que tu gema esté funcionando perfectamente en producción cuando lo despliegues en heroku u otros. Es necesario configurar para que todos los activos sean precompilados.
```ruby
#config/environments/prodcution.rb
config.assets.precompile += ['your-stylesheet.css.scss', 'your-javascript-library.js']
```

Debe incluir cada biblioteca de hojas de estilo y javascript que necesita para precompilar en la matriz.

Y eso es. A continuación, intentaré implementar esta función utilizando la forma TDD.


### Plantilla Principal - Layout

Las vistas heredan los métodos ayudantes del módulo ActionView. Los Helpers nos prestan ayuda. Se convierten en eqtiquetas html.

A la hora de generar un nuevo proyecto se genera automáticamente una plantilla básica que estará en:

views/layouts/application.html.erb

lo primero que hace es llamar a las hojas de estilo y javascript que se encuentran  en el directorio app/assets.
finalmente llama a la función csrf_meta_tag. La que ayuda a proteger nuestro sitio web contra ataques CSRF (Cross Site Request Fogery). requiriendo un authenticity_token al realizar una petición tipo post desde un formulario.

el método yield es sustituido por la vista.

TODO LO QUE INGRESAMOS EN LA PLANTILLA PRINCPAL SERÁ MOSTRADO EN TODAS LAS VISTAS. ESTA ES LA RAZÓN POR LA QUE SUELE UTILIZARSE PARA INTRODUCIR LAS PARTES FIJAS DE NUESTRA WEB, COMO UN MENÚ.

Podemos tener varias plantillas principales y en función del método a ejecutar, recurrir a la que estimemos más indicada.

### Crear Plantilla

Rails busca por el nombre del controlador una plantilla, si no la encuentra se dirige a la application para mostrarla. Vamos a situar la nueva plantilla dentro de views/layouts/ con su nueva estructura y por supuesto, no olvidemos incluir el método yield.

1.- Si la nueva plantilla en para el controlador home se llamará views/layouts/home.html.erb.
2.- Introducimos la nueva estructura que será exáctamente la de la plantilla principal pero con las etiquetas <h1>plantilla home</h1>


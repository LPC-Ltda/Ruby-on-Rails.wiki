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
2.- Introducimos la nueva estructura que será exáctamente la de la plantilla principal pero con las etiquetas (h1)plantilla home(/h1).
3.-Cuando advirtamos cualquier visdta de su método en el navegador vamos a visualizar la nueva plantilla.

Podemos especificar en el controlador que plantilla ocupar con el comando layout.

layout "application", :except => :contacto

### Enlaces

Rails tiene una serie de helpers que una vez ejecutados por nuestro servidor se convierten en etiquetas html, una de ellas es link_to. esta nos permite implementar enlaces (a) en nuestras vistas.

### Crear enlaces a secciones

Vamos a crear dos métodos de forma manual dentro de nuestro controlador: localización y servicios, con la variable de instancia @titulo que localizaremos en la etiqueta title de la planilla principal.

link_to "nombre", :controller => "", :action = ""

Se puede insertar en una lista html para hacer un menú. Se puede eliminar la etiqueta controller si estamos dentro de un mismo controlador.

### Parámetros

Los enlaces por defecto utilizan peticiones del tipo GET para obtener un recurso de nuestra aplicación, por ello si queremos enviar un parámetro debemos indicarlo después de la etiqueta :action (al final).

link_to "nombre", :controller =>"", :action =>"", :id=>""

### Más opciones

Más etiquetas para usar en los enlaces. Para utilizarlas debemos encerrar las principales en un hash para que no confunda las etiquetas adicionales con más parámetros enviados.

link_to "nombre", {:controller =>"", :action =>"", :id=>""}, ...

- :class : incluye las hojas de estilo
- :name : Comparte función con l etiqueta name de los enlaces, donde se utilizan de anclaje de la página.
- :title : indica el título del enlace.
- :method : 


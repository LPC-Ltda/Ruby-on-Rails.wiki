### Plantilla Principal - Layout

Las vistas heredan los métodos ayudantes del módulo _ActionView_. Los _Helpers _nos prestan ayuda. Se convierten en eqtiquetas _html_.

A la hora de generar un nuevo proyecto se genera automáticamente una plantilla básica que estará en:

`views/layouts/application.html.erb`

lo primero que hace es llamar a las hojas de estilo y javascript que se encuentran  en el directorio _app/assets_.
finalmente llama a la función `csrf_meta_tag`. La que ayuda a proteger nuestro sitio web contra ataques CSRF (_Cross Site Request Fogery_). requiriendo un _authenticity_token _al realizar una petición tipo post desde un formulario.

el método _yield_ es sustituido por la vista.

TODO LO QUE INGRESAMOS EN LA PLANTILLA PRINCPAL SERÁ MOSTRADO EN TODAS LAS VISTAS. ESTA ES LA RAZÓN POR LA QUE SUELE UTILIZARSE PARA INTRODUCIR LAS PARTES FIJAS DE NUESTRA WEB, COMO UN MENÚ.

Podemos tener varias plantillas principales y en función del método a ejecutar, recurrir a la que estimemos más indicada.

### Crear Plantilla

Rails busca por el nombre del controlador una plantilla, si no la encuentra se dirige a la application para mostrarla. Vamos a situar la nueva plantilla dentro de views/layouts/ con su nueva estructura y por supuesto, no olvidemos incluir el método yield.

1.- Si la nueva plantilla en para el controlador _home_ se llamará _views/layouts/home.html.erb._

2.- Introducimos la nueva estructura que será exáctamente la de la plantilla principal pero con las etiquetas  `<h1>plantilla home</h1>`.

3.-En todas las vista del controlador en el navegador vamos a visualizar la nueva plantilla.

Podemos especificar en el controlador que plantilla ocupar con el comando _layout_.
```
layout "application", :except => :contacto
```
### Enlaces

_Rails_ tiene una serie de _helpers_ que una vez ejecutados por nuestro servidor se convierten en etiquetas html, una de ellas es _link_to_. esta nos permite implementar enlaces (a) en nuestras vistas.

### Crear enlaces a secciones

Vamos a crear dos métodos de forma manual dentro de nuestro controlador: _localización_ y _servicios_, con la variable de instancia _@titulo_ que localizaremos en la etiqueta _title_ de la planilla principal.
```
link_to "nombre", :controller => "", :action = ""
```
Se puede insertar en una lista _html_ para hacer un menú. Se puede eliminar la etiqueta controller si estamos dentro de un mismo controlador.

### Parámetros

Los enlaces por defecto utilizan peticiones del tipo _GET_ para obtener un recurso de nuestra aplicación, por ello si queremos enviar un parámetro debemos indicarlo después de la etiqueta _:action_ (al final).
```
link_to "nombre", :controller =>"", :action =>"", :id=>""
```
### Más opciones

Más etiquetas para usar en los enlaces. Para utilizarlas debemos encerrar las principales en un hash para que no confunda las etiquetas adicionales con más parámetros enviados.
```
link_to "nombre", {:controller =>"", :action =>"", :id=>""}, ...
```
- **:class** - incluye las hojas de estilo
- **:name** - Comparte función con la etiqueta _name_ de los enlaces, donde se utilizan de anclaje de la página.
- **:title** - indica el título del enlace.
- **:method** - Esta etiqueta nos permite cambiar de request distinto de _GET_. En el caso de que indiquemos que sea una petición _POST_ o _DELETE_ automáticamente implementará la etiqueta `rel="nofollow"`, para procurar que los robots de los buscadores no sigan este enlace. Asociado al método borrar tenemos una nueva etiqueta **:confirm**, que utiliza una ventana emergente da javascript para mostrarnos el string introducido como valor y nos mostrará las opciones SÍ y NO.

enlace con solicitud de POST
```
link_to "nombre", {:controller => "", :action =>"", :id => ""}, :method post
```
enlace con solicitud de DELETE
```
link_to "Eliminar", comentario, :method :delete. :data {confirm: 'Estas seguro?'}
```
- **:remote** para realizar una solicitud tipo Ajax
```
link_to 'Mostrar', comentario, :remote => true
```
también podemos pasar como segundo argumento una página web externa:
```
<% link_to 'Contacto', http://www.sur.es, :title => "Diario", :class=>"enlace" %>
```
> Se usa una barra invertida `\` para avisar que el código de la línea continúa en la línea siguiente.

### Enlaces condicionales
```
link_to_if (condicion, "Nombre", {:controller => "", :action =>"", :id=>""}, ...)
```
el _link_ se realiza si se cumple la condición. Se le puede pasar un bloque, funciona como un _else_, si no se cumple la condición se ejecuta el bloque:
```
<%= link_to_if (true, "Inicie sesión", :action => "cantacto") do
 <%= link_to "Registro", :action => "registro" %>
end%>
```
También existe _link_to_unless_ que muestra cuando la condición es false

### Enlace para Menús

El siguiente _helpers_ genera una etiqueta de enlace, siempre y cuando no nos encontremos en la misma URL que el vínculo, ya que, de ser así se muestra como texto simple.
```
link_to_unless_current "Nombre", :action => "método"
```
### Correo Electrónico

Método para mostrar enlaces a los correos electrónicos
```
mail_to(correo@prueba.com, "nombre del enlace", opciones)
```
si omitimos el nombre del enlace muestra la dirección.

OPCIONES

- **:subject** - el asunto del correo
- **:cc** - Añadir destinatarios para recibir una copia del correo
- **:bcc** - añadir destinatarios para copia oculta
- **:body** - el cuerpo del correo electrónico
- **:replace_at** - reemplaza el signo @ por el valor introducido
- **:replace_dot** - idem con el punto
```
mail_to(correo@prueba.com, nil, :replace_at => "_arroba_", :replace_dot =>"_punto_")

correo_arroba_prueba_punto_com
```
### Botones

**Button_to** que, como es habitual se transforma en la etiqueta _input_ de _html_, pero con algunas garantías en temas de seguridad y facilidades de uso.
```
button_to("nombre", :controller =>"", :action=>"", opciones)
```
```
<%= button_to "Enviar", :controller => "home", :action => "servicios" %>
```
en _routes.rb_ se debe habilitar el método para requests _POST_

[routes.rb]
```
POST "home/servicios"
```
ahora tenemos un método que puede recibir request _GET_ y _POST_ podemos diferenciar el código:
```
def servicios
 if request.get?
  @titulo = "LPC - Servicios (GET)"
 else
  @titulo = "LPC - Servicios (POST)"
 end
end
```
### Parámetros

se pueden pasar parámetro en un botón
```
<% button_to "Enviar", :action=>"servicios", :id => "20" %>
```
en el controlador
```
def servicios
 if request.get?
  ...
 else
  @titulo = "LPC - POST - #{params[:id]}"
 end
end
```
### Estilos

Los botones se pueden personalizar con las hojas de estilo
```
<%= button_to "nombre", {:action=>"servicios", :id => "10"}, :class =>"" %>
```
### Multimedia

### Imagenes

todas las imágenes están en _app/assets/image_ Por defecto ya disponemos de _rails.png_
```
image_tag("rails.png")
```
OPCIONES

- **:alt** - etiqueta, si la obviamos usa el nombre de la imagen
- **:width** - ancho de la imagen
- **:heigth** - Altura de la imagen
- **:size** - Abrevia las dos etiquetas anteriores en el formato "{width}x{heigth}"
```
image_tag("rails.png", :size=>20x20)
```
- **:class** - clase dentro de una hoja de estilo a la cual pertenece la imagen
- **:mouseover**, **:onmouseover** y **:onmouseout** - Funciones en JavaScript destinadas a los eventos del mouse en relación con la imagen

### Vídeos

Se debe crear una carpeta dentro de _public_ denominada vídeo, a la que acudirá por defecto al llamar al método _helpers_ e indicar el nombre del _video_.
```
<%= video_tag("small.mp4", opciones)  %>
``` 
**OPCIONES**

- **:controls=true** - Muestra los controladores del reproductor de html5
- **:autobuffer=>true** - Empieza la carga del buffer cuando accedemos a la página web
- **:size** - Tamaño del video, formato "ancho x alto"

Así sólo se ve en Chrome, para otros navegadores tendremos que señalarlo entre corchetes señalando la ruta completa.
```
<%= video_tag(["videos/small.mp4","videos/small.ogv"], :controls=>true) %>
```
Si optamos por tener la carpeta _video_ dentro de _assets/video_ le tendremos que indicar la ruta _assets/small.mp4_

### Audio

Es lo mismo que los vídeos en cuanto a la ubicación de los archivos
```
<%= audio_tag("beep.mp3", opciones) %>
```
**OPCIONES**

- **:controls=>true**
- **:autoplay=>true**



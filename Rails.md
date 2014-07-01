### Verificando instalaciones

$ruby -vj
Retorna la versión de Ruby

$rails -v
Retorna la versión de Rails

Tenemos Sublime text 2

Supuestamente tenemos WEBrick como servidor local

### Comando Rails (Crear aplicaciones)

$rails new LPC
Creamos una nueva aplicación LPC

Al generar la aplicación muestra la creación de muchos directorios y archivos, al final corre el programa bundle, el que instala las gemas y sus dependencias.

En el directorio de la aplicación se ha creado el archivo Gemfile donde se custodia la versión de las gemas utilizadas. Para cualquier inserción o modificación tendremos que correr el programa Bundler.

$rails server
Pone en marcha el servidor WEBrick

El URL del servidor es localhost:3000

en el directorio public estan:

- los archivos que vamos a tener acceso desde cualquier parte de la aplicación y los compiladores por assets (una especie de memoria para no tener que realizar muchas peticiones al servidor).
- también guarda las páginas web estáticas y las que muestran las respuestas 404,422 y 500.

Realice prueba con archivo estatica.html desplegado en el servidor

## Directorios de una aplicación

### APP

Es el directorio más usado:

- Assets: imágenes, hojas de estilo y javascript
- Controllers: Es donde ubicamos nuestras clases contraladores. Por defecto ya existe un archivo llamado aplication_Controller. 

class ApplicationController < ActionController::Base
  # Prevent CSRF attacks by raising an exception.
  # For APIs, you may want to use :null_session instead.
  protect_from_forgery with: :exception
end

El comando protect_from_forgery es un tipo de seguridad contra el cross-site (hackeo suplantando sesiones de usuarios) Al introducirla aquí será efectiva en todos los controladores generados.

- Helpers: Contiene Modulos Ruby y su función es llevar la lógica compleja de nuestra aplicación. La idea es usar los módulos para simplificar la escritura del código.

- Mailers: Cuando nuestras aplicaciones manejen correo electrónico aquí estarán sus archivos.

- Models: Son clases Ruby que heredan de ActiveRecord. Intermediario con las bases de datos.

- Views: plantillas que serán mostradas con los resultados de la aplicación. Bajo la sub-carpeta Layouts tenemos la estructura principal HTML que armará todas las páginas. Esta se llama application.html.erb y por supuesto podemos modificarla según nuestras necesidades. Se pueden crear varias vistas, las que están relacionadas cada una con un método del controlador vinculado, con el que coincidirán en nombre.

### Config

Contiene los archivos relacionados con la configuración de nuestra aplicación. Los cambios realizados requieren reiniciar el servidor para cargar.

- Routers.rb: Es el medio se le indica a nuestra aplicación a que controlador y método en concreto debe acudir cuando tenga una petición. Es un archivo muy usado.

- config/environment/: contiene tres archivos y de acuerdo con el modo en que realizamos nuestra aplicación, test, desarrollo o producción, cargará las variables con sus respectivos valores. En el directorio /config/ disponemos del archivo application.rb, en el cual se pueden incluir variables del entorno que se cargaran independiente del mismo. En el caso que una variable este repetida prevalecerán las variables de entorno.

- Database.yml: archivo tipo YAML, contiene la configuración de la base de datos para cada entorno de ejecución existente, test, desarrollo y producción.

### DB

En este directorio se encuentra nuestra base de datos Sqlite3. Aquí es donde podemos llevar a cabo los procesos de migración que Rails utiliza como paso previo antes de hacer efectivas las tablas reales. Aquí controlamos las distintas versiones de la base de datos; como es normal en un proceso de creación vamos modificándola a medida que añadimos funcionalidades, por lo que podemos regresar o avanzar, hacer y deshacer cambios si lo estimamos necesario.

### PUBLIC

En ella tenemos las distintas plantillas HTML estáticas, las respuestas a los errores 404, 422 y 500.

### TEST

Contiene las pruebas unitarias heredadas del módulo TEST::Unit de Ruby. Contiene distintas carpetas correspondientes a las pruebas de los controladores, los modelos y la funcionalidades. Siendo estos últimos donde probamos el flujo de una acción concreta usando varios controladores y modelos.
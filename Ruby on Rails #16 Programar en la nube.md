# GIT + GitHub

## GIT

GIT es un sistema de control de versiones con funcionamiento distribuido, programado en C fue diseñado por Linus Torvald.

Se basa en que cada programador participante en un proyecto tenga un almacén o repositorio local, con la posibilidad de sincronizarlo con otro de forma remota y dotado de una estructura ordenada con los datos del proyecto desde su nacimiento hasta su publicación. Por ejemplo, tenemos a tres desarrolladores que estan cada uno encargados de realizar una parte determinada. Cada desarrollador tendrá acceso a la persona que realizó cada actualización, archivos modificados, descripción, etc.

Existen otras alternativas como VCSs, Subversion y Perforce, la gran ventja de GIT es que no necesitamos estar conectados a la red para realizar cualquier operación en el repositorio, ya que será almacenado en forma local y una vez tengamos acceso a internet se sincronizará con nuestro repositorio remoto.

Es el responsable de mantener todas las versiones y de hacer los cambios más relevantes de los archivos, permitiéndonos volver a cualquier punto anterior, lo que proporciona una gran seguridad en el caso de producirse algún incidente. Además, internamente consigue optimizar la subida de código no modificado gracias a punteros hacia los archivos originales de la última versión actualizada.

### Estado de Archivos

GIT etiqueta cada archivo con tres posibles estados, lo que permite saber que se realizará en la próxima sincronización.

- **Confirmado** (commited) - Significa que los datos están almacenados de forma segura
- **Modificado **(modified) - Hemos modificado el archivo pero aún no hemos confirmado (commit) el cambio en nuestra base de datos.
- **Preparado **(staged) - El archivo modificado ha sido preparado para que sea incluido en la próxima sincronización.

Podemos dividir la estructura interna de GIT en tres secciones principales:

- **Directorio de trabajo** (Working directory) - Es una copia de nuestro directorio GIT donde el usuario modifica los archivos.
- **Área de preparación** (Stanging área) - Archivo con información de los archivos y sus etiquetas. Es el que contiene los archivos a subir porque han sido modificados y los que tienen que incluir un puntero.
- **Directorio GIT** (git directory) - Es donde se almacena la base de datos con información sobre nuestro proyecto.

### Proceso

1.- Modificación de archivos (local)
2.- Preparación de archivos
3.- Confirmación. Envía nuestros archivos a un repositorio público (GitHub)

### Subir Nuestro Proyecto

**¿Qué necesitamos?**

GIT

Instalado junto a Ruby, para verificar su instalación podemos usar los siguientes comandos

[Terminal o Consola]
<pre>
git config user.name

git config user.email
</pre>

Con <code>git config</code> podemos acceder a los parámetros de configuración. Si los deseamos cambiar debemos usar:

<pre>
git config --global user.name "usuario"

git config --global user.email "email"
</pre>

para ver las distintas opciones de <code>git config</code>

<pre>
git config -help

git help config
</pre>

Documentación oficial en http://gitscm.com/.

### GitHub

Necesitamos saber la dirección del repositorio GitHub

[Sintaxis dirección repositorio GitHub]
<pre>
git@github.com:usuario/curso_ror.git
</pre>

Ahora sólo nos falta vincular GIT con GitHub. Lo primero es generar una contraseña para que la subida sea segura. Para ello usamos el comando:

<pre>
ssh-keygen -t rsa -C "su_correo@ejemplo.com"
</pre>

En el terminal se mostrará en que archivo ha sido grabada la clave, luego hay que copiar la clave completa el el protapapeles.

En GitHub hay que seleccionar las siguientes opciones de menú: "Account Settings" -> "SSH Keys" -> "Add SSH Key" e introducir la clave (paste)

para comprobar que todo se ha realizado correctamente usar el siguiente comando:

<pre>
ssh -T git@github.com
</pre>

Si nos saluda con el nombre del usuario configurado la sincronización de las cuentas está lista.

Documentación oficial de la generación de claves en hhtp://help.github.com/articles/generating-ssh-keys.html

### gitIgnore

Dentro de nuestros proyectos hay archivos que no deseamos compartir, por ejemplo archivos que contienen contraseñas, archivos temporales, configuraciones, etc. Existe un archivo llamado gitignore donde podemos indicar los archivos que no queremos compartir.

### Subir la aplicación a la nube

Para crear un nuevo repositorio o reiniciar uno existente usamos

<pre>
git init
</pre>

Pasos necesarios para enviar nuestros cambios al servidor:

<pre>
# Añade todos los archivos actualizados (los envía al área de preparación) (ojo con el punto)
git add .
</pre>

<pre>
# Confirmación de los cambios
git commit -m "Proyecto web"
</pre>

El último campo es una descripción de la acción. Cada vez que realizamos esta operación se registra el usuario y su correo para manejar la autoría de los cambios.

Ahora enviaremos los archivos a GitHub

<pre>
#Repositorio remoto
git remote add origin git@github.com:usuario/Curso-Rails.git

#Empujar nuestro proyecto
git push -u origin master
</pre

El primer comando indica el repositorio de destino y el segundo sube los archivos

En la siguiente versión de nuestra aplicación no tenemos que volver a hacer todo, solo ejecutamos los siguientes comandos:

<pre>
#Añade todos los archivos
git add .
git commit -m "Mensaje Descripción"
git push
</pre>

## Comandos más utilizados

### Clone

Con `git clone` clonaremos un repositorio dentro del directorio de forma local. Recurrimos a él cuando queremos colaborar con alguien en un proyecto o deseamos obtener una copia del proyecto.

### Status

Con la instrucción `git status` realizaremos una comparación entre nuestro directorio de trabajo y el repositorio que nos informa las diferencias. Si agregamos la opción -s, lo realiza en forma resumida.

### Documetación oficial

* GitHub http://github.com/
* Git http://git-scm.com/

# Heroku

Servicio de hosting en la nube para aplicaciones Ruby on Rails

## Instalación

Heroku es una gema, por lo que debemos instalarla como tal en el directorio de trabajo:
```
gem install heroku
```

También se puede agregar la línea `gem heroku` en nustro archivo Gemfile y luego ejecutar `bundle install`

## Configuración

Heroku trabaja con Postgres, el archivo Gemfile debe tener el siguiente código

[Gemfile]
```
group :development, :test do
  gem 'sqlite3'
end

group :production do
  gem 'pg'
end
```

A partir de este momento cuando se agregue una gema se debe correr el bundle de la siguiente forma:
```
bundle install --without production
```

Rails tiene na nueva caracteristica llamada _assets pipeline_, que mejora la performace al precompilar los archivos del directorio _assets_.

Más información en http://guides.rubyonrails.org/asset_pipeline.html

Para habilitar esta característica debemos contar con el siguiente código:
[config/application.rb]
```
# Enable the asste pipeline
config.assets.enabled = true
```

y para realizar el precompilado:
```
rake assets:precompile
```

>Si antes de precompilar probamos ejecutar nuestra aplicació en un entorno de producción en modo local, no funcionará.

```
rails s -e production
```

## Vincular aplicación + Heroku

Lo primero es generar una clave _ssh_.
```
ssh-keygen -t rsa
```

Para agregar la clave usaremos el siguiente comando:
```
heroku keys:add
```

Entonces _Heroku login_ solicitará los datos de nuestra cuenta, _email_ y _password_ para validarnos.

Documentación oficial http://devcenter.heroku.com/articles/keys.

## Subir la aplicación

Lo primero es tener nuestra aplicación en un repositorio Git:
```
git init
git add .
git commit -m "Aplicacion Heroku"
```

Iniciamos una sesión Heroku
```
heroku login
```

Luego creamos una _url_ para acceder a nuestra aplicación y un repositorio donde "empujar" nuestros archivos:
```
heroku create
``` 

Luego subimos los archivos
```
git push heroku master
```

Ahora migramos la base de datos en el servidor
```
heroku run rake db:migrate
```

Finalmente abrimos nuestro sitio en Heroku
```
heroku open
```
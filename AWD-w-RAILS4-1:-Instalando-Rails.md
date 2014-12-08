Para dejar corriendo Rails en su sistema usted necesita lo siguiente:

* Un interprete Ruby, Rails está escrito en Ruby, y usted escribirá su aplicación en Ruby también. Rails 4.0 Recomienda Ruby versión 2.0.0 pero corre sobre 1.9.3, y no corre sobre versiones 1.8.7 o Ruby versión 1.9.2.

* Ruby on Rails. Este libro fue escrito usando Rails versión 4.0.0.

* Un intérprete JavaScript. Tanto Mocrosoft Windows como Mac OS tienen intérpretes JavaScript empaquetados, y Rails usará la versión ya instalada en su sistema. Sobre otros sistema usted necesitará instalar un intérprete JavaScript separadamente.

* Algunas librerías, dependiendo del sistema operativo.

* Una base de datos. En este libro usamos SQlite 3 y MySQL 5.5.

Para una máquina de desarrollador usted necesitará además un editor.

Si usted ve a desplegar su aplicación, usted también necesitará instalar un servidor web de producción (como mínimo) junto con algo de código de soporte para hacer que Rails corra eficientemente.

## 1.1 Instalando sobre Windows

La forma más fácil de instalar Rails en Windows es usando el paaquete RailsInstaller (http://railsinstaller.org/). En el momento en que esto se escribe, la última versión de RailsInstaller es la 2.2.1, la cual incluye Ruby 1.9.3 y Rails 3.2.

La instalación base es un chasquido. Después de descargar, click Run y luego click Next. Seleccione "I accept all of the Licenses" y luego click Next. Install y Finish.

Esto abre una ventana que le pedirá su nombre y email. Esto es para setear el sistema de control de versiones _git_. Para el propósito de este libro, usted no necesita preocuparse de la clave _ssh_ generada.

Cierre esta ventana y abra un nuevo command prompt. En Windows 8, tipee _cmd_ sobre la pantalla menu Start y presione Enter. Sobre otras versiones de Window anteriores a 8, selecciones Windows Start, seleccione Run ..., ingrese _cmd_, y clickee OK.

Los usuarios de Window 8 necesitan realizar un paso adicional: instalar _node.js_. (http://nodejs.org/download/) Una vez esto esté completo, cierre la ventana de comandos y abra una nueva para que los cambios a %PATH% surtan efecto. Verifique que la instalación es correcta ingresando el comando `node -v`.

SI usted tiene problemas, trate mirando las sugerencias en la página de solución de problemas en al sitio RubyInstaller (http://github.com/oneclick/rubyinstaller/wiki/Troubleshooting).

Si la versión que usted instaló de RubyInstaller usa una versión de Ruby 1.9.3 o superior, no es necesario hacer upgrade a otra versión superior. 

## 1.2 Instalando en Mac OS X

...

## 1.3 Instalando en Linux

Comience con el sistema administrador de paquetes nativo de su plataforma, puede ser _apt-get_, _dpkg_, _portage_, _rpm_, _rug_, _synaptic_, _up2date_, o _yum_.

El primer paso es instalar las dependencias necesarias. Las siguientes instrucciones son para Ubuntu 13.04 (Raring Ringtail): si usted tiene un sistema operativo diferente, puede necesitar ajustar los comados y los nombres de los paquetes.
```
$ sudo apt-get install apache2 curl git libmysqlclient-dev mysql-server nodejs
```

Se le solicitará su password root para su mysql server. Si la deja en blanco se insitirá muchas veces. Si usted especifica una password, la necesitará para cuando cree una base de datos en la iteración K1.

Mientras el equipo de Rails recomienda Ruby 2.0 para usar con Rails 4.0, si usted desea usar una versión de Ruby instalada por el sistema, usted puede usar Ruby 1.9.3. Esta se instalará y correrá rápidamente.

Al comenzar con Ubuntu 12.04, usted puede instalar Ruby 1.9.3 y Rails 4.0 con los siguientes comandos:
```
$ sudo apt-get install ruby1.9.3
$ sudo gem install rails --version 4.0.0 --no-ri --no-rdoc
```

Si esto funciona para usted, está listo con los pasos de instalación necesarios y puede proceder con la sección 1.4 _Eligiendo una versión de Rails_.

Muchas personas prefieren en cambio hacer una instalación de Ruby separada sobre su máquina dedicada a soportar su aplicación, y entonces ellos eligen bajar y construir Ruby. La forma más simple de hacer esto es usando RVM. La instalación de RVM es descrita en su sitio (http://rvm.io/rvm/install). Un resumen de los pasos es incluido aquí.

Primero instale RVM.
```
$ curl -L https://get.rvm.io | bash -s stable
```

A continuación, seleccionamos el checkbox "Run command as login shell" en las preferencias del perfil del Terminal Gnome. Refiérase a la página Integrando RVM con el teminal gnome para más instrucciones (https://rvm.io/integration/gnome-terminal/).

Salga de su ventana de comandos o aplicación Terminal y abra una nueva. Esto causa que su _.bash_login_ sea recargado.

Ejecute el siguiente comando, el cuál instala los pre-requisitos necesarios para su sistema operativo específico:
```
$ rvm requirements --autolibs=enable
```

Una vez esté completo, usted puede proceder a instalar el intérprete Ruby.
```
$ rvm install 2.0.0
```

Este paso puede tomar un rato para descargar, configurar y compilar los ejecutables necesarios. Una vez esté completo, use este ambiente e instale Rails.
```
$ rvm use 2.0.0
$ gem install rails --version 4.0.0 --no-ri --no-rdoc
```

Con excepción de la instrucción `rvm use`, cada una de las instrucciones previas necesita ser ejecutada sólo una vez. La instrucción `rvm use` necesita ser repetida cada vez que usted abra una ventana shell. La palabra clave `use` es opcional, así usted puede abreviarlo a `rvm 2.0.0`. Usted puede también elegir hacerlo el interprete de Ruby por defecto usando el siguiente comando:
```
$ rvm --dafault 2.0.0
```

Usted puede verificar la instalación exitosa usando el siguiente comando:
```
$ rails -v
```

Si usted tiene problemas, mire las sugerencias listadas en "Troubleshooting Your Install" en el sitio de RVM (https://rvm.io/rvm/install).
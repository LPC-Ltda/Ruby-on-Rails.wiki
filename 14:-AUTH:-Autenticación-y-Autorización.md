>Gracias a Dios [sic], sólo hay alrededor de mil millones de estos porque DHH no piensa aut / aut pertenece al núcleo -George Hotelling

Si usted está construyendo una aplicación web, frecuentemente usted necesitará alguna forma de seguridad de usuario. La seguridad de usuario puede ser rota en en dos categorías: autenticación, la cual verifica la identidad del usuario y autorización, la cual verifica lo que ellos pueden hacer.

En la versión 3.1 Rails introduce `has_secure_password`, lo que agrega métodos para setear y autenticar contra una password BCrypt. Aunque esta funcionalidad ahora existe en el framework, es sólo una pequeña parte de una solución de autenticación robusta. Aun nececitamos escribir nuestro propio código de autenticación o mirar fuera del núcleo de Rails por una solución elegante.

En este capítulo, cubriremos la librería de autenticación Devise, escribiendo su propio código de autenticación con `has_secure_password` y la librería de autorización experta.

##14.1 Devise


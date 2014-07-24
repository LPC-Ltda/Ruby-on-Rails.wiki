## Resumen

Este documento cubre lo básico para correr Solr usando un schema ejemplo, y algunos datos de ejemplo.

## Requerimientos

Para seguir este tutorial, usted necesita...

1.- Java 1.7 o una vesión mayor. Algunos lugares donde lo puede encontrar son: Oracle, Open JDK, o IBM.

*  corra <code>java -version</code> en la línea de comando y le indicará el número de la versión.

*  GCJ de Gnu no es soportado y no trabaja con Solr.

2.- Una versión de Solr.

## Comenzando

**Por favor, ejecute el navegador que muestra este tutorial y el servidor Solr en la misma máquina de manera que los enlaces del tutorial apunten correctamente a su servidor Solr.**

Comience por extraer del zip la versión de Solr y cambiando su directorio de trabajo al directorio "example". (Note que el nombre del directorio base puede variar con la versión de Solr que se ha bajado). Por ejemplo, con un shell en UNIX, Cygwin o MacOS:

```
user:~solr$ ls
solr-nightly.zip
user:~solr$ unzip -q solr-nightly.zip
user:~solr$ cd solr-nightly/example/
```

Solr puede correr en cualquier Java Servlet Container que usted elija, pero para simplificar este tutorial, el indice ejemplo incluye una pequeña instalación de Jetty.

Para iniciar Jetty con el WAR Solr, y las configuraciones de ejemplo, basta con ejecutar el start.jar...

<pre>
user:~/solr/example$ java -jar start.jar
2012-06-06 15:25:59.815:INFO:oejs.Server:jetty-8.1.2.v20120308
2012-06-06 15:25:59.834:INFO:oejdp.ScanningAppProvider:Deployment monitor .../solr/example/webapps at interval 0
2012-06-06 15:25:59.839:INFO:oejd.DeploymentManager:Deployable added: .../solr/example/webapps/solr.war
...
Jun 6, 2012 3:26:03 PM org.apache.solr.core.SolrCore registerSearcher
INFO: [collection1] Registered new searcher Searcher@7527e2ee main{StandardDirectoryReader(segments_1:1)}
</pre>

Esto iniciará la aplicación servidor Jetty en la puerta 8983, y usa su terminal para desplegar la información de logeo desde Solr.

Usted puede ver que Solr esta corriendo al cargar [ http://localhost:8983/solr/]( http://localhost:8983/solr/) en su browser. Este es el punto de partida principal para la administración de Solr.

## Indexando datos

Su servidor Solr está arriba y corriendo, pero no contiene ningún dato. Usted puede un índice Solr enviando el comando POSTing a SOlr para agregar (add) (o actualizar) documentos, borrar (delete) documentos, y ejecutar (commit) add y deletes pendientes. Estos comandos pueden tener una variedad de formatos.

El directorio exampledocs contiene archivos de ejemplos mostrando los tipos de comando que Solr acepta, así como un utilitario de java para postearlos desde la línea de comandos (un shell post.sh está también disponible, pero para este ejemplo usaremos la cross-plataform Java client. Corra java post.jar -h para ver sus diferentes opciones)

Para probar esto, abra una nuevo ventana terminal, vaya al directorio exampledocs, y ejecute "java -jar post.jar" sobre alguno de los arcivos xml del directorio.

<pre>
user:~/solr/example/exampledocs$ java -jar post.jar solr.xml monitor.xml
SimplePostTool: version 1.4
SimplePostTool: POSTing files to http://localhost:8983/solr/update..
SimplePostTool: POSTing file solr.xml
SimplePostTool: POSTing file monitor.xml
SimplePostTool: COMMITting Solr index changes..
</pre>

Ahora usted ha indexado dos documentos en Solr, y ejecutado (commit) esos cambios. Usted puede ahora buscar por "solr" cargando el tab "[Query](http://localhost:8983/solr/#/collection1/query)" en la interface Admin, e ingresando "solr" en la caja de texto "q". Clickeando el botón "Execute Query" se desplegará el siguiente URL conteniendo un resultado...

[http://localhost:8983/solr/collection1/select?q=solr&wt=xml](http://localhost:8983/solr/collection1/select?q=solr&wt=xml)

Usted puede indexar todos los datos de ejemplo, usando el siguiente comando (asumimos que su línea de comando soporta la notación *.xml)

<pre>
user:~/solr/example/exampledocs$ java -jar post.jar *.xml
SimplePostTool: version 1.4
SimplePostTool: POSTing files to http://localhost:8983/solr/update..
SimplePostTool: POSTing file gb18030-example.xml
SimplePostTool: POSTing file hd.xml
SimplePostTool: POSTing file ipod_other.xml
SimplePostTool: POSTing file ipod_video.xml
...
SimplePostTool: POSTing file solr.xml
SimplePostTool: POSTing file utf8-example.xml
SimplePostTool: POSTing file vidcard.xml
SimplePostTool: COMMITting Solr index changes..
</pre>

...y ahora usted puede buscar para todos los tipos de cosas usando la [Solr Query Syntax](http://wiki.apache.org/solr/SolrQuerySyntax) por defecto. (una ampliación de la sintaxis de consulta Lucene)...

* [video](http://localhost:8983/solr/#/collection1/query?q=video)
* [name:video](http://localhost:8983/solr/#/collection1/query?q=name:video)
* [+video +price:[*TO 400]](http://localhost:8983/solr/#/collection1/query?q=%2Bvideo%20%2Bprice%3A[*%20TO%20400])

Hay muchas otras foras diferentes formas de importar su data a solr... uno puede

* Importar registros desde una base de datos usando el [Data Import Handler (DIH)](http://wiki.apache.org/solr/DataImportHandler).
* [Cargar un archivo CSV](http://wiki.apache.org/solr/UpdateCSV) (valores separados por coma), incluyendo aquellos exportados por Excel o MySQL. 
* [POST documentos JSON](http://wiki.apache.org/solr/UpdateJSON)
* Indexar documentos binarios tales como Word y PDF con [Solr Cell](http://wiki.apache.org/solr/ExtractingRequestHandler) (ExtractingRequestHandler).
* Use [SolrJ](http://wiki.apache.org/solr/Solrj) para Java o otros clientes Solr para programadamente crear documentos para enviar a Solr.

## Actualizando Datos

Usted puede haber notado que aunque el archivo solr.xml ha sido POSTeado al servidor dos veces, usted aun obtiene 1 resultado cuando busca "solr". Esto es porque el ejemplo schema.xml especifica un campo "uniqueKey" llamado "id". Cuando su comando POST a solr agrega un documento con el mismo valor para un campo "uniqueKey" como un documento existente, éste automáticamente lo reemplaza por usted. Usted puede ver que esto ha pasado mirando los valores de numDocs y maxDoc en la sección  "CORE"/searcher de la página de estadísticas...

[http://localhost:8983/solr/#/collection1/plugins/core?entry=searcher](http://localhost:8983/solr/#/collection1/plugins/core?entry=searcher)

numDocs representa el número de documentos buscables en el índice (y puede ser tan largo como el número de archivos XML ya que algunos archivos pueden contener más de un &lt;doc&gt;). maxDoc puede ser más grande que el contador maxDoc que pues incluye los documentos borrados lógicamente que aún no han sido removidos del índice. Usted puede re-postear los archivos de ejemplo XML una y otra vez tanto como desee y los numDocs nuca se incrementarán, porque los nuevos documentos estarán continuamente reemplazando a los antiguos.

Adelante, edite los archivos XML existentes para cambiar algún dato, y vuelva a correr el cmando <code> java -jar post.jar</code>, usted verá sus cambios reflejados en las búsquedas siguientes.

## Borrando Datos

Usted puede borrar data POSTeando un comando delete a la URL de actualización especificándo el valor de la clave única del documento, o una consulta(query) que coincida con múltiples documentos (sea cuidadoso con esta!). Ya que estos comandos son pequeños, los especificamos directamente en la línea de comandos más que referenciar un archivo XML.

Ejecute el siguiente comando para borrar un documento específico.

<pre>
java -Ddata=args -Dcommit=false -jar post.jar "<delete><id>SP2514N</id></delete>"
</pre>

Ya que especificamos "commit=false", en una búsqueda para [id:SP2514N](http://localhost:8983/solr/#/collection1/query?q=id:SP2514N) encontraremos todavía el documento que hemos borrado. Ya que la configuración de los ejemplos usa la característica de Solr "autoCommit" Solr persistirá este cambio automáticamente en el índice, pero esto no afectará los resultados de las búsqueda hasta que un commit "openSearcher" sea ejecutado explícitamente.

Usando la [página estadística](http://localhost:8983/solr/#/collection1/plugins/updatehandler?entry=updateHandler) para el updateHandler usted puede observar este borrado propagado al disco al mirar que el valor deletesById cayó a cero así como los valores cumulative_deletesById y autocommit crecen.

Aquí hay un ejemplo del uso del delete-by-query para borrar cualquier cosa con [DDR](http://localhost:8983/solr/collection1/select?q=name:DDR&fl=name) en el nombre:

<pre>
java -Dcommit=false -Ddata=args -jar post.jar "<delete><query>name:DDR</query></delete>"
</pre>

Usted puede forzar que una nueva búsqueda sea abierta para reflejar estos cambios mediante el envío explícito de un comando commit a solr.

<pre>
java -jar post.jar -
</pre>

Ahora volvamos a ejecutar la búsqueda previa y verifique que no se encuentran documentos que coincidan. Usted puede también volver a visitar la página estadística y observar los cambios en el número de commits en el [updateHandler](http://localhost:8983/solr/#/collection1/plugins/updatehandler?entry=updateHandler) y el numDocs en el [searcher](http://localhost:8983/solr/#/collection1/plugins/core?entry=searcher).

Los commits que abrean un nuevo buscador pueden ser operaciones costosas, por ello es mejor hacer muchos cambios a un índice en un batch y luego enviar el comando commit al final. También hay un comando optimizado que hace lo mismo que un commit, pero además fuerza que todos los segmentos de índices sean mezclados en un único segmento.--esto puede muy intenso a nivel de recursos, pero puede valer la pena para mejorar la velocidad de búsqueda si sus cambios de índice son muy infrecuentes.

Todos los comandos de actualización pueden ser especificados usando [XML](http://wiki.apache.org/solr/UpdateXmlMessages) o JSON.

COntinuando con el tutorial, volvemos a agregar algunos documentos que usted pueda haber borrado al ir al directorio exampledocs y ejecutando

<pre>
java -jar post.jar *.xml
</pre>

## Consultando Datos




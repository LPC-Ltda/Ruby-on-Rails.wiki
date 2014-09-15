Los componentes discutidos en los capítulos previos bajo <strong>Layout Components</strong> son sólo el comienzo. Bootstrap viene con 12 plugins jQuery que extienden las características y pueden agregar más interacción a su sitio. Para comenzar con los plugins JavaScript de Bootstrap, usted no necesita ser un desarrollador avanzado de JavaScript. Por la utilización del API de DATA de Bootstrap. muchos de los plugins pueden ser gatillados sin escribir una sóla línea de código.

Los plugins de Bootstrap pueden ser incluidos en su sitio en dos formas:

* **Individualmente**: Usando los archivos *.js individuales de Bootstrap. Algunos plugins y componentes CSS dependen de otros plugins. SI usted incluye plugins individualmente, asegurese de checar estas dependencias en los documentos.

* **Compilados(todos de una vez)**: Usando bootstarp.js o el minimizado bootstrap.min.js. No intente incluir ambos, ya que ambos contienen todos los plugins en un sólo archivo.

**Todos los plugins dependen de jQuery, Así que debe ser incluido antes que los archivos plugins.

## Atributos de datos

* Todos los plugins de Bootstrap son accesibles usando el API Data incluido. por lo tanto, usted no necesita incluir ni una línea de Javascript para invocar algunas característica plugins.
* En algunas situaciones puede ser deseable apagar el API Data. Si desea apagarlo debe agregar la siguiente línea de Javascript:
```
$(document).off('.data-api')
```

* Para apagar un plugins único o específico, sólo incluya el nombre del plugins como sigue:
```
$(document).off('.alert.data-api')
```

## API programatica

Los desarrolladores de Bootstrap creen que usted debe estar habilitado para usar los plugins puros a través del API de JavaScript. Todas las APIs públicas son métodos únicos encadenables, y retornan la colección corrspondiente:
```
$(".btn.danger").button("toggle").addClass("fat")
```

Todos los métodos aceptan una opción del objeto opcional, una string que apunta a un método particular, o nada (lo cual inicia un plugin con comportamiento por defecto).
```
// initialized with defaults
$("#myModal").modal()
// initialized with no keyboard
$("myModal").modal({keyboard: false})
// initialized and invokes show inmediately
$("myModal").modal('show')
```

Cada plugins también expone su contructor crudo en una propiedad **Constructor**: $.fn.popover-Constructor. Si usted quiere obtener una instancia de plugins particular, recupérelo directamente desde un elemento.
```
$('[rel=popover]').data('popover')
```

## Sin conflicto

Los plugins de Bootstrap pueden ser usados algunas veces con otros frameworks UI. En estas circunstancias, la colisión de nombres pueden ocurrir ocasionalmente. Para sobrellevar esto llame a .noConflict en el plugins del cual quiere revertir el valor.
```
// return $.fn.button to previously assigned value
var bootstrapButton = $.fn.button.noConflict()
// given $().bootstrapBtn the Bootstrap functionality
$.fn.bootstrapBtn = bootstrapButton
```

## Eventos

Bootstrap provee eventos optimizados para la mayoría de las acciones únicas de los plugins. Generalmente, estos eventos vienen en dos formas:

* **Forma Infinitivo**: Esta es gatillada al comienzo de un evento. por ejemplo shown. Los eventos infinitivos proveen funcionalidad preventDefault. Esto provee la habilidad de detener la ejecución de una acción antes de que comience.
```
$('#myModal').on('show.bs.modal', function (e) {
// stop modal from being shown
  if (!data) return e.preventDefault()
})
```

* **Forma Past participle**: Es gatillada una vez se ha completado una acción, por jemplo: shown.
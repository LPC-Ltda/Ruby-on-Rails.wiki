## Modelos vistas y controladores

Hacia 1979, Trygve Reenskaug llega con una nueva arquitectura para el desarrollo de aplicaciones interactivas. En su diseño, las aplicaciones se rompen en tres tipos de componentes: modelos, vistas y controladores.

El modelo es el responsable de mantener el estado de la aplicación. Algunas veces este estado es transiente, durando sólo un par de interacciones con el usuario. Algunas veces el estado es permanente y será almacenado fuera de la aplicación, frecuentemente en una base de datos.

Un _modelo_ es más que sólo data; este aplica todas las reglas de negocios que aplican a la data. Por ejemplo, si un descuento no puede ser aplicado a ordenes de menos de $20, el modelo debe garantizar esta restricción. Esto hace sentido; poniendo la implementación de estas reglas de negocios en el modelo, nos aseguramos que nada más en la aplicación puede hacer que nuestra data sea no-valida. El modelo actúa tanto como cuidador de acceso como de almacén de datos.

La _vista_ es responsable de generar la interface de usuario, normalmente basado en la data del modelo.

Los _controladores_ orquestan la aplicación. Reciben eventos desde el mundo exterior (normalmente el input del usaurio). Interactúan con el modelo, y despliegan una vista apropiada para el usuario.

>Figura 5 La arquitectura Modelo-Vista-Controlador
##12.1 Iteración G1: Capturando una orden

Primero creamos el modelo order y actualizamos la table `line_items`.

```text
$ rails generate scaffold Order name address:text email pay_type
$ rails generate migration add_order_to_line_item order:references

$ rake db:migrate
```

El tipo de datos por defecto es `string`.

**Creando el formulario de captura de la orden**


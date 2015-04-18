
Libro recomendado para profundizar Ruby: _Programming Ruby [TFH13]_

##4.1 Ruby es un lenguaje orientado al objeto

Todo lo que usted manipula en Ruby es un objeto, y el resultado de esas manipulaciones es también un objeto.

Los objetos son creados al llamar a un _constructor_, un método especial asociado con una clase. El constructor estándar es llamado `new()`. Dada una clase llamada `LineItem`, usted puede crear objetos _line item_ como sigue:
```
line_item_one = LineItem.new
line_item_one.quantity = 1
line_item_one.sku = "AUTO_B00"
```

Los métodos son invocados enviando un mensaje al objeto. El mensaje contiene el nombre del método, junto con cualquier parámetro que el método necesite.
```
"dave".length
line_item_one.quantity()
cart.add_line_item(next_purchase)
submit_tag "Add to Cart"
```

Los paréntesis son opcionales.

**Nombres Ruby**

Variables locales, parámetros de métodos, y nombres de métodos deben todos comenzar con letras minúsculas o con un underscore: `order`, `line_item`, y `xr2000` son todos válidos. Las variables de instancias comienzan con un signo `@`, como en `@quantity` y `product_id`. La convención Ruby es usar underscore para separar palabras en un método o nombre de variable multi-palabra (así `line_item` es preferible a `lineItem`).

Nombres de clases, nombres de módulos y las constantes deben comenzar con una letra mayúscula. Por convención ellas usan la 'capitalización' más que underscores para distinguir el comienzo de la palabra dentro del nombre. Nombres de clases como `Object`, `PurchaseOrder`, y `LineItem`.

Rails usa símbolos para identificar cosas. En particular, los usa como llaves cuando nombra parámetros de métodos y busca cosas en hashes:
```
redirect_to :action => "edit", :id => params[:id]
```

Como puede ver un símbolo es igual a un nombre de variable pero prefijado con dos puntos (:). Ejemplos de símbolos son: `:action`, `:line_item` y `:id`.

**Métodos**

Escribamos un método:
```
def say_goodnight(name)
  result = 'Good nigth, ' + name
  return result
end

# Time for bed...
puts say_goodnight('Mary-Ellen') # => 'Good night, Mary-Ellen'
puts say_goodnight('John-Boy') # => 'Good night John-Boy'
```

Usted no necesita un punto y coma al final de la frase en la medida que usted ponga cada frase en una línea separada. Los comentarios en Ruby comienzan con un `#` y corren hasta el final de la línea. La indentación no es necesaria pero la indentación de dos caracteres es un estándar de facto en Ruby.

Ruby no usa llaves `{ }` para delimitar el cuerpo de las frases que lo componene o definiciones (como con métodos y clases). A cambio, usted termina el cuerpo con la palabra clave `end`. La palabra clave `return` es opcional, si no está presente, el resultado de la última expresión evaluada es retornada.

##4.2 Tipos de datos

**Strings**

Una forma de crear objetos string es usar strings literales, lo cual es una secuencia de caracteres en comillas simples o dobles. En el caso de las comillas simples, con muy pocas excepciones, lo que usted pone entre las comillas es el valor del string.

En el caso de las comillas dobles. Primero, busca las _sustituciones_ -secuencias que comienzan con un caracter backslash- y los reemplaza con algún valor binario. El más común de ellos es `\n`, el cual es reemplzado por un caracter de nueva línea. 

Segundo, Ruby realiza la interpolación de expresiones. En el string la secuencia `#{expresion}` es reemplazada por el valor de la `expresion`.
```
def say_goodnight(name)
  "Good night, #{name.capitalize}"
end
puts say_goodnight('pa')
```

**Arreglos y hashes**


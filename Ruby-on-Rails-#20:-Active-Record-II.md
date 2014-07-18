CRUD

Consultas SQL vs Active Record

Obtener tabla usuarios

[SQL]
<code>
SELECT * FROM usuarios
</code>

[AR]
<code>
Usuarios.all
</code>

Obtener Registro

[SQL]
<code>
SELECT
FROM coches
WHERE matricula = 'MA-1525-ZA';
</code>

[AR]
<code>
Coches.where(:matricula => 'MA-1525_ZA')
</code>

### Operaciones CRUD desde la consola



























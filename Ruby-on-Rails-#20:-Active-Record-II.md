CRUD

Consultas SQL vs Active Record

Obtener tabla usuarios
[SQL]
SELECT * FROM usuarios
[AR]
Usuarios.all

Obtener Registro
[SQL]
SELECT
FROM coches
WHERE matricula = 'MA-1525-ZA';
[AR]
Coches.where(:matricula => 'MA-1525_ZA')

### Operaciones CRUD desde la consola



























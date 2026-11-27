**Materia:** administracion de base de datos 
**Alumno:** Acevedo Yañez Christian Xavier
**Fecha:** 26 novienmbre de 2026 
**Profesor/a:** diego alberto bollas paredes

---
## Introducción

Al realizar una migración o copia de una base de datos, es indispensable contar con un respaldo previo por seguridad, exportar de forma consistente los datos y objetos del esquema, y comprobar en el destino que no haya pérdida de información ni de reglas de integridad. En esta práctica se trabajó con MariaDB 11.8.6 para crear la base de datos `biblioteca`, respaldarla, migrarla hacia `biblioteca_nueva` y validar filas, *checksums*, vistas y llaves foráneas.

## Desarrollo

### 1. Preparación del directorio y creación de `biblioteca`

Se creó el directorio de trabajo `practica2`, se accedió al cliente de MariaDB, se creó la base de datos `biblioteca` con las tablas `autores` y `libros` (incluyendo clave foránea hacia `autores`), se insertaron 3 autores y 4 libros, y se creó y consultó la vista `v_libros_autor`.

```
mkdir practica2 && cd practica2
mysql -u root -p

```

```
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);

INSERT INTO autores (nombre, pais) VALUES
('Gabriel Garcia Marquez', 'Colombia'),
('Julio Cortazar', 'Argentina'),
('Octavio Paz', 'Mexico');

INSERT INTO libros (titulo, anio, autor_id) VALUES
('Cien anos de soledad', 1967, 1),
('El amor en los tiempos del colera', 1985, 1),
('Rayuela', 1963, 2),
('El laberinto de la soledad', 1950, 3);

CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l
JOIN autores a ON a.id = l.autor_id;

SELECT * FROM v_libros_autor;

```

**Resultado obtenido:** Se crearon las tablas `autores` y `libros`, se insertaron los registros y la consulta a `v_libros_autor` devolvió las 4 obras asociadas a sus respectivos autores (`Gabriel Garcia Marquez`, `Julio Cortazar` y `Octavio Paz`).

### 2. Verificación inicial y respaldo previo (`respaldo_previo.sql`)

Desde la terminal se consultaron los conteos y *checksums* de `autores` y `libros` en `biblioteca`, y se generó un respaldo de seguridad `respaldo_previo.sql` antes de ejecutar la migración.

```
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"

mariadb-dump -u root -p --databases biblioteca > respaldo_previo.sql
ls -lh respaldo_previo.sql

```

**Resultado obtenido:** En origen se obtuvieron `3` filas en `autores` y `4` en `libros`, con *checksums* `4192191419` y `1759993422`, respectivamente. El archivo `respaldo_previo.sql` se creó con un tamaño de `4.9K`.

### 3. Exportación de migración (`biblioteca_migracion.sql`) y carga en `biblioteca_nueva`

Se exportó `biblioteca` con `--single-transaction --routines --triggers --events` hacia `biblioteca_migracion.sql`, se creó la base `biblioteca_nueva` y se importó el volcado SQL.

```
mariadb-dump -u root -p --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
mariadb -u root -p -e "CREATE DATABASE biblioteca_nueva;"
mariadb -u root -p biblioteca_nueva < biblioteca_migracion.sql

```

**Resultado obtenido:** La exportación y la importación en `biblioteca_nueva` se completaron sin errores.

### 4. Comprobación en destino (filas, checksum, vista y clave foránea)

Se verificaron conteos, *checksums*, la vista `v_libros_autor` y la restricción de clave foránea intentando insertar un libro con un `autor_id` inexistente (`999`), además de revisar la definición de la tabla con `SHOW CREATE TABLE`.

```
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"

mariadb -u root -p -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"

mariadb -u root -p -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"

mariadb -u root -p -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"

```

**Resultado obtenido:** `biblioteca_nueva` conservó las `3` filas de `autores` y `4` de `libros`, los mismos *checksums* (`4192191419` y `1759993422`), la vista `v_libros_autor` mostró los 4 registros y el intento de insertar `autor_id = 999` fue rechazado con `ERROR 1452 (23000)` por violación de la clave foránea `libros_ibfk_1`.

### Tabla de comprobación de la migración

| Comprobación | Origen | Destino | ¿Coincide? | 
| ----- | ----- | ----- | ----- | 
| Filas en `autores` | 3 | 3 | Sí | 
| Filas en `libros` | 4 | 4 | Sí | 
| Checksum `autores` | 4192191419 | 4192191419 | Sí | 
| Checksum `libros` | 1759993422 | 1759993422 | Sí | 
| Vista `v_libros_autor` funciona | Sí | Sí | Sí | 
| Clave foránea activa | Sí | Sí | Sí | 

Si todo coincide, la migración fue exitosa.

### Preguntas de la actividad

1. **¿Por qué se hace un respaldo antes de migrar?**
   Para tener un punto de recuperación seguro ante cualquier fallo, corte de energía, error de escritura o modificación no deseada durante el proceso de exportación, importación o pruebas en la base de datos.

2. **¿Para qué sirve la opción `--single-transaction`?**
   Inicia una única transacción consistente (ideal en tablas transaccionales como InnoDB) para obtener una fotografía coherente de los datos al momento del respaldo sin bloquear las lecturas ni escrituras de otros clientes durante todo el volcado.

3. **¿Qué diferencia hay entre exportar con y sin `--databases`?**
   Con `--databases` se incluyen las sentencias `CREATE DATABASE ...` y `USE ...` dentro del archivo `.sql` (y permite exportar varias bases indicando sus nombres), por lo que al restaurar se crea/selecciona la base automáticamente; sin `--databases` solo se exportan los objetos (tablas, vistas, rutinas, etc.) y al importar hay que indicar la base de datos destino explícitamente.

4. **¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?**
   Comparar el número de filas (`SELECT COUNT(*)`) y comparar el resultado de `CHECKSUM TABLE` entre la base de origen y la base de destino (junto con la verificación de vistas y restricciones).

5. **Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?**
   Transferir el archivo `.sql` desde el servidor origen al servidor destino (por ejemplo, usando `scp` o `rsync`) y conectarse al servidor remoto indicando su host/puerto/credenciales (`-h`, `-P`, `-u`, `-p`) para ejecutar la importación.

## Lo nuevo que se vio en el código

* **Uso de `-e` en `mariadb` / `mysql`:** permite ejecutar sentencias SQL directamente desde la terminal sin entrar al shell interactivo (o encadenar varias consultas separadas por `;`).

* **Comando `CHECKSUM TABLE`:** calcula una suma de comprobación (*checksum*) para cada tabla indicada, útil para verificar si el contenido de las tablas en origen y destino coincide exactamente.

* **Opciones de `mariadb-dump` para migración:** `--single-transaction` (consistencia transaccional), `--routines` (procedimientos y funciones almacenadas), `--triggers` (disparadores) y `--events` (eventos programados).

* **Prueba de integridad referencial (`ERROR 1452`):** intentar insertar una fila hija (`libros`) con un `autor_id` inexistente (`999`) confirmó que la restricción `FOREIGN KEY` (`libros_ibfk_1`) quedó activa y funcionando tras la migración.

* **Formato vertical `\G`:** al final de consultas largas como `SHOW CREATE TABLE ...`, muestra cada campo en una línea en lugar de una tabla ancha difícil de leer en terminal.

## Conclusiones

1. La migración de `biblioteca` hacia `biblioteca_nueva` fue exitosa: coincidieron el conteo de filas (`3` en `autores` y `4` en `libros`) y los valores de `CHECKSUM TABLE` (`4192191419` y `1759993422`).

2. Se verificó que la vista `v_libros_autor` y la restricción de clave foránea `libros_ibfk_1` se mantuvieron operativas después de importar `biblioteca_migracion.sql`.

3. Contar con `respaldo_previo.sql` y utilizar `--single-transaction` junto con las opciones de objetos (`--routines`, `--triggers`, `--events`) aporta seguridad y consistencia al migrar bases de datos.
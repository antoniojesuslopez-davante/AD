# Tema 10 · Práctica guiada de bases de datos objeto-relacionales

**Acceso a Datos · 2.º DAM · 90 minutos**

Un aula de fabricación digital quiere registrar sus equipos, los accesorios que los acompañan y las intervenciones de mantenimiento. Usarás Oracle SQL para guardar estos datos y vincular cada intervención al equipo correspondiente.

Si ya completaste la versión de 60 minutos, comprueba que las intervenciones `101` y `102` suman **30** y **20** minutos, respectivamente. Luego empieza en el paso 7 con el mismo esquema.

## 0. Prepara la hoja SQL · 3 min

Abre SQL Developer y usa la hoja SQL de tu conexión de prácticas `DAM_TEMA10`. Ejecuta los bloques en orden con **F5** (*Ejecutar script*). La barra `/` va sola en la línea posterior a cada `CREATE TYPE`. Guarda el SQL en VS Code si quieres conservarlo.

```sql
SELECT USER AS usuario FROM dual;
```

## 1. Crea los tipos y registra dos equipos · 10 min

Un equipo tiene código, nombre y hasta tres accesorios. Una impresora 3D es un equipo que añade el ancho útil de impresión. Antes de ejecutar el bloque, localiza `NOT FINAL`, que permite extender el tipo base, y `UNDER`, que declara de qué tipo hereda la impresora.

```sql
CREATE TYPE g10_accesorios_t AS VARRAY(3) OF VARCHAR2(30);
/

CREATE TYPE g10_equipo_t AS OBJECT (
    id_equipo NUMBER,
    nombre VARCHAR2(60),
    accesorios g10_accesorios_t
) NOT FINAL;
/

CREATE TYPE g10_impresora_t UNDER g10_equipo_t (
    ancho_mm NUMBER
);
/

CREATE TABLE g10_equipos OF g10_equipo_t (
    PRIMARY KEY (id_equipo)
);

INSERT INTO g10_equipos VALUES (
    g10_equipo_t(1, 'Estacion de soldadura', g10_accesorios_t('Pinzas', 'Soporte'))
);

INSERT INTO g10_equipos VALUES (
    g10_impresora_t(2, 'Impresora 3D', g10_accesorios_t('Espatula', 'Bobina PLA'), 220)
);

SELECT e.id_equipo, e.nombre
FROM g10_equipos e
ORDER BY e.id_equipo;
```

Comprueba que aparecen dos equipos en la misma tabla. Señala en qué orden has pasado los atributos heredados y el atributo propio al constructor de la impresora.

### Si empezaste con la versión que tenía huecos

Comprueba qué tipo base quedó guardado en tu esquema.

```sql
SELECT type_name, final FROM user_types WHERE type_name = 'G10_EQUIPO_T';
```

- Si devuelve `YES`, ejecuta `ALTER TYPE g10_equipo_t NOT FINAL CASCADE CONVERT TO SUBSTITUTABLE;`. Así también podrás guardar impresoras en `G10_EQUIPOS` si esa tabla ya se creó.
- Si devuelve `NO`, el tipo ya admite herencia. Ejecuta el `CREATE TYPE g10_impresora_t UNDER ...` corregido si el subtipo todavía falta y continúa con las sentencias pendientes. Si la tabla ya tiene alguna de las filas, inserta solo la que falte.
- Si no devuelve ninguna fila, ejecuta las definiciones del bloque en orden a partir del primer tipo que falte.

## 2. Crea una intervención vinculada a un equipo · 10 min

Cada intervención se guarda como una fila relacional. Su columna `equipo` almacena una referencia a un objeto existente y su columna `acciones` contiene una colección de objetos, cada uno con una descripción y una duración.

```sql
CREATE TYPE g10_accion_t AS OBJECT (
    descripcion VARCHAR2(60),
    minutos NUMBER
);
/

CREATE TYPE g10_acciones_t AS TABLE OF g10_accion_t;
/

CREATE TABLE g10_intervenciones (
    id_intervencion NUMBER PRIMARY KEY,
    equipo REF g10_equipo_t SCOPE IS g10_equipos,
    fecha DATE NOT NULL,
    acciones g10_acciones_t
) NESTED TABLE acciones STORE AS g10_acciones_nt;

INSERT INTO g10_intervenciones (id_intervencion, equipo, fecha, acciones)
SELECT 101, REF(e), DATE '2026-12-10',
       g10_acciones_t(g10_accion_t('Calibrar cama', 15),
                      g10_accion_t('Revisar boquilla', 10))
FROM g10_equipos e
WHERE e.id_equipo = 2;

SELECT i.id_intervencion, i.equipo.nombre AS equipo
FROM g10_intervenciones i;
```

Comprueba que la intervención `101` se vincula a `Impresora 3D`. Localiza la expresión que obtiene la referencia y la restricción que fija su tabla de destino.

## 3. Abre las colecciones y añade una acción · 12 min

```sql
SELECT e.nombre AS equipo, a.COLUMN_VALUE AS accesorio
FROM g10_equipos e, TABLE(e.accesorios) a
WHERE e.id_equipo = 2
ORDER BY accesorio;

SELECT i.id_intervencion, a.descripcion, a.minutos
FROM g10_intervenciones i, TABLE(i.acciones) a
WHERE i.id_intervencion = 101
ORDER BY a.descripcion;

INSERT INTO TABLE (
    SELECT i.acciones
    FROM g10_intervenciones i
    WHERE i.id_intervencion = 101
) VALUES (g10_accion_t('Limpiar guias', 5));

COMMIT;
```

1. Repite la consulta de acciones. Debes ver tres filas.
2. Escribe una consulta con `SUM` que calcule la duración total de la intervención `101`. Reutiliza el `FROM` de la consulta de acciones.
3. Usa el filtro `VALUE(e) IS OF (g10_impresora_t)` para recuperar solo las impresoras. Proyecta el nombre y el ancho mediante `TREAT(VALUE(e) AS g10_impresora_t).ancho_mm`.
4. Explica en una frase por qué los accesorios encajan en el `VARRAY` y las acciones en la tabla anidada. ¿Cómo garantizas un orden concreto al mostrar las acciones?

Antes de continuar, comprueba los resultados de tus dos consultas. La intervención `101` debe sumar **30 minutos** y la impresora debe aparecer con **220 mm** de ancho.

## 4. Registra el mantenimiento de otro equipo · 8 min

La estación de soldadura también necesita mantenimiento. Crea la intervención `102` para el equipo `1`, con fecha `2026-12-10` y estas dos acciones. Adapta el `INSERT ... SELECT` del paso 2 para obtener la referencia de la estación con `REF(e)`.

| Acción | Minutos |
| --- | ---: |
| Limpiar punta | 8 |
| Revisar temperatura | 12 |

Comprueba visualmente a qué equipo se ha vinculado cada intervención.

```sql
SELECT i.id_intervencion, i.equipo.nombre AS equipo
FROM g10_intervenciones i
WHERE i.id_intervencion IN (101, 102)
ORDER BY i.id_intervencion;
```

Debes ver `101 · Impresora 3D` y `102 · Estacion de soldadura`. Si consta que se insertaron cero filas, comprueba que existe el equipo `1` y que es el que selecciona el `WHERE` de tu inserción.

## 5. Añade un accesorio al VARRAY · 7 min

Registra `Esponja` como tercer accesorio de la estación de soldadura. En este `UPDATE` pasas el `VARRAY` completo, conservando los dos accesorios anteriores. Compara esta operación con el `INSERT INTO TABLE` del paso 3, que añadió una acción individual a la tabla anidada.

```sql
UPDATE g10_equipos
SET accesorios = g10_accesorios_t('Pinzas', 'Soporte', 'Esponja')
WHERE id_equipo = 1;

SELECT e.nombre AS equipo, a.COLUMN_VALUE AS accesorio
FROM g10_equipos e, TABLE(e.accesorios) a
WHERE e.id_equipo = 1
ORDER BY accesorio;
```

El `UPDATE` debe afectar a una sola fila. La consulta debe mostrar `Esponja`, `Pinzas` y `Soporte` en orden alfabético. Explica qué parte del `UPDATE` mantiene los accesorios que ya tenía el equipo.

## 6. Prepara un resumen de las dos intervenciones · 7 min

Amplía tu consulta de duración del paso 3 para devolver una fila por intervención. Incluye `id_intervencion`, `COUNT(*) AS numero_acciones` y `SUM(a.minutos) AS minutos_totales`.

1. Reutiliza `FROM g10_intervenciones i, TABLE(i.acciones) a` y filtra con `WHERE i.id_intervencion IN (101, 102)`.
2. Agrupa por `i.id_intervencion` con `GROUP BY`. Ordena primero por minutos totales de mayor a menor y, si hay empate, por ID de intervención de menor a mayor.
3. Compara tu salida con la tabla y explica por qué hace falta `GROUP BY` en esta consulta.

| ID_INTERVENCION | NUMERO_ACCIONES | MINUTOS_TOTALES |
| ---: | ---: | ---: |
| 101 | 3 | 30 |
| 102 | 2 | 20 |

## 7. Prueba una corrección y deshazla · 10 min

Un compañero propone cambiar la duración de `Revisar boquilla` de 10 a 18 minutos. Quieres comprobar cómo afectaría al total antes de decidir si mantienes el cambio. Usa un punto de guardado para deshacer solo esta prueba.

1. Ejecuta `COMMIT;` para guardar la intervención `102` y el cambio en los accesorios de la estación.
2. Usa la misma hoja SQL para toda la prueba, con la confirmación automática (*Autocommit*) desactivada. Ejecuta este bloque con **F5**.

```sql
SAVEPOINT antes_de_corregir;

UPDATE TABLE (
    SELECT i.acciones
    FROM g10_intervenciones i
    WHERE i.id_intervencion = 101
) a
SET VALUE(a) = g10_accion_t('Revisar boquilla', 18)
WHERE a.descripcion = 'Revisar boquilla';

SELECT SUM(a.minutos) AS minutos_totales
FROM g10_intervenciones i, TABLE(i.acciones) a
WHERE i.id_intervencion = 101;
```

El `UPDATE` debe afectar a **una acción** y la suma debe subir a **38 minutos**. En la misma hoja, ejecuta `ROLLBACK TO antes_de_corregir;` y repite la consulta. La suma debe volver a **30 minutos**. Explica qué cláusula selecciona la intervención y cuál selecciona la acción concreta.

## 8. Programa una intervención que todavía no tiene acciones · 10 min

Registra la intervención `103` de la impresora 3D (`id_equipo = 2`) para el `2026-12-11`. Usa `g10_acciones_t()` para inicializar una colección vacía. Así podrás añadir acciones cuando empiece el mantenimiento.

```sql
INSERT INTO g10_intervenciones (id_intervencion, equipo, fecha, acciones)
SELECT 103, REF(e), DATE '2026-12-11', g10_acciones_t()
FROM g10_equipos e
WHERE e.id_equipo = 2;

SELECT i.id_intervencion, i.equipo.nombre AS equipo
FROM g10_intervenciones i
ORDER BY i.id_intervencion;
```

1. Comprueba que se insertó una fila y que la consulta muestra también `103 · Impresora 3D`.
2. Repite el resumen del paso 6 ampliando el filtro a `IN (101, 102, 103)`. Anota cuántas filas salen.
3. Explica por qué `103` aparece al consultar las intervenciones y desaparece al abrir las acciones con `TABLE(i.acciones)`. Piensa cuántas filas aporta una colección vacía.

## 9. Incluye las intervenciones pendientes en el informe · 10 min

El responsable del aula quiere ver también los mantenimientos programados que todavía no tienen acciones. Ejecuta este informe y compáralo con el resumen anterior.

```sql
SELECT i.id_intervencion,
       COUNT(a.descripcion) AS numero_acciones,
       NVL(SUM(a.minutos), 0) AS minutos_totales
FROM g10_intervenciones i, TABLE(i.acciones) (+) a
WHERE i.id_intervencion IN (101, 102, 103)
GROUP BY i.id_intervencion
ORDER BY minutos_totales DESC, i.id_intervencion;
```

| ID_INTERVENCION | NUMERO_ACCIONES | MINUTOS_TOTALES |
| ---: | ---: | ---: |
| 101 | 3 | 30 |
| 102 | 2 | 20 |
| 103 | 0 | 0 |

`(+)` conserva la fila de la intervención vacía y muestra `NULL` en los campos de su acción. `COUNT(a.descripcion)` cuenta las descripciones presentes y `NVL` convierte el resultado nulo de la suma en `0`. Sustituye temporalmente `COUNT(a.descripcion)` por `COUNT(*)`, vuelve a ejecutar la consulta y explica por qué ahora se cuenta una fila para la intervención `103`. Recupera la consulta original para el informe final.

## 10. Guarda y comprueba tu trabajo · 3 min

Cuando coincidan los resultados, ejecuta `COMMIT;` para guardar la intervención `103`. Guarda en `tema10_practica.sql` las dos consultas del paso 3, los `INSERT` de `102` y `103`, el `UPDATE` del accesorio y el informe final. Conserva la salida del informe y una frase que explique por qué la última intervención tiene cero acciones.

Si quieres consultar la sintaxis de `TABLE(...) (+)`, revisa el apartado de [operaciones con colecciones de Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/26/adobj/operations-on-collection-data-types.html).

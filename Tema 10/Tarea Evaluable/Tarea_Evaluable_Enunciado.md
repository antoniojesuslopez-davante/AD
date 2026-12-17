# Tema 10 · Tarea evaluable. Sensores de un observatorio

**Acceso a Datos · 2.º DAM · Trabajo individual · 60–75 minutos · 10 puntos**

## 1. Qué estudia el tema 10

Una base de datos **objeto-relacional** combina tablas y consultas SQL con estructuras propias del modelo de objetos. En Oracle puedes definir un tipo que reúna varios atributos, crear otro tipo que herede de él, guardar colecciones dentro de una fila y enlazar filas con objetos mediante referencias.

| Concepto | Qué significa en esta tarea |
| --- | --- |
| Tipo objeto y tabla de objetos | El tipo describe los atributos comunes de un sensor. La tabla guarda los sensores concretos. Al insertar uno, el constructor recibe los valores de sus atributos. |
| Herencia | Un sensor térmico conserva el ID, el nombre y las etiquetas del sensor base y añade su resolución. Los dos tipos de sensor se guardan en la misma tabla. |
| `VARRAY` | Colección con un máximo declarado al crear el tipo. Cada sensor del observatorio admite hasta tres etiquetas. |
| Tabla anidada | Colección que puede crecer. Cada calibración guarda sus propias lecturas y Oracle permite añadir una lectura individual. |
| `REF` y `SCOPE IS` | Una calibración guarda una referencia al objeto que representa el sensor. `SCOPE IS` restringe la tabla a la que puede apuntar esa referencia. |

## 2. Qué hicimos en la práctica guiada

En el aula de fabricación digital registramos una estación de soldadura y una impresora 3D. La impresora heredaba los datos del equipo base y añadía el ancho de impresión. Cada equipo guardaba sus accesorios en un `VARRAY`. Cada intervención apuntaba al equipo con una `REF` y almacenaba sus acciones de mantenimiento en una tabla anidada.

Abrimos esas colecciones con `TABLE(...)` para consultar sus elementos como filas. Añadimos una acción a la intervención `101` con `INSERT INTO TABLE (...)` y agrupamos las acciones para contar y sumar minutos por intervención. También filtramos las impresoras por su tipo y usamos `TREAT` para leer su ancho.

| En el aula de fabricación digital | En el observatorio |
| --- | --- |
| Equipo e impresora 3D | Sensor y sensor térmico |
| Accesorios de un equipo | Etiquetas de un sensor |
| Intervención que apunta a un equipo | Calibración que apunta a un sensor |
| Acción con descripción y minutos | Lectura con valor de referencia y valor medido |
| Resumen con número de acciones y suma de minutos | Resumen con número de lecturas y media de sus errores absolutos |

## 3. Qué vas a hacer y por qué

El observatorio necesita saber **qué sensores tiene, cómo identifica cada uno y cuánto se desvían sus medidas durante una calibración**. Primero crearás el inventario de sensores. Luego registrarás dos calibraciones vinculadas a sus sensores. Después incorporarás una lectura que ha llegado más tarde y prepararás tres consultas para revisar el inventario y los resultados.

- **Resolución del sensor.** Es el menor cambio que el sensor puede distinguir, expresado en grados Celsius. Es un atributo del sensor térmico.
- **Patrón y medida.** El patrón es el valor de referencia. La medida es lo que marca el sensor en esa prueba. Ambos valores forman una lectura.
- **Error absoluto medio.** Calcula la distancia entre patrón y medida en cada lectura, haz la media de esas distancias dentro de cada calibración y redondea el resultado a dos decimales. Por ejemplo, si en una prueba de ensayo el patrón es 10 y la medida 9,60, la diferencia es −0,40 y el error absoluto es 0,40 °C. Así las desviaciones de distinto signo aportan su magnitud a la media.

**Antes de abrir la hoja SQL**, anota en borrador qué dato pertenece al sensor y qué datos se repiten en cada calibración. Después localiza en la tabla del bloque B a qué sensor corresponde la calibración `501`. Estas dos respuestas te ayudarán a elegir los constructores y el filtro del `INSERT ... SELECT`.

### Cómo trabajar con el código de apoyo

Usa [Oracle FreeSQL](https://freesql.com/) o la conexión Oracle de prácticas del aula. En SQL Developer puedes ejecutar cada bloque con **F5** (*Ejecutar script*). Deja la barra `/` sola en la línea posterior al punto y coma de cada `CREATE TYPE`. Usa punto en los literales decimales de SQL y el formato `DATE 'AAAA-MM-DD'` para las fechas.

Las plantillas usan `__MARCADOR__` para señalar lo que debes escribir. Resuelve cada hueco leyendo los requisitos y los datos del bloque. Después ejecuta ese bloque y comprueba su salida antes de continuar. Si una sentencia falla, lee el primer error, identifica la cláusula implicada y prueba tu corrección en esa sentencia. Puedes consultar la práctica guiada y pedir una explicación puntual de un error a una IA. Escribe y adapta tú las sentencias de la tarea a partir de las pistas y verifica qué hacen con tus datos.

## 4. Encargos evaluables

### A. Crea el inventario de sensores · 2,5 puntos

1. Crea `ev10_etiquetas_t` como un `VARRAY` de hasta **tres** textos de tipo `VARCHAR2(30)`.
2. Define `ev10_sensor_t` con `id_sensor NUMBER`, `nombre VARCHAR2(60)` y `etiquetas ev10_etiquetas_t`. Permite que tenga subtipos.
3. Define `ev10_sensor_termico_t` como subtipo y añade `resolucion NUMBER(4,2)`.
4. Crea la tabla de objetos `ev10_sensores` con `id_sensor` como clave primaria. Inserta los tres sensores usando el constructor que corresponda a cada fila.

| ID | Nombre | Tipo | Etiquetas | Resolución (°C) |
| ---: | --- | --- | --- | ---: |
| 11 | Barometro Norte | Sensor base | exterior, presion | |
| 12 | Termometro Patio | Sensor térmico | exterior, patio | 0,10 |
| 13 | Termometro Cupula | Sensor térmico | interior, cupula, control | 0,25 |

**Código de apoyo.** Se incluye completa la primera inserción para que veas cómo se encaja un constructor de colección dentro de uno de objeto.

```sql
CREATE TYPE ev10_etiquetas_t AS VARRAY(__MAXIMO__) OF VARCHAR2(30);
/

CREATE TYPE ev10_sensor_t AS OBJECT (
    id_sensor NUMBER,
    nombre VARCHAR2(60),
    etiquetas __TIPO_COLECCION__
) __CLAUSULA_QUE_PERMITE_HERENCIA__;
/

CREATE TYPE ev10_sensor_termico_t UNDER __TIPO_PADRE__ (
    resolucion NUMBER(4,2)
);
/

CREATE TABLE ev10_sensores OF __TIPO_OBJETO__ (
    PRIMARY KEY (id_sensor)
);

INSERT INTO ev10_sensores VALUES (
    ev10_sensor_t(11, 'Barometro Norte', ev10_etiquetas_t('exterior', 'presion'))
);

-- Escribe las dos inserciones de los sensores térmicos.
```

**Antes de ejecutar.** ¿Qué tres valores heredados necesita el constructor térmico antes del valor de resolución? Comprueba después que el inventario contiene tres sensores.

### B. Registra las calibraciones y sus lecturas · 2,5 puntos

Define `ev10_lectura_t` con `patron NUMBER(5,2)` y `medida NUMBER(5,2)`. Crea `ev10_lecturas_t` como tabla anidada de ese tipo. Después crea la tabla relacional `ev10_calibraciones` con estas columnas.

| Columna | Requisito |
| --- | --- |
| `id_cal` | `NUMBER` y clave primaria |
| `sensor` | `REF` a `ev10_sensor_t`, acotada a `ev10_sensores` |
| `fecha` | `DATE` obligatorio |
| `lecturas` | Colección `ev10_lecturas_t`, almacenada por Oracle en `ev10_lecturas_nt` |

| ID calibración | ID sensor | Fecha | Pares patrón → medida (°C) |
| ---: | ---: | --- | --- |
| 501 | 12 | 2026-12-10 | 18 → 18,20 y 24 → 23,70 |
| 502 | 13 | 2026-12-10 | 38 → 38,25 y 42 → 42,35 |

**Código de apoyo.** Se da la estructura de la tabla y el patrón de carga. Escribe primero el tipo de cada lectura y el tipo de colección con las formas `AS OBJECT (...)` y `AS TABLE OF tipo_elemento` de la práctica guiada.

```sql
CREATE TABLE ev10_calibraciones (
    id_cal NUMBER PRIMARY KEY,
    sensor REF __TIPO_OBJETO__ SCOPE IS __TABLA_DE_DESTINO__,
    fecha DATE NOT NULL,
    lecturas ev10_lecturas_t
) NESTED TABLE lecturas STORE AS ev10_lecturas_nt;

-- Completa el patrón por separado para cada calibración.
INSERT INTO ev10_calibraciones (id_cal, sensor, fecha, lecturas)
SELECT __ID_CALIBRACION__, REF(s), DATE '2026-12-10',
       ev10_lecturas_t(
           ev10_lectura_t(__PATRON_1__, __MEDIDA_1__),
           ev10_lectura_t(__PATRON_2__, __MEDIDA_2__)
       )
FROM ev10_sensores s
WHERE s.id_sensor = __ID_SENSOR__;
```

**Antes de ejecutar.** Señala qué hueco recibe el ID de la calibración y cuál identifica el objeto del que Oracle obtiene la referencia. Comprueba después que cada inserción añade una fila.

### C. Añade una lectura y prepara los informes · 4 puntos

**Inserción en la colección · 0,75 puntos.** Ha llegado una lectura tardía de la calibración `501` con patrón `30` y medida `30,10`. Añade el objeto directamente a su tabla anidada con `INSERT INTO TABLE (...)`. La subconsulta recupera la colección de una calibración concreta y el constructor crea el elemento que se añade.

```sql
INSERT INTO TABLE (
    SELECT c.lecturas
    FROM ev10_calibraciones c
    WHERE c.id_cal = __CALIBRACION_QUE_RECIBE_LA_LECTURA__
) VALUES (ev10_lectura_t(__PATRON__, __MEDIDA__));
```

Ejecuta esa inserción una vez. Comprueba que `501` sigue siendo una sola calibración y que ahora contiene tres lecturas. Guarda la carga y la modificación con `COMMIT;`.

**Consulta A · 1 punto.** Muestra ID, nombre y resolución de los sensores térmicos, ordenados por ID. Recupera la instancia con `VALUE(s)`, filtra por su tipo con `IS OF` y usa `TREAT` para leer el atributo del subtipo.

```sql
SELECT s.id_sensor, s.nombre,
       TREAT(VALUE(s) AS __SUBTIPO__).__ATRIBUTO__ AS resolucion
FROM ev10_sensores s
WHERE VALUE(s) IS OF (__SUBTIPO__)
ORDER BY __COLUMNA_DE_ORDEN__;
```

**Consulta B · 0,75 puntos.** Muestra el nombre del sensor `13` y una fila por etiqueta, en orden alfabético. Una vez abierta la colección con `TABLE(...)`, el texto de cada elemento se obtiene con `COLUMN_VALUE`.

```sql
SELECT s.nombre, e.COLUMN_VALUE AS etiqueta
FROM ev10_sensores s, TABLE(s.__COLECCION__) e
WHERE s.id_sensor = __ID_SENSOR__
ORDER BY __COLUMNA_DE_ORDEN__;
```

**Consulta C · 1,5 puntos.** Muestra una fila por calibración con su ID, el nombre del sensor recuperado a través de su `REF`, el número de lecturas y el error absoluto medio en °C redondeado a dos decimales. Ordena el informe por ID de calibración.

1. Ejecuta este listado de apoyo y comprueba cuántas filas aporta cada calibración. `c.sensor.nombre` navega desde la calibración hasta el atributo del objeto referenciado.
2. En un borrador de consulta, calcula el error de cada fila aplicando `ABS` a la diferencia entre medida y patrón.
3. Escribe el informe final a partir del mismo `FROM`. Agrupa por ID de calibración y nombre del sensor. Usa `COUNT(*)` para contar las lecturas de cada grupo y combina `AVG` y `ROUND` para calcular y redondear la media de sus errores absolutos. Comprueba a mano el resultado de la calibración `501` con los datos del enunciado antes de compararlo con la salida SQL.

```sql
-- Listado de apoyo. Una fila por lectura.
SELECT c.id_cal, c.sensor.nombre AS sensor, l.patron, l.medida
FROM ev10_calibraciones c, TABLE(c.lecturas) l
ORDER BY c.id_cal, l.patron;
```

### D. Entrega y justificación · 1 punto

- **`apellido_nombre_tema10.sql`**. Entrega un único archivo con la creación, la carga, la modificación y las consultas A, B y C, en ese orden. Debe ejecutarse en un esquema de prácticas donde todavía no existan los objetos `ev10_*`. Revisa que has sustituido todos los marcadores.
- **`apellido_nombre_resultados.md`**. Copia las salidas de A, B y C en texto o en tablas Markdown. Después responde a estas tres preguntas **en un máximo de cinco líneas en total**, con tus palabras y usando al menos un dato concreto de la tarea.

  1. ¿Qué requisito del inventario justifica guardar las etiquetas en un `VARRAY`?
  2. ¿Qué operación has hecho sobre la calibración `501` que justifica usar una tabla anidada para las lecturas?
  3. ¿A qué tabla puede apuntar la referencia de una calibración y qué cláusula fija esa restricción?

### Comprobación antes de entregar

| Consulta | Resultado que debes comprobar |
| --- | --- |
| A | Dos sensores térmicos, ordenados por ID. |
| B | Tres etiquetas del sensor `13`, ordenadas alfabéticamente. |
| C | Dos calibraciones, ordenadas por ID. La `501` tiene tres lecturas y la `502` tiene dos. |

### Referencias de consulta

- [Colecciones y operaciones sobre sus elementos en Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/19/adobj/operations-on-collection-data-types.html)
- [Tipos de objeto y referencias en Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/18/adobj/Sql-object-types-and-references.html)

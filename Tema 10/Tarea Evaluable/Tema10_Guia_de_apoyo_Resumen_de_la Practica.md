# Tema 10 · Del taller al observatorio

**2.º DAM · Acceso a Datos · Oracle y SQL Developer**  
Guía de consulta para la práctica de 90 minutos y la tarea evaluable.

> Imagina que eres responsable del taller. Te preguntan qué máquinas hay, qué accesorios tiene cada una, qué trabajos se han realizado, cuánto tiempo han llevado y qué queda pendiente. ¿Dónde buscarías cada dato?

**Cómo usar esta guía.** Sigue primero el recorrido de la impresora. Después busca el apartado de la evaluable en el que estás trabajando. Antes de escribir SQL, completa esta frase en voz alta. «Quiero que cada fila del resultado represente…».

[Esquema del taller](#el-taller) · [Ejemplos SQL](#consultas-del-taller) · [Guía de la evaluable](#el-observatorio) · [Entrega](#antes-de-entregar)

## El taller

Un **equipo** es una máquina. Una **intervención** es una visita de mantenimiento a esa máquina en una fecha. Una **acción** es un trabajo concreto que se hace durante la visita.

```mermaid
flowchart TD
    T["Taller de fabricación digital"] --> E["1 · Estación de soldadura"]
    T --> P["2 · Impresora 3D · 220 mm"]
    E -.-> A["Pinzas, soporte y esponja"]
    P -.-> B["Espátula y bobina PLA"]
    E --> I2["102 · 10 de diciembre"]
    P --> I1["101 · 10 de diciembre"]
    P --> I3["103 · 11 de diciembre"]
    I2 --> D["Limpiar punta · 8 min"]
    I2 --> F["Revisar temperatura · 12 min"]
    I1 --> G["Calibrar cama · 15 min"]
    I1 --> H["Revisar boquilla · 10 min"]
    I1 --> J["Limpiar guías · 5 min"]
    I3 --> K["Pendiente · Sin acciones"]
    D --> R["102 · 20 min"]
    F --> R
    G --> S["101 · 30 min"]
    H --> S
    J --> S
    K --> U["103 · 0 min"]
    R --> V["Informe · 3 intervenciones · 5 acciones · 50 min"]
    S --> V
    U --> V
    classDef equipo fill:#dbeafe,stroke:#2563eb,color:#142d50
    classDef visita fill:#d1fae5,stroke:#047857,color:#064e3b
    classDef pendiente fill:#fef3c7,stroke:#b45309,color:#78350f
    class E,P equipo
    class I1,I2 visita
    class I3,K,U pendiente
    style V fill:#143453,color:#ffffff
```

Las líneas discontinuas llevan a los accesorios. Las continuas permiten seguir el trabajo de cada equipo hasta el informe. En Oracle, la referencia se guarda en la intervención y apunta al equipo.

**Sigue la impresora con el dedo.** El día 10 se hicieron tres trabajos. El día 11 se programó otra visita. ¿Cuántas impresoras hay que guardar en el inventario?

<details>
<summary>Comprueba tu razonamiento</summary>

Una sola. Las intervenciones 101 y 103 tienen identificadores distintos, pero las dos apuntan al equipo 2. La 103 ya tiene fecha y equipo aunque su colección de acciones esté vacía.

</details>

### Resultado final del taller

| Intervención | Equipo | Acciones | Minutos |
|---|---|---:|---:|
| 101 | Impresora 3D | 3 | 30 |
| 102 | Estación de soldadura | 2 | 20 |
| 103 | Impresora 3D | 0 | 0 |
| **3 intervenciones** | **2 equipos distintos** | **5** | **50** |

La tabla añade los nombres y el total para facilitar la lectura. Los 50 minutos son tiempo de mantenimiento registrado. Los 90 minutos corresponden a la sesión de clase.

### Qué construimos en 90 minutos

| Minutos de clase | Trabajo | Comprueba que… |
|---|---|---|
| 0–13 | Abrir la hoja SQL, definir tipos y crear el inventario. | Hay dos equipos y solo la impresora tiene ancho de impresión. |
| 13–23 | Registrar la intervención 101. | La referencia lleva a la impresora. |
| 23–35 | Abrir las colecciones y añadir «Limpiar guías». | La 101 pasa de 25 a 30 minutos. |
| 35–50 | Registrar la 102 y añadir una esponja a la estación. | Se conservan las pinzas y el soporte. |
| 50–57 | Agrupar las acciones por intervención. | Hay dos filas en el resumen. |
| 57–67 | Probar un cambio y deshacerlo. | La 101 pasa de 30 a 38 minutos y vuelve a 30. |
| 67–87 | Crear la 103 y ajustar el informe. | La visita pendiente aparece con dos ceros. |
| 87–90 | Guardar y comprobar los resultados. | El informe contiene las tres visitas. |

## Consultas del taller

Los ejemplos usan los objetos `g10_*` de la práctica guiada. Puedes ejecutar los SELECT si ya has creado y cargado el taller. **Mantén estos ejemplos separados del archivo evaluable**, que utiliza `ev10_*`.

### 1. ¿Cómo sabe Oracle qué es una impresora?

| Elemento | Función en el taller |
|---|---|
| `AS OBJECT` | Define los atributos comunes de un equipo. |
| `NOT FINAL` y `UNDER` | Permiten crear un subtipo que hereda esos atributos y añade el ancho. |
| `CREATE TABLE … OF` | Crea la tabla que guarda los objetos concretos. |
| `VALUE(e)` | Recupera el objeto completo de la fila. |
| `IS OF` | Comprueba si el objeto pertenece al tipo indicado. |
| `TREAT` | Permite leer el atributo específico del subtipo. |

```sql
SELECT e.id_equipo, e.nombre,
       TREAT(VALUE(e) AS g10_impresora_t).ancho_mm AS ancho
FROM g10_equipos e
WHERE VALUE(e) IS OF (g10_impresora_t)
ORDER BY e.id_equipo;
```

**Predicción.** ¿Qué fila supera el filtro? Solo la impresora 3D, con 220 mm. Identifica la línea que decide qué filas entran y la que recupera el ancho.

### 2. ¿Cómo se convierte una lista en filas?

```sql
SELECT e.nombre, x.COLUMN_VALUE AS accesorio
FROM g10_equipos e, TABLE(e.accesorios) x
WHERE e.id_equipo = 1
ORDER BY x.COLUMN_VALUE;
```

La estación ocupa una fila en el inventario. Al abrir su `VARRAY(3)` con `TABLE`, aparecen tres filas tras añadir la esponja. Cada elemento es un texto y se lee con `COLUMN_VALUE`.

### 3. ¿Qué cambia cuando cada elemento es un objeto?

```sql
SELECT i.id_intervencion, i.equipo.nombre AS equipo,
       a.descripcion, a.minutos
FROM g10_intervenciones i, TABLE(i.acciones) a
ORDER BY i.id_intervencion, a.descripcion;
```

- `i` representa una intervención. Al insertarla, `REF(e)` obtiene la referencia al equipo elegido. `SCOPE IS` limita la tabla de destino.
- `i.equipo.nombre` sigue esa referencia hasta el nombre del equipo.
- `a` representa una acción. Como tiene dos atributos, puedes pedir `a.descripcion` y `a.minutos` por separado.

**¿Por qué salen cinco filas si hay tres intervenciones?** La 101 aporta tres acciones, la 102 aporta dos y la 103 ninguna.

### 4. ¿Cómo conservamos una visita pendiente?

```sql
SELECT i.id_intervencion,
       COUNT(a.descripcion) AS numero_acciones,
       NVL(SUM(a.minutos), 0) AS minutos_totales
FROM g10_intervenciones i, TABLE(i.acciones) (+) a
WHERE i.id_intervencion IN (101, 102, 103)
GROUP BY i.id_intervencion
ORDER BY minutos_totales DESC, i.id_intervencion;
```

En este informe, `(+)` conserva la 103. La fila que se conserva tiene una descripción nula. Por eso `COUNT(a.descripcion)` da 0 y `COUNT(*)` daría 1. `NVL` convierte la suma nula en 0.

### 5. ¿Cómo modificamos los datos?

| Operación practicada | Qué ocurrió |
|---|---|
| `UPDATE` del VARRAY | Al reconstruir la lista con la esponja incluimos también los dos accesorios anteriores. |
| `INSERT INTO TABLE (...)` | Añadimos una acción individual a la colección de la 101. Seguía existiendo una sola intervención 101. |
| `SAVEPOINT` y `ROLLBACK TO` | Probamos a cambiar la revisión de la boquilla de 10 a 18 minutos y deshicimos ese cambio. |
| `COMMIT` | Confirmamos los cambios que queríamos conservar. |

## El observatorio

Ahora gestionas sensores. Una **calibración** comprueba cómo mide un sensor. Cada **lectura** compara el valor de referencia (patrón) con el valor que indica el aparato (medida).

| Taller | Observatorio | Pregunta para orientarte |
|---|---|---|
| Equipo | Sensor | ¿Qué atributos comparten todos? |
| Impresora y ancho | Sensor térmico y resolución | ¿Qué dato pertenece solo al subtipo? |
| Accesorios | Etiquetas | ¿Cuántos textos admite cada objeto? |
| Intervención | Calibración | ¿A qué objeto apunta la referencia? |
| Acción | Lectura | ¿Qué dos números forman una lectura? |
| Suma de minutos | Media de errores absolutos | ¿Qué debes calcular antes de agrupar? |

### A · Inventario de sensores · 2,5 puntos

Empieza por los tipos que necesitan los demás. Define las etiquetas, luego el sensor base, después el subtipo y finalmente la tabla de objetos. Antes de insertar cada sensor, revisa qué constructor le corresponde. En el subtipo, escribe primero los atributos heredados y después el atributo propio.

**Control.** Debes tener tres sensores en la misma tabla. ¿Por qué solo dos tienen resolución?

### B · Calibraciones y lecturas · 2,5 puntos

Dibuja una calibración en papel. Escribe su ID, el sensor al que apunta, la fecha y la lista de pares patrón–medida. Distingue el tipo de una lectura del tipo que guarda la colección completa.

**Si el INSERT inserta cero filas**, ejecuta solo el SELECT que busca el sensor. Comprueba que utilizas el ID del sensor y que ya existe en el inventario.

### C · Lectura tardía e informes · 4 puntos

Primero localiza la colección que debe recibir la lectura. Ejecuta la inserción una sola vez, comprueba los recuentos y guarda con `COMMIT;`. Si dudas de si ya la añadiste, consulta las lecturas antes de repetir la sentencia.

| Consulta | Una fila representa… | Ejemplo del taller | Control |
|---|---|---|---|
| A | Un sensor térmico | Filtrar impresoras y leer su ancho | 2 filas por orden de ID |
| B | Una etiqueta del sensor 13 | Abrir los accesorios de la estación | 3 filas por orden alfabético |
| C | Una calibración | Agrupar acciones por intervención | 2 filas por orden de ID |

**La consulta C, paso a paso.** Ejecuta el listado de apoyo del enunciado. Debes ver cinco lecturas. Después calcula la distancia de cada medida a su patrón. Agrupa por ID de calibración y nombre del sensor. Cuenta las lecturas con `COUNT(*)`, calcula la media de las distancias y redondea al final a dos decimales. En este ejercicio ambas calibraciones tienen lecturas.

<details>
<summary>Ejemplo de ensayo · ¿Por qué se aplica ABS antes de AVG?</summary>

| Patrón | Medida | Medida menos patrón | Error absoluto |
|---:|---:|---:|---:|
| 10,00 | 9,60 | −0,40 | 0,40 |
| 20,00 | 20,20 | +0,20 | 0,20 |

El error absoluto medio es (0,40 + 0,20) / 2 = **0,30 °C**. Si promedias primero las diferencias, los signos se compensan y obtienes −0,10. Aplicar el valor absoluto al final daría 0,10 °C, un resultado incorrecto.

En SQL escribe los literales decimales con punto, por ejemplo `9.60`. Haz ahora la misma tabla en papel con las tres lecturas de la 501 y contrasta el cálculo con Oracle.

</details>

## Antes de entregar

**D · Entrega y justificación · 1 punto**

- [ ] Mi archivo `apellido_nombre_tema10.sql` contiene creación, carga, modificación y consultas A, B y C, en ese orden.
- [ ] He eliminado los marcadores del código de apoyo. El script está preparado para un esquema donde todavía no existen los objetos `ev10_*`.
- [ ] La 501 tiene tres lecturas y la 502 tiene dos. He contrastado la media de la 501 con mi cálculo manual.
- [ ] En `apellido_nombre_resultados.md` he copiado las tres salidas en texto o tablas.
- [ ] He respondido con mis palabras a las tres preguntas del enunciado sobre etiquetas, lectura tardía y destino de la referencia. He usado al menos un dato concreto y un máximo de cinco líneas en total para las tres respuestas.

**Última comprobación.** Si te salen cinco filas en la consulta C, pregúntate qué representa cada una. ¿Estás mostrando las lecturas individuales o el resumen de cada calibración?

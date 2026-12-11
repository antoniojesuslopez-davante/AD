# Tema 10 · Ensayo

**Acceso a Datos · 2.º DAM · Sesión propuesta de 60 minutos**

Al terminar, deberemos distinguir una tabla de objetos de una tabla con columnas objeto-relacionales, elegir una colección a partir de los requisitos, enlazar una fila con un objeto y recuperar atributos de un subtipo.




### Microdemostración de tipo, método y almacenamiento

La primera consulta devuelve `3, 5`. La segunda devuelve `1, 4, 6, 10`.

```sql
CREATE TYPE d10_punto_t AS OBJECT (
    x NUMBER,
    y NUMBER,
    MEMBER FUNCTION distancia RETURN NUMBER
);
/

CREATE TYPE BODY d10_punto_t AS
    MEMBER FUNCTION distancia RETURN NUMBER IS
    BEGIN
        RETURN ABS(SELF.x) + ABS(SELF.y);
    END distancia;
END;
/

CREATE TABLE d10_puntos OF d10_punto_t;
CREATE TABLE d10_registros (id NUMBER PRIMARY KEY, coordenada d10_punto_t);

INSERT INTO d10_puntos VALUES (d10_punto_t(3, 5));
INSERT INTO d10_registros VALUES (1, d10_punto_t(4, 6));

SELECT p.x, p.y FROM d10_puntos p;
SELECT r.id, r.coordenada.x, r.coordenada.y,
       r.coordenada.distancia() AS distancia_manhattan
FROM d10_registros r;
```



## 1. Ensayo de la práctica guiada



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

-- Comprobaciones tras anadir la tercera accion
SELECT i.id_intervencion, a.descripcion, a.minutos
FROM g10_intervenciones i, TABLE(i.acciones) a
WHERE i.id_intervencion = 101
ORDER BY a.descripcion;

SELECT SUM(a.minutos) AS minutos_totales
FROM g10_intervenciones i, TABLE(i.acciones) a
WHERE i.id_intervencion = 101;

SELECT e.nombre,
       TREAT(VALUE(e) AS g10_impresora_t).ancho_mm AS ancho_mm
FROM g10_equipos e
WHERE VALUE(e) IS OF (g10_impresora_t);
```

### Resultados y respuestas

| Comprobación | Resultado esperado |
| --- | --- |
| Equipos en la tabla de objetos | `1 · Estacion de soldadura`, `2 · Impresora 3D` |
| Intervención y navegación por `REF` | `101 · Impresora 3D` |
| Accesorios de la impresora, ordenados por nombre | `Bobina PLA`, `Espatula` |
| Acciones antes de la inserción | `Calibrar cama · 15`, `Revisar boquilla · 10` |
| Acciones después de la inserción | `Calibrar cama · 15`, `Limpiar guias · 5`, `Revisar boquilla · 10` |
| `SUM` e impresión | `30` minutos y `Impresora 3D · 220` mm |



### Reiniciar el ensayo



```sql
DROP TABLE g10_intervenciones;
DROP TABLE g10_equipos;
DROP TYPE g10_impresora_t;
DROP TYPE g10_equipo_t;
DROP TYPE g10_accesorios_t;
DROP TYPE g10_acciones_t;
DROP TYPE g10_accion_t;

DROP TABLE d10_registros;
DROP TABLE d10_puntos;
DROP TYPE d10_punto_t;
```


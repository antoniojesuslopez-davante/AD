# Laboratorio de Oracle con Docker y SQL Developer · Tema 10

**Acceso a Datos · 2.º DAM · 60 minutos · Windows 11**

En esta sesión vas a ejecutar **Oracle Free** en tu equipo Windows 11 y conectarte con **SQL Developer**. Partirás de WSL 2 y Docker Desktop ya operativos en modo de contenedores Linux. Al final comprobarás que puedes crear y consultar una tabla de objetos.

| Tiempo orientativo | Trabajo |
| --- | --- |
| 0–5 min | Lanza la descarga de Oracle Free. |
| 5–25 min | Mientras se descarga Oracle, prepara SQL Developer y la ficha de conexión. |
| 25–45 min | Cuando termine la descarga, arranca Oracle y crea el usuario de prácticas. |
| 45–60 min | Ejecuta el bloque de verificación y localiza los objetos en SQL Developer. |

Si la descarga sigue al final de la hora, deja SQL Developer abierto con la ficha preparada. Cuando termine, retoma desde el **paso 3**.

## 1. Inicia la descarga de Oracle Free

Con Docker Desktop en marcha, ejecuta este comando en **PowerShell** y mantén la terminal abierta hasta que termine la descarga.

```powershell
docker pull container-registry.oracle.com/database/free:latest
```

## 2. Prepara SQL Developer mientras se descarga la imagen

1. Abre la [página oficial de descargas de Oracle SQL Developer](https://www.oracle.com/es/database/sqldeveloper/technologies/download/).
2. Descarga el **ZIP para Windows de 64 bits con JDK 17 incluido**. Extrae todo el ZIP en una carpeta de tu usuario, por ejemplo `Documentos\SQLDeveloper`.
3. Abre `sqldeveloper.exe` desde la carpeta extraída con doble clic. Java viene incluido en ese ZIP.
4. Pulsa el **`+` verde** del panel **Conexiones** (*Connections*) y prepara esta ficha. Pulsa **Probar** cuando el contenedor esté listo.

| Campo | Valor |
| --- | --- |
| Nombre de la conexión | `Oracle Docker - SYSTEM` |
| Usuario | `SYSTEM` |
| Contraseña | `ADT102026` |
| Rol | `Default` o `Predeterminado` |
| Tipo de conexión | `Basic` o `Básico` |
| Nombre de host | `localhost` |
| Puerto | `1521`, o `1522` si utilizas el puerto alternativo del paso 3 |
| Nombre del servicio (*Service name*) | `FREEPDB1`. Marca esta opción en el selector situado debajo del puerto. |

## 3. Crea y arranca tu contenedor Oracle

Cuando `docker pull` termine, comprueba si el puerto `1521` está disponible.

```powershell
Get-NetTCPConnection -State Listen -LocalPort 1521 -ErrorAction SilentlyContinue
```

Si la comprobación devuelve una fila, cambia `127.0.0.1:1521:1521` por `127.0.0.1:1522:1521` en el comando y usa `1522` en SQL Developer. El puerto de Oracle dentro del contenedor sigue siendo `1521`. Pega el comando en una sola línea.

```powershell
docker run -d --name oracle-tema10 -p 127.0.0.1:1521:1521 -e 'ORACLE_PWD=ADT102026' -v oracle-tema10-datos:/opt/oracle/oradata container-registry.oracle.com/database/free:latest
```

`ORACLE_PWD` configura la contraseña inicial de `SYSTEM` al inicializar una base de datos nueva. El volumen `oracle-tema10-datos` conserva los datos y `127.0.0.1` deja el puerto accesible desde el mismo ordenador.

Comprueba el estado. La primera inicialización tarda unos minutos. Cuando aparezca **`healthy`** en `STATUS`, vuelve a SQL Developer.

```powershell
docker ps --filter name=oracle-tema10
```

Si necesitas ver el progreso, usa `docker logs -f oracle-tema10`. Pulsa **Ctrl+C** para volver a PowerShell. El contenedor seguirá funcionando.

## 4. Conecta y crea el usuario del tema 10

1. En la ficha **Oracle Docker - SYSTEM**, pulsa **Probar**. Si aparece **Status: Success** o **Estado: Correcto**, pulsa **Conectar**.
2. En la hoja SQL, verifica la sesión con **F5** y mira la pestaña **Salida de script** (*Script Output*).

   ```sql
   SELECT USER AS usuario,
          SYS_CONTEXT('USERENV', 'CON_NAME') AS contenedor
   FROM dual;
   ```

   Deben aparecer `SYSTEM` y `FREEPDB1`.

3. Para crear el usuario `DAM_TEMA10`, ejecuta este bloque con **F5** en la hoja de `SYSTEM`. Sustituye `SustituyeEstaClave26` por tu contraseña de prácticas.

   ```sql
   CREATE USER dam_tema10 IDENTIFIED BY "SustituyeEstaClave26"
     DEFAULT TABLESPACE USERS
     QUOTA 100M ON USERS;

   GRANT CREATE SESSION, CREATE TABLE, CREATE TYPE TO dam_tema10;
   ```

4. Crea una segunda conexión llamada **Oracle Docker - DAM_TEMA10**. Repite host, puerto y servicio. Introduce `dam_tema10` como usuario y su contraseña de prácticas. Pulsa **Probar** y **Conectar**. Usa esta conexión para los ejercicios del tema.

## 5. Verifica que el laboratorio está listo

En la hoja SQL de **Oracle Docker - DAM_TEMA10**, ejecuta el bloque completo con **F5**. Deja la barra `/` sola en una línea tras `CREATE TYPE`.

```sql
CREATE TYPE lab10_punto_t AS OBJECT (
    x NUMBER,
    y NUMBER
);
/

CREATE TABLE lab10_puntos OF lab10_punto_t;

INSERT INTO lab10_puntos VALUES (lab10_punto_t(3, 5));
COMMIT;

SELECT p.x, p.y FROM lab10_puntos p;
```

La prueba pasa si **Salida de script** muestra una fila con `X = 3` e `Y = 5`. Para verla desde la interfaz, despliega la conexión **DAM_TEMA10 → Tablas → LAB10_PUNTOS → Datos**. En **Tipos** aparecerá `LAB10_PUNTO_T`. Si acabas de crearlos, haz clic derecho en **Tablas** o **Tipos** y selecciona **Actualizar**. Si vuelves a abrir el laboratorio, puedes comprobar esos objetos desde la interfaz y continuar con la práctica guiada.

## Si un paso falla

| Síntoma | Qué comprobar |
| --- | --- |
| SQL Developer indica `ORA-12541` | Revisa que el contenedor esté en marcha y que el puerto de SQL Developer coincida con el que aparece antes de `->` en `docker ps`. |
| SQL Developer indica `ORA-12514` | Espera a que aparezca `healthy` y comprueba que elegiste **Nombre del servicio** con `FREEPDB1`. |
| Oracle indica `ORA-01017` | Revisa el usuario y la contraseña de esa conexión. `SYSTEM` usa la contraseña de `ORACLE_PWD` y `DAM_TEMA10` usa la que elegiste en el paso 4. |
| `CREATE TYPE` indica `ORA-01031` | Comprueba que ejecutaste el `GRANT` del paso 4 como `SYSTEM` en `FREEPDB1` y que la hoja de trabajo está conectada como `dam_tema10`. |

Al terminar puedes parar Oracle con `docker stop oracle-tema10`. La siguiente vez, arráncalo con `docker start oracle-tema10` y espera a que esté listo antes de conectar.

## Documentación oficial

- [Oracle Database Free · Descargas y primeros pasos](https://www.oracle.com/database/free/get-started/).
- [Oracle · Imagen de base de datos para Docker](https://github.com/oracle/docker-images/tree/main/OracleDatabase/SingleInstance).
- [Oracle · Conectar con SQL Developer](https://docs.oracle.com/en/database/oracle/oracle-database/19/tdddg/connecting-oracle-database-sql-developer.html).

# Tema 9 · ¿A quién convocamos a recuperación?

**2.º DAM · Acceso a Datos · Trabajo individual · 70 minutos · 10 puntos**

Secretaría necesita una lista de estudiantes con **menos de 5**. Antes de enviar los avisos, se revisará una sola nota. Primero ensayarás el cambio a 5,0 y después lo guardarás. Al final tendrás que demostrar qué quedó en la base de datos y a quién hay que avisar.

**Si ya has ejecutado las dos cargas y ves diez fichas con `lista`**, empieza en A3. Si alguien ha confirmado una nota en esa base, utiliza la ruta de recuperación del final.

| Minutos | Trabajo | Qué debes tener al terminar | Puntos |
|---|---|---|---:|
| 0–12 | A · Preparar y leer | ID, nota, explicación de la segunda carga y predicción | 1,5 |
| 12–27 | B · Filtrar y ordenar | Un listado con corte variable y orden correcto | 2,5 |
| 27–37 | C · Contar | Dos informes iniciales guardados en la plantilla | 1,5 |
| 37–60 | D · Revisar | Pruebas del ensayo y la confirmación al reabrir | 3 |
| 60–70 | E · Comunicar y entregar | Informe final, mensaje y ZIP comprobado | 1,5 |

## A · Prepara la base y haz una predicción

### A1 · Minutos 0–4 · Abre el proyecto adecuado

1. Extrae `T9_Alumnado_Completo.zip` en una carpeta nueva. En VS Code elige **Archivo → Abrir carpeta** y selecciona la que contiene `src`, `README.md` y `RESPUESTAS.md`.
2. Comprueba que la carpeta `lib` incluida está junto a `src`. Deja la base de la academia en su carpeta original. Esta práctica usa `datos/revision.odb`.
3. Abre `src/Alumno.java` para consultar sus atributos y métodos. Abre `src/Revision.java` para programar. Abre `RESPUESTAS.md` a la derecha con **Dividir editor**. Escribe tu nombre.
4. Selecciona **Terminal → Nuevo terminal**. Elige PowerShell. Ejecuta cada línea por separado, sin copiar el indicador `PS C:\...>`.

```powershell
Get-Location
Get-ChildItem -Name
Get-ChildItem lib -Name
java -version
javac -version
```

Comprueba que ves `src` y que `lib` contiene `objectdb-2.9.6.jar`, `javax.persistence-api-2.2.jar` y `javax.transaction-api-1.3.jar`. Esta guía usa la variante javax. Conserva las bibliotecas y los imports incluidos.

### A2 · Minutos 4–8 · Compila y comprueba la carga

```powershell
New-Item -ItemType Directory -Force bin, datos | Out-Null
javac -encoding UTF-8 -cp "lib/*" -d bin src/Alumno.java src/Revision.java
```

La primera línea prepara las carpetas. La segunda transforma los fuentes en archivos `.class` dentro de `bin`. Si vuelve el indicador de PowerShell sin errores, continúa. Si falla, corrige el primer error y vuelve a compilar.

1. Ejecuta `java -cp "bin;lib/*" Revision cargar`. En una base nueva debe aparecer `Carga completada`.
2. Ejecuta **otra vez** el mismo comando. Copia el mensaje completo en A de `RESPUESTAS.md`.
3. Ejecuta `java -cp "bin;lib/*" Revision lista`. Cuenta las fichas y comprueba que son diez.

> Si ves los avisos sobre `sun.misc.Unsafe::allocateMemory` de ObjectDB 2.9.6, lee lo que aparece debajo. Si sale el resultado esperado, continúa. Si aparece una excepción o falta la salida, conserva el mensaje y revisa la tabla de incidencias.

### A3 · Minutos 8–12 · Lee antes de escribir código

1. En `Revision.java` pulsa **Ctrl + F** y busca `static void cargar`. Localiza `COUNT(a)`, la condición que examina `total` y el `return`. Sigue el recorrido de la segunda carga con el dedo. ¿Llega al bucle que ejecuta `persist`? Cita la condición y explica qué evita.
2. Mira la inicial de tu **primer apellido**. De **A a M** revisas a **Hugo**. De **N a Z**, incluida la **Ñ**, revisas a **Bruno**.
3. En tu listado, lee cada fila como **ID | nombre | edad | nota**. Copia el ID y la nota de tu expediente en la cabecera de la plantilla. El primer número identifica la ficha. El tercero es la edad.
4. Recorre las diez notas. Escribe en A los nombres que crees que saldrán con corte 5, de mayor a menor nota. Decide qué hacer con un 5 exacto. Conserva esta predicción aunque luego cambies de opinión.

**Control del minuto 12.** Debes poder señalar tu ficha y explicar por qué la segunda carga no añadió otras diez.

## B · Programa la lista de avisos

### B1 · Minutos 12–15 · Averigua qué hace el programa inicial

Ejecuta esta orden antes de editar el método.

```powershell
java -cp "bin;lib/*" Revision informe 5
```

El programa inicial muestra todo el grupo y termina con `Pendientes = -1`. Es un valor provisional. Busca `case "informe"` en `main`. El argumento `5` se convierte en un número y llega a `informe` con el nombre `corte`. Busca ahora `static void informe`.

### B2 · Minutos 15–23 · Cambia únicamente las dos zonas B

1. Localiza `String jpql`. En `SELECT a FROM Alumno a`, la letra `a` representa una ficha. Busca en `Alumno.java` cómo se llama exactamente el atributo que vas a comparar.
2. Añade una condición `WHERE`. Traduce «estrictamente inferior» al operador adecuado. Usa un parámetro con nombre para que el mismo código funcione con 5, 6 o cualquier otro corte.
3. Añade `ORDER BY` con dos criterios separados por coma. Primero la nota de mayor a menor. En caso de empate, el nombre de A a Z. Recuerda que `DESC` es descendente y `ASC` es ascendente.
4. En el segundo comentario B, enlaza el parámetro con la variable `corte`. Conserva `getResultList()` y la impresión de cada ficha.
5. Deja el contador para C. Guarda con **Ctrl + S**.

Ejemplo con **otro atributo** para entender la sintaxis. Fíjate en dónde aparecen los dos puntos y en qué lugar se pasa el valor de Java.

```java
String ejemplo = "SELECT a FROM Alumno a WHERE a.edad >= :min ORDER BY a.edad ASC";
em.createQuery(ejemplo, Alumno.class)
  .setParameter("min", 20)
  .getResultList().forEach(System.out::println);
```

### B3 · Minutos 23–27 · Comprueba el filtro

```powershell
javac -encoding UTF-8 -cp "lib/*" -d bin src/Alumno.java src/Revision.java
java -cp "bin;lib/*" Revision informe 5
```

Compara los nombres y el orden con tu predicción. En B y C de la plantilla explica qué ocurre con Celia y por qué. Si tus resultados difieren de la predicción, identifica cuál de los dos razonamientos debes corregir. Ignora por ahora el `-1`.

**Cada vez que edites Java**, guarda, compila y solo entonces ejecuta. Si falla la compilación, `java` podría ejecutar una versión anterior. Usa la flecha ↑ de PowerShell para recuperar comandos y revisa la línea antes de pulsar Intro.

## C · Cuenta los avisos y prueba otro corte

### C1 · Minutos 27–33 · Sustituye el contador provisional

1. Vuelve a `cargar` y localiza la línea que obtiene `total`. Identifica qué cuenta, qué tipo devuelve y cómo recoge un único resultado.
2. En la zona C de `informe`, sustituye el valor `-1` por una segunda consulta con `COUNT(a)`. Mantén la variable `pendientes` y su impresión.
3. Aplica la misma condición de B y enlaza el parámetro también en esta segunda consulta. Cada consulta recibe su propio valor. Para contar puedes omitir la ordenación.
4. Comprueba que utilizas `Long.class` y `getSingleResult()`. El ejercicio exige que cuente la base de datos. Evita `.size()` y los totales escritos a mano.

### C2 · Minutos 33–37 · Conserva las dos salidas iniciales

```powershell
javac -encoding UTF-8 -cp "lib/*" -d bin src/Alumno.java src/Revision.java
java -cp "bin;lib/*" Revision informe 5
java -cp "bin;lib/*" Revision informe 6
```

1. Pega en B y C de `RESPUESTAS.md` las dos salidas con sus nombres, notas y líneas `Pendientes = ...`. Identifica el corte de cada una.
2. Comprueba que el número de fichas de cada salida coincide con su contador. Si difieren, compara ambos filtros y los parámetros.
3. Explica quién entra al elevar el corte y qué sucede con Fabio en el límite exacto. El criterio real de secretaría sigue siendo 5.

> **Antes de guardar cambios en la base**, comprueba que conservas los dos informes iniciales. Si estás bloqueado con la consulta, puedes preparar el método D y probar el ensayo mientras corriges B y C. Deja la confirmación para después de recoger las evidencias iniciales.

## D · Ensaya la revisión y después confírmala

### D1 · Minutos 37–41 · Sigue el recorrido desde el teclado

Busca `case "ensayo"` en `main`. Lee la llamada a `revisar` y completa la predicción de D en la plantilla antes de ejecutar.

| Entrada | Qué recibe el método | Qué tendrás que comprobar |
|---|---|---|
| `ensayo` seguido del ID | El ID y `confirmar = false` | Qué nota reaparece tras descartar el cambio |
| `confirmar` seguido del ID | El mismo ID y `confirmar = true` | Qué nota reaparece tras guardar el cambio |

Localiza `tx.begin()`, el bloque `try` y el `finally`. La transacción ya está abierta. Trabaja dentro del `try` en lugar de la línea que imprime `Revisión pendiente`.

### D2 · Minutos 41–50 · Programa una decisión cada vez

1. Recupera la ficha con el ID recibido. El patrón general es `Tipo objeto = em.find(Tipo.class, clave);`. Sustituye el tipo y la clave por los de este ejercicio.
2. Comprueba si la búsqueda devuelve `null`. En ese caso muestra un aviso y sal con `return` antes de llamar a ningún método de la ficha.
3. Imprime la ficha con una etiqueta que identifique el estado anterior. Aprovecha el `toString()` de `Alumno`.
4. Busca en `Alumno.java` el método que cambia la nota. Aplícalo a la ficha recuperada con el valor Java `5.0`. No crees otra ficha ni vuelvas a darla de alta.
5. Imprime la misma ficha con otra etiqueta para distinguir el valor dentro de la transacción.
6. Usa el booleano `confirmar` para decidir entre `commit()`, que guarda, y `rollback()`, que descarta. Repasa las dos filas de D1 antes de escribir las ramas.
7. Conserva el `finally` que comprueba `tx.isActive()`. Debe poder cerrar una operación que quede pendiente, por ejemplo cuando el ID no existe.

### D3 · Minutos 50–53 · Prueba un ID inexistente

```powershell
javac -encoding UTF-8 -cp "lib/*" -d bin src/Alumno.java src/Revision.java
java -cp "bin;lib/*" Revision ensayo 9999
```

Copia el aviso real en D. Si aparece `NullPointerException`, revisa en qué momento compruebas si existe la ficha. Si sigue apareciendo `Revisión pendiente`, revisa el guardado y la compilación.

### D4 · Minutos 53–57 · Ensaya con tu expediente

Ejecuta primero esta línea. Cuando PowerShell se detenga, escribe **solo el número de ID** que anotaste en A y pulsa Intro.

```powershell
$alumno = Read-Host "ID de tu expediente"
```

Comprueba el número y realiza el ensayo.

```powershell
$alumno
java -cp "bin;lib/*" Revision ensayo $alumno
java -cp "bin;lib/*" Revision lista
```

Copia las dos líneas del ensayo y la fila del mismo ID que devuelve `lista`. Rellena la primera fila de la tabla de D. La columna «Dentro del cambio» procede de `ensayo`. La columna «Al reabrir» procede de `lista`, que inicia otro proceso.

> **Detente si al reabrir ha cambiado la nota original.** Conserva la salida, revisa las ramas del booleano y usa la ruta de recuperación del final. Repetir `cargar` no restaura las notas.

### D5 · Minutos 57–60 · Confirma una sola vez

Antes de seguir, comprueba los cuatro puntos.

- [ ] Tengo guardados los informes iniciales de 5 y 6.
- [ ] El ensayo corresponde al alumno asignado por mi apellido.
- [ ] Al reabrir tras el ensayo he recuperado su nota inicial.
- [ ] Sigo en la misma terminal y `$alumno` contiene el ID correcto. Si abrí otra terminal, he repetido la línea de `Read-Host`.

```powershell
java -cp "bin;lib/*" Revision confirmar $alumno
java -cp "bin;lib/*" Revision lista
```

Completa la segunda fila de D y pega las tres líneas relevantes. Comprueba que el ID sigue siendo el mismo, que hay diez fichas y que solo ha cambiado la nota autorizada. Si repites la confirmación, partirás de la nota ya modificada.

## E · Comunica el resultado y entrega

### E1 · Minutos 60–65 · Responde a secretaría

```powershell
java -cp "bin;lib/*" Revision informe 5
```

Pega el informe final en E. Compáralo con el **primer informe de corte 5**. Redacta de tres a cinco líneas con tus propias palabras. Estas preguntas te ayudan a ordenar el mensaje.

1. ¿A quién se debe avisar ahora y con qué criterio?
2. ¿Qué ID revisaste y qué nota viste al reabrir después del ensayo?
3. ¿Qué nota viste al reabrir después de confirmar?
4. ¿Por qué ver un 5 dentro de la transacción era una prueba insuficiente?

Si una prueba falló, conserva la salida real, explica qué esperabas y señala la parte del código que revisarías.

### E2 · Minutos 65–70 · Revisa el ZIP antes de enviarlo

1. En VS Code usa **Archivo → Guardar todo**. Comprueba que la plantilla tiene tu nombre, predicciones, ambas consultas, prueba de ID inexistente, tabla de D, salidas al reabrir e informe final.
2. Abre el Explorador de Windows en la raíz del proyecto. Selecciona la carpeta `src` y, manteniendo **Ctrl**, el archivo `RESPUESTAS.md`.
3. Clic derecho → **Comprimir en archivo ZIP**. Sustituye apellido y nombre en `Apellido_Nombre_T9.zip`. Si Windows oculta las extensiones, evita duplicar `.zip`.
4. Abre el ZIP y comprueba que contiene únicamente `src/Alumno.java`, `src/Revision.java` y `RESPUESTAS.md`. Deja fuera `lib`, `bin`, `datos` y `log`.
5. Entrega el ZIP por el canal indicado en clase y comprueba que el archivo adjunto es el que acabas de revisar.

## Si te bloqueas

| Qué observas | Primera comprobación |
|---|---|
| No encuentra `src/Alumno.java` | Ejecuta `Get-ChildItem -Name`. Abre la terminal en la carpeta que contiene `src`. |
| `package javax.persistence does not exist` | Revisa los tres JAR, la variante y que no estén dentro de `lib/lib`. |
| No encuentra la clase `Revision` | Comprueba `Test-Path bin/Revision.class` y el último resultado de `javac`. |
| El programa muestra una versión anterior | Guarda, recompila y comprueba que estás editando y ejecutando la misma carpeta. |
| Error en el parámetro de la consulta | Compara el nombre en JPQL y en `setParameter`. Los dos puntos solo van dentro de JPQL. |
| El listado cambia y el contador no | Revisa el filtro y el enlace del parámetro en la consulta de recuento. |
| Falta el argumento de `ensayo` | Muestra `$alumno`. Si está vacío, vuelve a ejecutar `Read-Host` como en D4. |

**Recuperación si se guardó una nota por error.** Guarda las evidencias del fallo. Crea una carpeta nueva y copia allí solo `src`, `lib` y `RESPUESTAS.md`. Abre la carpeta nueva en VS Code, corrige el código y repite A2. Comprueba de nuevo el ID, repite los informes y realiza el ensayo antes de confirmar. Conserva la carpeta anterior para poder comparar.

**Para pedir ayuda**, indica el paso, el comando que ejecutaste, lo que esperabas y el primer mensaje de error o la primera diferencia que observaste.

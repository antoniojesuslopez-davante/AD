# Tema 9 · ¿A quién convocamos a recuperación?

**Acceso a Datos · 2.º DAM · Individual · 70 minutos · 10 puntos**

> [!IMPORTANT]
> Lee primero este enunciado completo. Después abre la [guía paso a paso](T9_Guia_paso_a_paso.md) para organizar los 70 minutos y completa [RESPUESTAS.md](RESPUESTAS.md) a medida que avances.
>
> Si te bloqueas, identifica qué se pide, consulta la guía, revisa el código y lee el primer mensaje de error. Se valoran el funcionamiento del programa y tu capacidad para interpretar y justificar los resultados con tus propias pruebas.

## 1. ¿Qué hemos aprendido?

Imagina que escribes `Alumno ana = new Alumno("Ana", 19, 7.5);`. Mientras el programa está abierto puedes consultar su nota. Al cerrarlo pierdes esa variable. ¿Cómo recuperas mañana la ficha de Ana sin volver a crearla?

En la práctica de la academia guardamos objetos en un archivo de **ObjectDB**. A eso lo llamamos **persistencia**. Mañana podemos abrir la base y recuperar la misma ficha por su identificador, aunque el programa arranque de nuevo y la variable original ya no exista.

| Lo que hicimos en clase | Cómo reconocerlo en el proyecto |
|---|---|
| Definir qué información se guarda | `@Entity` identifica la clase persistente. Cada alumno tiene nombre, edad y nota. |
| Distinguir a dos personas que se llaman igual | `@Id` marca la identidad y `@GeneratedValue` permite generar el identificador. |
| Dar de alta y recuperar fichas | Con JPA, el `EntityManager` permite guardar con `persist` y buscar con `find`. |
| Hacer preguntas al conjunto de alumnos | El tema presenta OQL. En Java con JPA usamos **JPQL** para consultar clases y atributos como `a.nota`. |
| Decidir si una modificación se conserva | `begin()` abre la transacción, `commit()` confirma los cambios y `rollback()` los descarta. |

También vimos que los objetos pueden relacionarse, que una subclase puede heredar atributos y que un DAO agrupa las operaciones de acceso a datos. Hoy trabajarás con una sola entidad y con métodos ya separados para cargar, consultar y revisar.

**Ejemplo de lectura.** En esta consulta, la letra `a` representa a cada alumno. El parámetro permite cambiar la edad mínima sin reescribir la consulta.

```java
em.createQuery("SELECT a FROM Alumno a WHERE a.edad >= :min ORDER BY a.edad ASC", Alumno.class)
  .setParameter("min", 20)
  .getResultList().forEach(System.out::println);
```

Antes de seguir, piensa si alguien de exactamente 20 años aparecería. ¿Qué símbolo lo decide?

## 2. El encargo de secretaría

La academia va a enviar avisos de recuperación a quienes tengan **menos de 5**. Justo antes del envío llega una revisión que sube una nota a **5,0**. Secretaría quiere ver primero qué ocurriría sin guardar nada. Después te autorizará a aplicar el cambio. Tu informe final decidirá a quién se avisa.

**Tu expediente** depende de la inicial de tu primer apellido. De A a M revisa a **Hugo**. De N a Z, incluida la Ñ, revisa a **Bruno**. Localiza su ID en tu listado. Solo se modifica esa ficha.

| Paso | Qué debes conseguir | Min | Puntos |
|---|---|---:|---:|
| A | Abrir la base, comprobar la carga y predecir el resultado | 12 | 1,5 |
| B | Obtener la lista ordenada con un límite variable | 15 | 2,5 |
| C | Contar los resultados y probar otro límite | 10 | 1,5 |
| D | Ensayar la revisión y después confirmarla | 23 | 3 |
| E | Verificar el informe, justificar y entregar | 10 | 1,5 |
| **Total** | | **70** | **10** |

## 3. Manos a la obra

### A · Prepara la academia

1. Extrae T9_Alumnado_Completo.zip en una carpeta nueva. En VS Code abre la carpeta que contiene `src`, `lib` y este README. Usa un JDK instalado. Las bibliotecas ya están incluidas. Deja la base de clase en su carpeta original.
2. Comprueba que en `lib` están `objectdb-2.9.6.jar`, `javax.persistence-api-2.2.jar` y `javax.transaction-api-1.3.jar`. Utiliza los imports javax que vienen en el proyecto.
3. En la terminal PowerShell de esa carpeta ejecuta las líneas de una en una.

```powershell
New-Item -ItemType Directory -Force bin, datos | Out-Null
javac -encoding UTF-8 -cp "lib/*" -d bin src/Alumno.java src/Revision.java
java -cp "bin;lib/*" Revision cargar
java -cp "bin;lib/*" Revision cargar
java -cp "bin;lib/*" Revision lista
```

Abre `RESPUESTAS.md`. Anota qué ocurrió en la segunda carga y qué parte de `cargar` lo explica. Apunta el ID y la nota de tu expediente. **Antes de programar**, predice los nombres que saldrán con el corte 5, de mayor a menor nota.

> Trabaja solo en los comentarios B, C y D de `src/Revision.java`. Guarda y repite la línea de `javac` tras cada cambio. Si falla la compilación, corrige el primer error antes de ejecutar. Cada comando `java` abre de nuevo `datos/revision.odb`.

### B · ¿Quién recibe aviso?

Modifica `informe`. Ahora muestra a todo el grupo. Haz que JPQL devuelva solo las fichas cuya nota sea **estrictamente inferior** al argumento `corte`. Ordena por nota de mayor a menor y, en caso de empate, por nombre de A a Z. Usa un parámetro con nombre y enlázalo con `setParameter`.

```powershell
java -cp "bin;lib/*" Revision informe 5
```

Compara la salida con tu predicción. Explica qué ocurre con Celia. De momento puedes ignorar el contador provisional de −1.

<details>
<summary>Pista si te atascas con la consulta</summary>

Adapta el ejemplo de edad del principio. Tras ORDER BY puedes separar dos criterios con una coma. DESC indica orden descendente. El nombre del parámetro lleva dos puntos en JPQL y se escribe sin ellos en setParameter.

</details>

### C · ¿Cuántos avisos hay?

Sustituye el −1 por el resultado de otra consulta JPQL con `COUNT(a)` y el mismo filtro. Busca en `cargar` cómo se obtiene un único número. No cuentes a mano ni con el tamaño de la lista.

```powershell
java -cp "bin;lib/*" Revision informe 5
java -cp "bin;lib/*" Revision informe 6
```

Guarda ambas salidas antes de modificar notas. Explica quién entra al subir el límite y por qué Fabio queda dentro o fuera. El corte 6 es solo una prueba del filtro.

### D · Prueba primero, guarda después

Completa `revisar`. El programa ya abre la transacción y convierte el modo elegido en un booleano llamado `confirmar`.

1. Busca por el ID recibido. Si no existe, muestra un aviso y sal del método. El bloque `finally` deshará una transacción que siga activa.
2. Muestra la ficha antes del cambio. Usa el setter para poner un 5,0 y vuelve a mostrarla dentro de la transacción. En Java escribe `5.0`.
3. Si `confirmar` vale `false`, deshaz el cambio. Si vale `true`, guárdalo. No crees un segundo alumno.
4. Anota qué esperas leer al reabrir tras cada modo. Compila. Prueba primero con un ID inexistente y luego introduce tu ID real cuando PowerShell lo pida.

```powershell
java -cp "bin;lib/*" Revision ensayo 9999
$alumno = Read-Host "ID de tu expediente"
java -cp "bin;lib/*" Revision ensayo $alumno
java -cp "bin;lib/*" Revision lista
```

**Punto de control.** Guarda la línea de tu alumno al reabrir. Si la nota inicial ha cambiado, revisa tu decisión antes de continuar. Para repetir desde cero usa una carpeta nueva con los mismos fuentes y bibliotecas, crea bin y datos y repite A.

```powershell
java -cp "bin;lib/*" Revision confirmar $alumno
java -cp "bin;lib/*" Revision lista
java -cp "bin;lib/*" Revision informe 5
```

<details>
<summary>Pista para recuperar una ficha</summary>

Usa el patrón `Tipo objeto = em.find(Tipo.class, clave);`. Comprueba si devuelve `null` antes de usar el objeto. Mira en Alumno.java qué método cambia la nota. Conserva el bloque finally.

</details>

### E · Cierra la incidencia

En `RESPUESTAS.md` pega las líneas relevantes de consola y redacta un mensaje breve a secretaría. Indica quién recibe el aviso y explica por qué ver un 5 dentro de la transacción no demuestra que haya quedado guardado. Cita el ID y las notas que observaste al reabrir.

**Entrega** un ZIP llamado `Apellido_Nombre_T9.zip` con `src/Alumno.java`, `src/Revision.java` y `RESPUESTAS.md`. Deja fuera lib, bin, log y datos. Si una prueba falla, conserva la salida real e indica qué revisarías.

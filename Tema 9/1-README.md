# Práctica de Java con ObjectDB 2.9.6

**Acceso a Datos · DAM · 3 horas de trabajo, con 1 hora de ampliación**

Vas a desarrollar una aplicación de consola para gestionar el alumnado de una academia. Empezarás guardando objetos Java, continuarás consultándolos y terminarás integrando las operaciones en un menú. Usa la misma base de datos a lo largo de los bloques.

En el tema se estudia OQL como lenguaje de consulta sobre objetos. En esta práctica escribirás las consultas en **JPQL** y las ejecutarás desde Java mediante JPA con ObjectDB.

## Preparación

- Abre en VS Code la carpeta del proyecto Java. Comprueba que tienes un JDK configurado y las extensiones de Java.
- Añade el JAR de ObjectDB 2.9.6 a las bibliotecas referenciadas del proyecto. Si lo gestionas manualmente, puedes guardarlo en `lib/` con el nombre que tenga en tu equipo, por ejemplo, `objectdb-2.9.6.jar` u `objectdb.jar`.
- Si falla el import de persistencia, comprueba primero que abriste la carpeta del proyecto y que el JAR está en las dependencias de compilación y ejecución. Usa el paquete que proporciona tu distribución (`javax.persistence` o `jakarta.persistence`) de forma coherente en todo el proyecto.
- Usa una ruta relativa para la base, por ejemplo, `datos/academia.odb`, y ejecuta el programa desde la raíz del proyecto. Crea antes la carpeta `datos/`.

| Bloque | Ejercicios | Tiempo |
| --- | --- | ---: |
| Persistencia de objetos | 1–4 | 30 min |
| Consultas | 5–10 | 40 min |
| Identidad y transacciones | 11–14 | 35 min |
| Relaciones y herencia | 15–18 | 35 min |
| Acceso a datos con DAO | 19–20 | 20 min |
| Aplicación de consola | 21 | 20 min |
| Ampliación | 22–26 | 60 min |

## Bloque 1. Persistencia de objetos

1. **Crea la entidad `Alumno`.** Incluye un identificador generado, nombre, edad y nota. Añade el constructor sin argumentos que requiere JPA y un constructor para dar de alta a un alumno. Prepara una forma legible de mostrar el objeto por consola.
2. **Abre la base.** Inicializa la factoría y un gestor de persistencia. Cierra ambos al terminar la ejecución.
3. **Inserta diez alumnos ficticios** en una transacción. Incluye edades por debajo de 20, exactamente 20 y por encima de 20. Incluye también dos notas iguales y al menos una nota inferior a 5 y otra exactamente igual a 5. Guarda estos datos de prueba para poder reproducir los resultados.
4. **Comprueba la persistencia.** Cierra el programa y vuelve a ejecutarlo en modo consulta, sin lanzar la carga inicial. Verifica que recuperas los diez alumnos sin duplicarlos.

## Bloque 2. Consultas JPQL

Guarda cada consulta en un método o identifica claramente su resultado en la salida de consola. En las consultas tipadas, indica el tipo que devuelve cada fila.

5. **Recupera todos los objetos `Alumno`.** Muestra sus identificadores, nombres, edades y notas.
6. **Proyecta un atributo.** Ejecuta `SELECT a.edad FROM Alumno a`. Muestra las edades e indica qué tipo de dato devuelve cada fila. Después, recupera nombre y edad juntos e indica cómo lees los dos valores de cada fila.
7. **Filtra por edad.** Ejecuta `SELECT a FROM Alumno a WHERE a.edad > 20`. Comprueba qué sucede con quien tiene exactamente 20 años. Sustituye después el 20 por un parámetro y prueba dos valores.
8. **Combina condiciones.** Localiza a los alumnos mayores de 20 años que hayan aprobado. Incluye la nota 5 como aprobado y comprueba el resultado con tus datos.
9. **Ordena los resultados.** Lista el alumnado de mayor a menor nota. En caso de empate, ordena por nombre y, si el nombre también coincide, por identificador.
10. **Calcula estadísticas.** Obtén el total de alumnos y la nota media, mínima y máxima. Contrasta al menos dos resultados con tus datos iniciales.

## Bloque 3. Identidad y transacciones

11. **Busca por identificador.** Recupera un alumno con `find` usando su ID. Prueba también con un ID inexistente y muestra un mensaje comprensible.
12. **Modifica un alumno.** Cambia su nota dentro de una transacción, confirma el cambio y verifica el nuevo valor al reabrir la base.
13. **Elimina un alumno.** Identifícalo por su ID y elimina el objeto en una transacción. Comprueba después que la búsqueda por ese ID no devuelve ningún alumno.
14. **Prueba un rollback.** Cambia la nota de un alumno y revierte la transacción. Abre un gestor de persistencia nuevo y comprueba que la nota guardada sigue siendo la anterior.

## Bloque 4. Relaciones y herencia

15. **Crea la entidad `Curso`.** Incluye un ID generado y un nombre. Guarda dos cursos distintos.
16. **Asocia alumnos y cursos.** Representa que un curso puede tener varios alumnos y que cada alumno tiene como máximo un curso. Reparte varios alumnos entre los dos cursos y deja uno sin asignar para las comprobaciones.
17. **Consulta la relación.** Busca a los alumnos de un curso por su nombre usando un parámetro y navegando desde `Alumno` a su `Curso`. Ejecuta la consulta con los dos cursos y comprueba qué sucede con el alumno sin curso.
18. **Añade herencia.** Crea la entidad `AlumnoBecado` como subclase de `Alumno` con un atributo para el importe de la beca. Guarda un alumno becado y compara las salidas al consultar `Alumno` y `AlumnoBecado`.

## Bloque 5. Acceso a datos con DAO

19. **Define la interfaz `AlumnoDAO`.** Declara operaciones para dar de alta, buscar por ID, listar, filtrar por edad mínima, actualizar una nota y eliminar por ID. Documenta si la edad mínima se incluye en el resultado.
20. **Implementa el DAO con ObjectDB.** Lleva las consultas y operaciones de escritura a la implementación. Gestiona las transacciones en las escrituras y comprueba que se revierten si la operación falla. Prueba una lectura y una escritura usando la interfaz.

## Bloque 6. Reto final

21. **Construye una aplicación de consola.** El menú debe permitir dar de alta, listar, buscar, filtrar por edad, cambiar una nota, eliminar y salir. El menú recoge datos y llama al DAO. Valida las entradas para que una opción inválida o un ID inexistente no cierren el programa. Antes de terminar, ejecuta esta secuencia de prueba:

   1. Da de alta a un alumno ficticio y anota el ID que se le asigna.
   2. Búscalo por ID, cambia su nota y comprueba el nuevo valor.
   3. Cierra el programa, vuelve a abrirlo y verifica que se conserva la modificación.
   4. Elimina el alumno y verifica que ya no aparece al buscarlo.

## Ampliación

22. **Colecciones (15 min).** Añade al modelo una colección de alumnos en `Curso`. Configura la relación inversa de la asociación y comprueba que mover un alumno de un curso a otro se refleja al volver a cargar ambos cursos.
23. **Composición (15 min).** Crea un objeto de valor `Direccion` integrado en `Alumno`. Guarda una dirección ficticia y consulta a los alumnos por localidad.
24. **Agrupaciones (10 min).** Calcula el número de alumnos y la nota media por curso. Indica qué ocurre con los alumnos sin curso y con los cursos sin alumnos en tu consulta.
25. **Copia y recuperación (10 min).** Cierra la aplicación, copia el archivo de la base y abre la copia desde una ruta diferente. Verifica que conserva el recuento y una nota conocida. Realiza las comprobaciones sin sobrescribir tu base de trabajo.
26. **Diagnóstico de errores (10 min).** En una prueba controlada, escribe mal el nombre de un atributo en una consulta y ejecuta una escritura sin iniciar transacción. Para cada caso, anota el mensaje obtenido, explica la causa, corrige el código y vuelve a ejecutarlo.

## Entrega

Entrega el código fuente del proyecto y un archivo `EVIDENCIAS.md` con:

- La versión de Java utilizada, cómo añadir el JAR y cómo ejecutar el proyecto y cargar los datos de prueba.
- Las consultas de los ejercicios 6, 7 y 17, con una salida de ejemplo de cada una.
- La nota antes del intento de cambio y después del rollback.
- La salida de consola que demuestra que el cambio de nota se conserva tras reiniciar y que la eliminación funciona.
- Los ejercicios de ampliación que hayas completado, si los has hecho.

Usa datos ficticios. El proyecto debe poder probarse a partir del código y de las instrucciones de carga. Deja fuera del repositorio la base generada y los archivos compilados.

# **Sesión práctica: bases de datos orientadas a objetos con Java y ObjectDB**

**Asignatura:** Acceso a Datos – 2.º DAM\
**Unidad:** Tema 9. Bases de datos orientadas a objetos\
**Duración:** 3 horas y 30 minutos, ampliables a 4 horas\
**Dificultad:** progresiva, de 3/10 a 8/10\
**Metodología:** ejercicios guiados, ejercicios autónomos y reto final.





## **1. Consideración importante sobre OQL y ObjectDB**

El temario explica el lenguaje OQL (*Object Query Language*). Sin embargo, ObjectDB trabaja con las interfaces JPA y JDO, utilizando principalmente JPQL y JDOQL.

Para esta sesión utilizaremos **JPQL como implementación práctica de los conceptos estudiados en OQL**, ya que permite consultar objetos, sus atributos, relaciones y colecciones.

| Operación             | OQL del temario                    | JPQL en ObjectDB                |
| --------------------- | ---------------------------------- | ------------------------------- |
| Obtener objetos       | `Alumno`                           | `SELECT a FROM Alumno a`        |
| Obtener nombres       | `SELECT a.nombre FROM a in Alumno` | `SELECT a.nombre FROM Alumno a` |
| Filtrar objetos       | `WHERE a.edad > 18`                | `WHERE a.edad > 18`             |
| Navegar entre objetos | `a.curso.nombre`                   | `a.curso.nombre`                |
| Obtener una subclase  | `Profesor`                         | `SELECT p FROM Profesor p`      |



## **2. Planificación temporal**

00:00 – 00:20

20 min

**Preparación del entorno**

Configuración de Java, ObjectDB y VS Code.

00:20 – 00:50

30 min

**Bloque 1. Persistencia**

Ejercicios 1 a 4.

00:50 – 01:30

40 min

**Bloque 2. Consultas de objetos**

Ejercicios 5 a 10.

01:30 – 01:40

10 min

**Descanso**

01:40 – 02:15

35 min

**Bloque 3. Modificación y transacciones**

Ejercicios 11 a 14.

02:15 – 02:50

35 min

**Bloque 4. Relaciones y herencia**

Ejercicios 15 a 18.

02:50 – 03:10

20 min

**Bloque 5. Capa DAO**

Ejercicios 19 y 20.

03:10 – 03:30

20 min

**Reto final autónomo**

Ejercicio 21.



## **3. Preparación del entorno de trabajo**

### **Herramientas necesarias**

- Java JDK 21.
- Visual Studio Code.
- Extensión "Extension Pack for Java."
- ObjectDB 2.9.6.
- ObjectDB Explorer, incluido en el paquete de descarga.

Utilizaremos ObjectDB en modo embebido, por lo que no necesitaremos instalar un servidor ni utilizar Docker.

ObjectDB 2.9.6 dispone de dos variantes: `javax.persistence` y `jakarta.persistence`. Para simplificar la práctica utilizaremos la primera, con el archivo `objectdb.jar`.&#x20;





**Documentación oficial:**

- [Descarga de ObjectDB](https://www.objectdb.com/download?utm_source=chatgpt.com)
- [Manual de ObjectDB](https://www.objectdb.com/java/jpa?utm_source=chatgpt.com)
- [Manual de ObjectDB Explorer](https://www.objectdb.com/java/jpa/tool/explorer?utm_source=chatgpt.com)

### **3.1. Crear el proyecto**

Desde Visual Studio Code, pulsamos `Ctrl + Shift + P` y seleccionamos:

```
Java: Create Java Project
No build tools
```

Nombre del proyecto:

```
AcademiaObjectDB
```

La estructura final del proyecto será la siguiente:

&#x20;**AcademiaObjectDB**

.vscode

settings.json

lib

objectdb.jar

data

academia.odb (se generará automáticamente)

src

Alumno.java

Curso.java

AlumnoBecado.java

Matricula.java

Conexion.java

AlumnoDAO.java

AlumnoDAOImpl.java

Main.java

No es necesario crear todas las clases inicialmente. Se irán incorporando conforme avancemos.

Copiaremos el archivo `objectdb.jar` de la distribución de ObjectDB a la carpeta `lib`.

En `.vscode/settings.json`:

```
{
    "java.project.sourcePaths": ["src"],
    "java.project.outputPath": "bin",
    "java.project.referencedLibraries": [
        "lib/**/*.jar"
    ]
}
```

## **4. Caso práctico conductor: gestión de una academia tecnológica**

Una academia especializada en informática necesita desarrollar una aplicación para gestionar sus alumnos, cursos y matrículas.

La empresa ha decidido utilizar una base de datos orientada a objetos para almacenar directamente los objetos creados en Java.

Durante la sesión, los alumnos asumirán el papel de desarrolladores de esta aplicación.

Modelo conceptual que se irá construyendo durante la sesión.

# **BLOQUE 1. Creación y persistencia de objetos**

**Duración: 30 minutos | Dificultad: 3/10**

## **Ejercicio 1. Crear una clase persistente**

Crear la clase `Alumno.java`.

```
import javax.persistence.*;

@Entity
public class Alumno {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;
    private int edad;
    private double nota;

    public Alumno() {
    }

    public Alumno(String nombre, int edad, double nota) {
        this.nombre = nombre;
        this.edad = edad;
        this.nota = nota;
    }

    public Long getId() {
        return id;
    }

    public String getNombre() {
        return nombre;
    }

    public int getEdad() {
        return edad;
    }

    public double getNota() {
        return nota;
    }

    public void setNota(double nota) {
        this.nota = nota;
    }

    @Override
    public String toString() {
        return id + " - " + nombre
            + " - Edad: " + edad
            + " - Nota: " + nota;
    }
}
```

### **Conceptos**

| Elemento           | Función                                 |
| ------------------ | --------------------------------------- |
| `@Entity`          | Declara una clase persistente           |
| `@Id`              | Identifica de forma única el objeto     |
| `@GeneratedValue`  | Genera automáticamente el identificador |
| Constructor vacío  | Permite la instanciación por JPA        |
| Atributos privados | Encapsulación                           |
| `toString()`       | Representación textual del objeto       |



## **Ejercicio 2. Crear la conexión con ObjectDB**

Crear el archivo `Conexion.java`.

```
import javax.persistence.*;

public class Conexion {

    private static EntityManagerFactory emf =
        Persistence.createEntityManagerFactory(
            "data/academia.odb"
        );

    public static EntityManager conectar() {
        return emf.createEntityManager();
    }

    public static void cerrar() {
        emf.close();
    }
}
```

A continuación, crear `Main.java`.

```
import javax.persistence.*;

public class Main {

    public static void main(String[] args) {

        EntityManager em = Conexion.conectar();

        System.out.println("Conexion establecida");

        em.close();
        Conexion.cerrar();
    }
}
```

**Resultado esperado:** se establece la conexión y se genera el archivo de base de datos al utilizarla.

## **Ejercicio 3. Insertar los primeros objetos**

Modificar `Main.java` incorporando el siguiente código después de establecer la conexión y antes de cerrarla.

```
em.getTransaction().begin();

Alumno a1 = new Alumno("Ana", 19, 8.5);
Alumno a2 = new Alumno("Luis", 21, 6.2);
Alumno a3 = new Alumno("Marta", 20, 9.1);

em.persist(a1);
em.persist(a2);
em.persist(a3);

em.getTransaction().commit();

System.out.println("Alumnos almacenados");
```

Después, los alumnos deberán incorporar los siguientes registros.

| Nombre | Edad | Nota |
| ------ | ---- | ---- |
| Ana    | 19   | 8,5  |
| Luis   | 21   | 6,2  |
| Marta  | 20   | 9,1  |
| Pedro  | 18   | 4,5  |
| Laura  | 22   | 7,8  |
| Carlos | 24   | 3,9  |
| Elena  | 19   | 9,5  |
| David  | 20   | 5,0  |
| Sofia  | 23   | 8,2  |
| Miguel | 18   | 6,7  |

**Resultado esperado:** diez objetos persistentes.

Es importante ejecutar el código de inserción una sola vez. Si se ejecuta repetidamente, se crearán objetos adicionales.

## **Ejercicio 4. Comprobar la persistencia con ObjectDB Explorer**

[JPA Tutorial - Step by Step Quick Start](https://images.openai.com/static-rsc-4/aS4wArR2DsRStNq0MbHoTr3MoEGzHsBTBoadsQUZq2YQI1lvhXAbnLjo5NAbJGC1PMYC_Vgdi03niQnPF5QnxA5qjFxEAl8Ux9KIONqHapxkZcMGv0U5QdihI3caCfsOjUFGDdrhy7GlKXYHFxMf4kIXOh5vFc4n6AvzAWP2bjU?purpose=inline)

Abrir ObjectDB Explorer y cargar el archivo `academia.odb`.

Inspeccionar visualmente los objetos almacenados, sus atributos y sus identificadores.

Desde la carpeta `bin` de ObjectDB:

```
java -jar explorer.jar
```

También es posible utilizar `explorer.exe` en Windows.&#x20;





Tareas:

- Cerrar la aplicación Java.
- Abrir la base de datos con Explorer.
- Localizar la clase `Alumno`.
- Comprobar los diez objetos almacenados.
- Anotar el identificador de tres alumnos.
- Cerrar y volver a abrir la base de datos.

**Objetivo:** comprender que los objetos siguen existiendo aunque la aplicación Java haya finalizado.

# **BLOQUE 2. Lenguaje de consultas de objetos**

**Duración: 40 minutos | Dificultad: 4-6/10**

Este será uno de los bloques más importantes de la sesión. Primero ejecutaremos las consultas en ObjectDB Explorer y posteriormente desde Java.

## **Ejercicio 5. Recuperar todos los objetos**

Consulta:

```
SELECT a FROM Alumno a
```

Desde Java:

```
import java.util.List;
```

```
List<Alumno> alumnos = em.createQuery(
    "SELECT a FROM Alumno a",
    Alumno.class
).getResultList();

for (Alumno alumno : alumnos) {
    System.out.println(alumno);
}
```

**Resultado esperado:** los diez objetos completos.

## **Ejercicio 6. Recuperar atributos concretos**

Mostrar únicamente los nombres de los alumnos.

```
SELECT a.nombre FROM Alumno a
```

Desde Java:

```
List<String> nombres = em.createQuery(
    "SELECT a.nombre FROM Alumno a",
    String.class
).getResultList();

for (String nombre : nombres) {
    System.out.println(nombre);
}
```

Ejercicios adicionales:

- Mostrar únicamente las edades.
- Mostrar únicamente las notas.
- Mostrar conjuntamente el nombre y la nota.

Soluciones:

```
SELECT a.edad FROM Alumno a
```

```
SELECT a.nota FROM Alumno a
```

```
SELECT a.nombre, a.nota FROM Alumno a
```

La última consulta devuelve varias columnas de valores por resultado, por lo que desde Java se puede recoger mediante `List<Object[]>`.

## **Ejercicio 7. Filtrar objetos**

Los alumnos deberán resolver las siguientes consultas.

| Enunciado                     | Resultado esperado |
| ----------------------------- | ------------------ |
| Alumnos mayores de 20 años    | 4 alumnos          |
| Alumnos aprobados             | 8 alumnos          |
| Alumnos suspensos             | 2 alumnos          |
| Alumnos con nota superior a 8 | 4 alumnos          |
| Alumnos de 18 años            | 2 alumnos          |
| Alumnos con nota igual a 5    | David              |

### **Solucionario**

```
SELECT a FROM Alumno a WHERE a.edad > 20
```

```
SELECT a FROM Alumno a WHERE a.nota >= 5
```

```
SELECT a FROM Alumno a WHERE a.nota < 5
```

```
SELECT a FROM Alumno a WHERE a.nota > 8
```

```
SELECT a FROM Alumno a WHERE a.edad = 18
```

```
SELECT a FROM Alumno a WHERE a.nota = 5
```

## **Ejercicio 8. Consultas con condiciones múltiples**

Realizar consultas utilizando `AND`, `OR`, `BETWEEN` y `LIKE`.

| Enunciado                              | Resultado esperado    |
| -------------------------------------- | --------------------- |
| Menores de 21 años y nota superior a 8 | Ana, Marta y Elena    |
| Mayores de 22 años o suspensos         | Pedro, Carlos y Sofia |
| Notas entre 6 y 8                      | Luis, Laura y Miguel  |
| Nombres que comiencen por M            | Marta y Miguel        |

Soluciones:

```
SELECT a FROM Alumno a
WHERE a.edad < 21 AND a.nota > 8
```

```
SELECT a FROM Alumno a
WHERE a.edad > 22 OR a.nota < 5
```

```
SELECT a FROM Alumno a
WHERE a.nota BETWEEN 6 AND 8
```

```
SELECT a FROM Alumno a
WHERE a.nombre LIKE 'M%'
```

## **Ejercicio 9. Ordenación de objetos**

El director de la academia quiere generar una clasificación académica.



- Alumnos ordenados alfabéticamente.
- Alumnos ordenados de menor a mayor edad.
- Alumnos ordenados de mayor a menor nota.
- Los tres mejores alumnos.

Soluciones:

```
SELECT a FROM Alumno a ORDER BY a.nombre ASC
```

```
SELECT a FROM Alumno a ORDER BY a.edad ASC
```

```
SELECT a FROM Alumno a ORDER BY a.nota DESC
```

Para obtener los tres mejores desde Java:

```
List<Alumno> mejores = em.createQuery(
    "SELECT a FROM Alumno a ORDER BY a.nota DESC",
    Alumno.class
).setMaxResults(3).getResultList();

mejores.forEach(System.out::println);
```

### **Clasificación académica inicial**

Elena

9.5

Marta

9.1

Ana

8.5

Sofia

8.2

Laura

7.8

Miguel

6.7

Luis

6.2

David

5.0

Pedro

4.5

Carlos

3.9

● Aprobado● Suspenso

## **Ejercicio 10. Consultas estadísticas**

El departamento académico solicita un informe estadístico.

| Información solicitada | Consulta                                          | Resultado |
| ---------------------- | ------------------------------------------------- | --------- |
| Total de alumnos       | `SELECT COUNT(a) FROM Alumno a`                   | 10        |
| Nota media             | `SELECT AVG(a.nota) FROM Alumno a`                | 6,94      |
| Nota máxima            | `SELECT MAX(a.nota) FROM Alumno a`                | 9,5       |
| Nota mínima            | `SELECT MIN(a.nota) FROM Alumno a`                | 3,9       |
| Total de aprobados     | `SELECT COUNT(a) FROM Alumno a WHERE a.nota >= 5` | 8         |

Ejemplo desde Java:

```
Double media = em.createQuery(
    "SELECT AVG(a.nota) FROM Alumno a",
    Double.class
).getSingleResult();

System.out.println("Nota media: " + media);
```

**Ampliación:** calcular desde Java el porcentaje de aprobados.

Resultado esperado: 80 %.

# **BLOQUE 3. Modificación, eliminación y transacciones**

**Duración: 35 minutos | Dificultad: 5-6/10**

En este bloque reforzaremos una de las ideas del temario: modificar el estado de los objetos mediante sus métodos.

## **Ejercicio 11. Recuperar un objeto por su identidad**

Utilizar uno de los identificadores obtenidos en ObjectDB Explorer.

```
Alumno alumno = em.find(Alumno.class, 1L);

if (alumno != null) {
    System.out.println(alumno);
} else {
    System.out.println("Alumno no encontrado");
}
```

El identificador `1L` es orientativo y deberá sustituirse por uno que exista realmente.

Los alumnos deberán probar también con un identificador inexistente.

## **Ejercicio 12. Modificar un objeto persistente**

Pedro ha realizado una recuperación y su nota pasa de 4,5 a 6,0.

```
em.getTransaction().begin();

Alumno alumno = em.createQuery(
    "SELECT a FROM Alumno a WHERE a.nombre = :nombre",
    Alumno.class
).setParameter("nombre", "Pedro")
 .getSingleResult();

alumno.setNota(6.0);

em.getTransaction().commit();
```

Comprobar el resultado desde ObjectDB Explorer.

**Concepto importante:** no necesitamos ejecutar una sentencia SQL `UPDATE`. Hemos modificado directamente el estado del objeto gestionado por JPA.

## **Ejercicio 13. Eliminar un objeto**

La academia quiere eliminar el registro de Carlos.

```
em.getTransaction().begin();

Alumno alumno = em.createQuery(
    "SELECT a FROM Alumno a WHERE a.nombre = :nombre",
    Alumno.class
).setParameter("nombre", "Carlos")
 .getSingleResult();

em.remove(alumno);

em.getTransaction().commit();
```

Comprobar posteriormente el número de objetos almacenados.

**Resultado esperado:** nueve alumnos.

## **Ejercicio 14. Cancelar una transacción**

Simularemos un error administrativo. Un trabajador modifica accidentalmente la nota de Ana.

```
em.getTransaction().begin();

Alumno alumno = em.createQuery(
    "SELECT a FROM Alumno a WHERE a.nombre = 'Ana'",
    Alumno.class
).getSingleResult();

alumno.setNota(0);

em.getTransaction().rollback();

em.clear();
```

Después, volver a consultar el objeto.

**Resultado esperado:** Ana continúa teniendo un 8,5.

Preguntas para debatir: ¿Qué ocurriría si utilizáramos `commit()`? ¿Por qué es importante disponer de transacciones en una aplicación bancaria?

# **BLOQUE 4. Relaciones entre objetos y herencia**

**Duración: 35 minutos | Dificultad: 6-7/10**

Este bloque está directamente relacionado con las consultas navegacionales, la asociación y la especialización que aparecen en las páginas 7, 8 y 12 del temario.

## **Ejercicio 15. Crear una segunda entidad**

Crear `Curso.java`.

```
import javax.persistence.*;

@Entity
public class Curso {

    @Id
    @GeneratedValue
    private Long id;

    private String nombre;
    private int horas;

    public Curso() {
    }

    public Curso(String nombre, int horas) {
        this.nombre = nombre;
        this.horas = horas;
    }

    public String getNombre() {
        return nombre;
    }

    public int getHoras() {
        return horas;
    }

    @Override
    public String toString() {
        return nombre + " - " + horas + " horas";
    }
}
```

Crear los siguientes objetos:

| Curso          | Horas |
| -------------- | ----- |
| Java           | 120   |
| Python         | 90    |
| Ciberseguridad | 150   |
| Bases de datos | 100   |

Código de inserción:

```
em.getTransaction().begin();

em.persist(new Curso("Java", 120));
em.persist(new Curso("Python", 90));
em.persist(new Curso("Ciberseguridad", 150));
em.persist(new Curso("Bases de datos", 100));

em.getTransaction().commit();
```

## **Ejercicio 16. Asociar alumnos con cursos**

Añadir a la clase `Alumno` los siguientes elementos:

```
@ManyToOne
private Curso curso;

public void setCurso(Curso curso) {
    this.curso = curso;
}

public Curso getCurso() {
    return curso;
}
```

Asignar los cursos según esta distribución.

| Alumno | Curso          |
| ------ | -------------- |
| Ana    | Java           |
| Luis   | Python         |
| Marta  | Ciberseguridad |
| Pedro  | Java           |
| Laura  | Bases de datos |
| Elena  | Ciberseguridad |
| David  | Python         |
| Sofia  | Java           |
| Miguel | Bases de datos |

Ejemplo de asignación:

```
em.getTransaction().begin();

Alumno alumno = em.createQuery(
    "SELECT a FROM Alumno a WHERE a.nombre = 'Ana'",
    Alumno.class
).getSingleResult();

Curso curso = em.createQuery(
    "SELECT c FROM Curso c WHERE c.nombre = 'Java'",
    Curso.class
).getSingleResult();

alumno.setCurso(curso);

em.getTransaction().commit();
```

Los alumnos deberán automatizar el resto de asignaciones mediante un método Java.

## **Ejercicio 17. Consultas navegacionales**

Aquí se trabaja especialmente el acceso a atributos mediante puntos, tal y como se explica en el PDF.

Resolver las siguientes consultas:

| Enunciado                                       | Resultado esperado |
| ----------------------------------------------- | ------------------ |
| Alumnos matriculados en Java                    | 3                  |
| Alumnos de cursos superiores a 100 horas        | 5                  |
| Alumnos de Ciberseguridad con nota superior a 9 | 2                  |
| Alumnos de Java con nota superior a 8           | 2                  |
| Nombre del curso de Ana                         | Java               |

Soluciones:

```
SELECT a FROM Alumno a
WHERE a.curso.nombre = 'Java'
```

```
SELECT a FROM Alumno a
WHERE a.curso.horas > 100
```

```
SELECT a FROM Alumno a
WHERE a.curso.nombre = 'Ciberseguridad'
AND a.nota > 9
```

```
SELECT a FROM Alumno a
WHERE a.curso.nombre = 'Java'
AND a.nota > 8
```

```
SELECT a.curso.nombre FROM Alumno a
WHERE a.nombre = 'Ana'
```

**Ampliación:** obtener todos los alumnos cuyo curso tenga más de 100 horas y cuya nota sea superior a 8.

## **Ejercicio 18. Herencia de objetos persistentes**

La academia también dispone de alumnos becados.

Crear `AlumnoBecado.java`.

```
import javax.persistence.*;

@Entity
public class AlumnoBecado extends Alumno {

    private double importeBeca;

    public AlumnoBecado() {
    }

    public AlumnoBecado(String nombre, int edad,
                        double nota, double importeBeca) {

        super(nombre, edad, nota);
        this.importeBeca = importeBeca;
    }

    public double getImporteBeca() {
        return importeBeca;
    }
}
```

Insertar tres nuevos alumnos.

```
em.getTransaction().begin();

em.persist(new AlumnoBecado("Jorge", 20, 8.8, 500));
em.persist(new AlumnoBecado("Sara", 19, 9.2, 750));
em.persist(new AlumnoBecado("Pablo", 21, 6.5, 300));

em.getTransaction().commit();
```

Consultas a resolver:

```
SELECT a FROM AlumnoBecado a
```

```
SELECT a FROM AlumnoBecado a
WHERE a.importeBeca > 400
```

```
SELECT SUM(a.importeBeca) FROM AlumnoBecado a
```

```
SELECT a FROM Alumno a
```

Resultados esperados:

| Consulta                 | Resultado    |
| ------------------------ | ------------ |
| Todos los becados        | 3 alumnos    |
| Becas superiores a 400 € | Jorge y Sara |
| Importe total de becas   | 1.550 €      |
| Todos los alumnos        | 12 alumnos   |

La última consulta permite explicar el **polimorfismo**, puesto que también recupera los objetos pertenecientes a la subclase `AlumnoBecado`.

# **BLOQUE 5. Diseño de una API de acceso a datos (DAO)**

**Duración: 20 minutos | Dificultad: 7/10**

El apartado 9 del temario propone diseñar una interfaz en la capa DAO. Vamos a trasladar este concepto a una aplicación Java sencilla, sin necesidad de implementar todavía una API REST.

## **Ejercicio 19. Diseñar la interfaz**

Crear `AlumnoDAO.java`.

```
import java.util.List;

public interface AlumnoDAO {

    void insertar(Alumno alumno);

    Alumno buscarPorId(Long id);

    List<Alumno> listarTodos();

    List<Alumno> listarAprobados();

    void actualizarNota(Long id, double nota);

    void eliminar(Long id);
}
```

Explicar que esta interfaz establece las operaciones que ofrecerá nuestra capa de acceso a datos.

## **Ejercicio 20. Implementar la interfaz**

Crear `AlumnoDAOImpl.java`.

```
import javax.persistence.*;
import java.util.List;

public class AlumnoDAOImpl implements AlumnoDAO {

    private EntityManager em;

    public AlumnoDAOImpl(EntityManager em) {
        this.em = em;
    }

    @Override
    public void insertar(Alumno alumno) {
        em.getTransaction().begin();
        em.persist(alumno);
        em.getTransaction().commit();
    }

    @Override
    public Alumno buscarPorId(Long id) {
        return em.find(Alumno.class, id);
    }

    @Override
    public List<Alumno> listarTodos() {
        return em.createQuery(
            "SELECT a FROM Alumno a",
            Alumno.class
        ).getResultList();
    }

    @Override
    public List<Alumno> listarAprobados() {
        return em.createQuery(
            "SELECT a FROM Alumno a WHERE a.nota >= 5",
            Alumno.class
        ).getResultList();
    }

    @Override
    public void actualizarNota(Long id, double nota) {

        em.getTransaction().begin();

        Alumno alumno = em.find(Alumno.class, id);

        if (alumno != null) {
            alumno.setNota(nota);
        }

        em.getTransaction().commit();
    }

    @Override
    public void eliminar(Long id) {

        em.getTransaction().begin();

        Alumno alumno = em.find(Alumno.class, id);

        if (alumno != null) {
            em.remove(alumno);
        }

        em.getTransaction().commit();
    }
}
```

Probar desde `Main.java`.

```
EntityManager em = Conexion.conectar();

AlumnoDAO dao = new AlumnoDAOImpl(em);

System.out.println("TODOS LOS ALUMNOS");
dao.listarTodos().forEach(System.out::println);

System.out.println("ALUMNOS APROBADOS");
dao.listarAprobados().forEach(System.out::println);

em.close();
Conexion.cerrar();
```

**Trabajo autónomo:** incorporar a la interfaz y a su implementación tres nuevos métodos:

```
List<Alumno> buscarPorNombre(String nombre);

List<Alumno> buscarPorNotaMinima(double nota);

List<Alumno> buscarPorCurso(String curso);
```

Los alumnos deberán implementar las consultas utilizando parámetros mediante `setParameter()`.

# **BLOQUE 6. Reto final autónomo**

**Duración: 20 minutos | Dificultad: 8/10**

## **Ejercicio 21. Desarrollar una aplicación de gestión académica**

El director de la academia solicita una aplicación de consola que permita gestionar la información almacenada en ObjectDB sin utilizar directamente Explorer.

Deberás aprovechar las clases desarrolladas durante la sesión y construir un menú interactivo.

Terminal — Java

\================================\
\
&#x20;   ACADEMIA TECNOLÓGICA\
\
\================================



1. Registrar alumno
2. Listar todos los alumnos
3. Buscar alumno por ID
4. Mostrar alumnos aprobados
5. Modificar nota
6. Eliminar alumno
7. Buscar alumnos por curso
8. Mostrar alumnos becados
9. Mostrar estadísticas
10. Salir



Seleccione una opción: \_

### **Código inicial facilitado**

```
import java.util.Scanner;
import javax.persistence.*;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        EntityManager em = Conexion.conectar();

        AlumnoDAO dao = new AlumnoDAOImpl(em);

        int opcion;

        do {

            System.out.println("1. Registrar alumno");
            System.out.println("2. Listar alumnos");
            System.out.println("3. Buscar alumno");
            System.out.println("4. Listar aprobados");
            System.out.println("5. Modificar nota");
            System.out.println("6. Eliminar alumno");
            System.out.println("0. Salir");

            opcion = Integer.parseInt(sc.nextLine());

            switch (opcion) {

                case 1:
                    // Completar
                    break;

                case 2:
                    dao.listarTodos()
                       .forEach(System.out::println);
                    break;

                case 3:
                    // Completar
                    break;

                case 4:
                    dao.listarAprobados()
                       .forEach(System.out::println);
                    break;

                case 5:
                    // Completar
                    break;

                case 6:
                    // Completar
                    break;

                case 0:
                    System.out.println("Hasta pronto");
                    break;

                default:
                    System.out.println("Opcion incorrecta");
            }

        } while (opcion != 0);

        sc.close();
        em.close();
        Conexion.cerrar();
    }
}
```

En los 20 minutos previstos, exigiría completar las opciones básicas del 1 al 6. Las opciones 7, 8 y 9 quedarían como ampliación.


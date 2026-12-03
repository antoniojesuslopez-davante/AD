# Código de apoyo · Java y ObjectDB 2.9.6

Usa este archivo junto a [README.md](README.md). Crea los archivos Java del primer bloque y compila antes de continuar. En los bloques siguientes, añade los fragmentos a las clases indicadas. Los métodos que reciben un `EntityManager` deben ejecutarse mientras ese gestor esté abierto.

## Preparación

Los ejemplos usan el JAR de ObjectDB 2.9.6 de la variante **javax**. Si tu distribución es la variante **Jakarta**, cambia todos los imports `javax.persistence` por `jakarta.persistence` y usa JDK 17 o posterior. El nombre del archivo JAR por sí solo no identifica la variante.

Crea `src/`, `lib/` y `datos/` en la raíz del proyecto. Coloca el JAR de la variante correspondiente en `lib/` y añádelo a **Java Projects → Referenced Libraries** en VS Code. Los ejemplos no declaran paquetes Java.

## Bloque 1 · Entidad, conexión y carga (1–4)

### Archivo Alumno.java

```java
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;

@Entity
public class Alumno {
    @Id
    @GeneratedValue
    private Long id;
    private String nombre;
    private int edad;
    private double nota;

    protected Alumno() {
    }

    public Alumno(String nombre, int edad, double nota) {
        this.nombre = nombre;
        this.edad = edad;
        this.nota = nota;
    }

    public Long getId() { return id; }
    public String getNombre() { return nombre; }
    public int getEdad() { return edad; }
    public double getNota() { return nota; }

    public void setNota(double nota) {
        this.nota = nota;
    }

    @Override
    public String toString() {
        return String.format("%s | %s | %d años | %.2f", id, nombre, edad, nota);
    }
}
```

### Archivo Academia.java

Añade los métodos de los bloques 2 y 3 dentro de esta clase, después de `cargar` y antes de la última llave. Invócalos dentro del `try` de `main`, después del listado inicial, según el ejercicio que estés probando.

```java
import java.util.function.Consumer;
import javax.persistence.EntityManager;
import javax.persistence.EntityManagerFactory;
import javax.persistence.EntityTransaction;
import javax.persistence.Persistence;

public class Academia {
    public static void main(String[] args) {
        String ruta = args.length >= 2 ? args[1] : "datos/academia.odb";
        EntityManagerFactory fabrica = Persistence.createEntityManagerFactory(ruta);
        try {
            EntityManager em = fabrica.createEntityManager();
            try {
                if (args.length > 0 && args[0].equals("cargar")) {
                    cargar(em);
                }
                em.createQuery("SELECT a FROM Alumno a ORDER BY a.id", Alumno.class)
                  .getResultList().forEach(System.out::println);
            } finally {
                em.close();
            }
        } finally {
            fabrica.close();
        }
    }

    static void enTransaccion(EntityManager em, Consumer<EntityManager> escritura) {
        EntityTransaction tx = em.getTransaction();
        tx.begin();
        try {
            escritura.accept(em);
            tx.commit();
        } finally {
            if (tx.isActive()) {
                tx.rollback();
            }
        }
    }

    static void cargar(EntityManager em) {
        enTransaccion(em, gestor -> {
            long total = gestor.createQuery(
                    "SELECT COUNT(a) FROM Alumno a", Long.class).getSingleResult();
            if (total != 0) {
                System.out.println("La base ya contiene alumnos. Se omite la carga.");
                return;
            }

            Alumno[] alumnos = {
                new Alumno("Ana", 19, 7.5),
                new Alumno("Bruno", 20, 4.0),
                new Alumno("Celia", 21, 5.0),
                new Alumno("David", 22, 8.0),
                new Alumno("Elena", 23, 8.0),
                new Alumno("Fabio", 18, 6.0),
                new Alumno("Gloria", 20, 9.0),
                new Alumno("Hugo", 24, 4.5),
                new Alumno("Inés", 21, 6.5),
                new Alumno("Joel", 19, 7.0)
            };
            for (Alumno alumno : alumnos) {
                gestor.persist(alumno);
            }
        });
    }
}
```

Desde la raíz, en PowerShell, compila, carga los datos una vez y ejecuta la consulta en un proceso nuevo.

```powershell
New-Item -ItemType Directory -Force lib, src, datos | Out-Null
javac -encoding UTF-8 -cp "lib/*" -d out (Get-ChildItem src -Filter *.java).FullName
java -cp "out;lib/*" Academia cargar
java -cp "out;lib/*" Academia
```

En Linux usa `javac -encoding UTF-8 -cp 'lib/*' -d out src/*.java` y sustituye `"out;lib/*"` por `"out:lib/*"` en los comandos `java`.

## Bloque 2 · Consultas JPQL (5–10)

Añade este método a `Academia` y pruébalo con `consultas(em, 20);`. Cambia el parámetro a 21 y compara la salida.

```java
static void consultas(EntityManager em, int edad) {
    System.out.println("\n5. Alumnos");
    em.createQuery("SELECT a FROM Alumno a", Alumno.class)
      .getResultList().forEach(System.out::println);

    System.out.println("\n6. Edades");
    em.createQuery("SELECT a.edad FROM Alumno a", Integer.class)
      .getResultList().forEach(System.out::println);

    for (Object[] fila : em.createQuery(
            "SELECT a.nombre, a.edad FROM Alumno a", Object[].class).getResultList()) {
        System.out.printf("%s tiene %d años%n", fila[0], fila[1]);
    }

    System.out.println("\n7. Mayores de 20");
    em.createQuery("SELECT a FROM Alumno a WHERE a.edad > 20", Alumno.class)
      .getResultList().forEach(System.out::println);

    System.out.println("\n7. Mayores de " + edad);
    em.createQuery("SELECT a FROM Alumno a WHERE a.edad > :edad", Alumno.class)
      .setParameter("edad", edad)
      .getResultList().forEach(System.out::println);

    System.out.println("\n8. Mayores de 20 con nota de aprobado");
    em.createQuery("SELECT a FROM Alumno a WHERE a.edad > :edad AND a.nota >= :nota",
                   Alumno.class)
      .setParameter("edad", 20)
      .setParameter("nota", 5.0)
      .getResultList().forEach(System.out::println);

    System.out.println("\n9. Clasificación por nota");
    em.createQuery("SELECT a FROM Alumno a ORDER BY a.nota DESC, a.nombre ASC, a.id ASC",
                   Alumno.class)
      .getResultList().forEach(System.out::println);

    System.out.println("\n10. Estadísticas");
    Object[] fila = em.createQuery(
            "SELECT COUNT(a), AVG(a.nota), MIN(a.nota), MAX(a.nota) FROM Alumno a",
            Object[].class).getSingleResult();
    System.out.printf("Total: %s | Media: %s | Mínima: %s | Máxima: %s%n",
                      fila[0], fila[1], fila[2], fila[3]);
}
```

Con la carga inicial, comprueba que la consulta 8 devuelve a Celia, David, Elena e Inés, en cualquier orden, y que la nota media es 6,55.

## Bloque 3 · Buscar, modificar, borrar y revertir (11–14)

Añade estos métodos a `Academia`. Usa un ID que aparezca en tu listado. Para el borrado, puedes dar de alta a un alumno de prueba adicional y utilizar su ID.

```java
static void mostrarPorId(EntityManager em, long id) {
    Alumno alumno = em.find(Alumno.class, id);
    System.out.println(alumno == null ? "Alumno inexistente: " + id : alumno);
}

static boolean cambiarNota(EntityManager em, long id, double nota) {
    boolean[] encontrado = {false};
    enTransaccion(em, gestor -> {
        Alumno alumno = gestor.find(Alumno.class, id);
        if (alumno != null) {
            alumno.setNota(nota);
            encontrado[0] = true;
        }
    });
    return encontrado[0];
}

static boolean eliminar(EntityManager em, long id) {
    boolean[] encontrado = {false};
    enTransaccion(em, gestor -> {
        Alumno alumno = gestor.find(Alumno.class, id);
        if (alumno != null) {
            gestor.remove(alumno);
            encontrado[0] = true;
        }
    });
    return encontrado[0];
}

static void probarRollback(EntityManager em, EntityManagerFactory fabrica, long id) {
    Alumno alumno = em.find(Alumno.class, id);
    if (alumno == null) {
        System.out.println("Elige un ID que exista.");
        return;
    }
    System.out.println("Antes: " + alumno.getNota());
    EntityTransaction tx = em.getTransaction();
    tx.begin();
    try {
        alumno.setNota(alumno.getNota() == 10.0 ? 9.0 : 10.0);
        em.flush();
        System.out.println("Durante la transacción: " + alumno.getNota());
    } finally {
        tx.rollback();
    }

    EntityManager comprobacion = fabrica.createEntityManager();
    try {
        System.out.println("Después: " + comprobacion.find(Alumno.class, id).getNota());
    } finally {
        comprobacion.close();
    }
}
```

Prueba cada operación por separado. Tras cambiar la nota o eliminar un alumno, quita la llamada de escritura de `main` y reinicia el programa para verificar el resultado con una lectura.

## Bloque 4 · Cursos y herencia (15–18)

Crea `Curso.java`.

```java
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;

@Entity
public class Curso {
    @Id
    @GeneratedValue
    private Long id;
    private String nombre;

    protected Curso() {
    }

    public Curso(String nombre) {
        this.nombre = nombre;
    }

    public Long getId() { return id; }
    public String getNombre() { return nombre; }
}
```

Añade `import javax.persistence.ManyToOne;` a `Alumno.java` y estos miembros dentro de la clase.

```java
@ManyToOne
private Curso curso;

public Curso getCurso() {
    return curso;
}

public void setCurso(Curso curso) {
    this.curso = curso;
}
```

Ejecuta esta carga solo una vez, dentro del `try` de `main`. Distribuye parte del alumnado y deja como mínimo uno sin curso.

```java
enTransaccion(em, gestor -> {
    Curso acceso = new Curso("Acceso a Datos");
    Curso interfaces = new Curso("Desarrollo de Interfaces");
    gestor.persist(acceso);
    gestor.persist(interfaces);

    java.util.List<Alumno> alumnos = gestor.createQuery(
            "SELECT a FROM Alumno a ORDER BY a.id", Alumno.class).getResultList();
    for (int i = 0; i < alumnos.size() - 1; i++) {
        alumnos.get(i).setCurso(i % 2 == 0 ? acceso : interfaces);
    }
});

em.createQuery("SELECT a FROM Alumno a WHERE a.curso.nombre = :curso", Alumno.class)
  .setParameter("curso", "Acceso a Datos")
  .getResultList().forEach(System.out::println);
```

Crea `AlumnoBecado.java` y guarda una instancia mediante `enTransaccion(em, gestor -> gestor.persist(new AlumnoBecado("Lola", 22, 9.0, 350.0)));`. Ejecuta esa carga una vez. Luego compara `SELECT a FROM Alumno a` con `SELECT b FROM AlumnoBecado b` y utiliza `AlumnoBecado.class` como tipo de resultado de la segunda consulta.

```java
import javax.persistence.Entity;

@Entity
public class AlumnoBecado extends Alumno {
    private double importeBeca;

    protected AlumnoBecado() {
    }

    public AlumnoBecado(String nombre, int edad, double nota, double importeBeca) {
        super(nombre, edad, nota);
        this.importeBeca = importeBeca;
    }

    public double getImporteBeca() {
        return importeBeca;
    }
}
```

## Bloque 5 · DAO (19–20)

Crea `AlumnoDAO.java`.

```java
import java.util.List;

public interface AlumnoDAO {
    long alta(Alumno alumno);
    Alumno buscar(long id);
    List<Alumno> listar();
    List<Alumno> filtrarPorEdadMinima(int edad);
    boolean actualizarNota(long id, double nota);
    boolean eliminar(long id);
}
```

Crea `AlumnoDAOObjectDB.java`. En esta implementación, la edad mínima se incluye. El `main` abre y cierra el gestor que recibe el DAO.

```java
import java.util.List;
import javax.persistence.EntityManager;

public class AlumnoDAOObjectDB implements AlumnoDAO {
    private final EntityManager em;

    public AlumnoDAOObjectDB(EntityManager em) {
        this.em = em;
    }

    @Override
    public long alta(Alumno alumno) {
        Academia.enTransaccion(em, gestor -> gestor.persist(alumno));
        return alumno.getId();
    }

    @Override
    public Alumno buscar(long id) {
        return em.find(Alumno.class, id);
    }

    @Override
    public List<Alumno> listar() {
        return em.createQuery("SELECT a FROM Alumno a ORDER BY a.id", Alumno.class)
                 .getResultList();
    }

    @Override
    public List<Alumno> filtrarPorEdadMinima(int edad) {
        return em.createQuery(
                 "SELECT a FROM Alumno a WHERE a.edad >= :edad ORDER BY a.edad, a.id",
                 Alumno.class).setParameter("edad", edad).getResultList();
    }

    @Override
    public boolean actualizarNota(long id, double nota) {
        return Academia.cambiarNota(em, id, nota);
    }

    @Override
    public boolean eliminar(long id) {
        return Academia.eliminar(em, id);
    }
}
```

## Bloque 6 · Aplicación de consola (21)

Crea `MenuAcademia.java`. Cuando lo pruebes, sustituye el listado inicial de `main` por `MenuAcademia.ejecutar(new AlumnoDAOObjectDB(em));`. Conserva la opción `cargar` para poder inicializar la base de prueba.

```java
import java.util.Scanner;

public class MenuAcademia {
    public static void ejecutar(AlumnoDAO dao) {
        try (Scanner entrada = new Scanner(System.in)) {
            while (true) {
                System.out.println("\n1 Alta | 2 Listar | 3 Buscar | 4 Filtrar"
                        + " | 5 Cambiar nota | 6 Eliminar | 0 Salir");
                try {
                    switch (leer(entrada, "Opción")) {
                        case "0":
                            return;
                        case "1":
                            String nombre = leer(entrada, "Nombre");
                            if (nombre.isEmpty()) {
                                throw new IllegalArgumentException("Escribe un nombre.");
                            }
                            int edad = leerEdad(entrada);
                            double nota = leerNota(entrada);
                            System.out.println("ID: " + dao.alta(new Alumno(nombre, edad, nota)));
                            break;
                        case "2":
                            dao.listar().forEach(System.out::println);
                            break;
                        case "3":
                            Alumno alumno = dao.buscar(leerId(entrada));
                            System.out.println(alumno == null ? "Alumno inexistente." : alumno);
                            break;
                        case "4":
                            dao.filtrarPorEdadMinima(leerEdad(entrada))
                               .forEach(System.out::println);
                            break;
                        case "5":
                            boolean actualizado = dao.actualizarNota(leerId(entrada), leerNota(entrada));
                            System.out.println(actualizado ? "Nota actualizada." : "Alumno inexistente.");
                            break;
                        case "6":
                            boolean eliminado = dao.eliminar(leerId(entrada));
                            System.out.println(eliminado ? "Alumno eliminado." : "Alumno inexistente.");
                            break;
                        default:
                            System.out.println("Opción desconocida.");
                    }
                } catch (NumberFormatException e) {
                    System.out.println("Escribe un número válido.");
                } catch (IllegalArgumentException e) {
                    System.out.println(e.getMessage());
                } catch (java.util.NoSuchElementException e) {
                    return;
                }
            }
        }
    }

    private static String leer(Scanner entrada, String mensaje) {
        System.out.print(mensaje + ": ");
        return entrada.nextLine().trim();
    }

    private static long leerId(Scanner entrada) {
        return Long.parseLong(leer(entrada, "ID"));
    }

    private static int leerEdad(Scanner entrada) {
        int edad = Integer.parseInt(leer(entrada, "Edad"));
        if (edad < 0) {
            throw new IllegalArgumentException("La edad debe ser positiva o cero.");
        }
        return edad;
    }

    private static double leerNota(Scanner entrada) {
        double nota = Double.parseDouble(leer(entrada, "Nota").replace(',', '.'));
        if (!Double.isFinite(nota) || nota < 0 || nota > 10) {
            throw new IllegalArgumentException("La nota debe estar entre 0 y 10.");
        }
        return nota;
    }
}
```

## Ampliación · Fragmentos de partida (22–26)

**22. Colecciones.** Añade a `Curso` los imports `javax.persistence.OneToMany`, `java.util.List` y `java.util.ArrayList`, además de estos miembros. Cambia el curso desde `Alumno.setCurso` en una transacción. Después vuelve a cargar ambos cursos en un gestor nuevo y consulta sus listas mientras siga abierto.

```java
@OneToMany(mappedBy = "curso")
private List<Alumno> alumnos = new ArrayList<>();

public List<Alumno> getAlumnos() {
    return alumnos;
}
```

**23. Composición.** Crea `Direccion.java`.

```java
import javax.persistence.Embeddable;

@Embeddable
public class Direccion {
    private String localidad;

    protected Direccion() {
    }

    public Direccion(String localidad) {
        this.localidad = localidad;
    }
}
```

En `Alumno` añade `import javax.persistence.Embedded;` y estos miembros. Asigna una dirección con `setDireccion(new Direccion("Jaén"))` dentro de una transacción. Filtra con `SELECT a FROM Alumno a WHERE a.direccion.localidad = :localidad` y asigna el parámetro en Java.

```java
@Embedded
private Direccion direccion;

public void setDireccion(Direccion direccion) {
    this.direccion = direccion;
}
```

**24. Agrupaciones.** Ejecuta esta consulta después de completar el ejercicio 22. Prueba con un curso vacío. Lee la fila como `Object[]`. Comprueba qué devuelve `AVG` para el curso vacío y si el alumno sin curso aparece.

```sql
SELECT c.nombre, COUNT(a), AVG(a.nota)
FROM Curso c LEFT JOIN c.alumnos a
GROUP BY c.id, c.nombre
ORDER BY c.nombre
```

**25. Copia.** Cierra todos los procesos que estén usando la base. Ejecuta en PowerShell y comprueba el listado, el recuento y una nota conocida. El argumento `listar` deja desactivada la carga inicial.

```powershell
Copy-Item datos/academia.odb datos/copia-academia.odb
java -cp "out;lib/*" Academia listar datos/copia-academia.odb
```

**26. Errores.** Ejecuta cada línea por separado con un gestor abierto y fuera de cualquier transacción. Registra el tipo y el mensaje de la excepción. Para corregir la escritura, usa `enTransaccion`.

```java
em.createQuery("SELECT a.edadd FROM Alumno a", Integer.class).getResultList();
em.persist(new Alumno("Prueba", 20, 5.0));
```

Referencia de la distribución y variantes de JPA. [ObjectDB 2.9.6](https://www.objectdb.com/download)


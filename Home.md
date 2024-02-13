Welcome to the administracion-de-tareas wiki!
Acerca de: Se explica breve la aplicacion: 


Proyecto: incluir el diagrama de flujo en la entrega uno, además de describir cada una de las clases incluidas, su 
propósito y descripción de sus métodos y variables.  


********Diagrama de flujo: 
Inicio
|
V
¿Nuevo Usuario o Administrador?
|
|--Nuevo Usuario-->
|      |
|      V
|  Registro de Nuevo Usuario
|      |
|      V
|  Iniciar Sesión
|      |
|      V
|   Menú Principal
|      |
|      V
|   Acciones:
|      - Dar de alta doctor
|      - Dar de alta paciente
|      - Crear cita
|      - Relacionar cita con doctor y paciente
|      - Cerrar sesión
|      |
|      V
|   ¿Otra acción?
|      |
|      |--Sí--> 
|      |      |
|      |      V
|      |   Menú Principal
|      |
|      |--No-->
|             |
|             V
|       Fin del Programa
|
|--Administrador-->
       |
       V
  Iniciar Sesión
       |
       V
 Menú de Administrador
       |
       V
 Acciones:
       - Gestionar usuarios
       - Gestionar citas
       - Cerrar sesión
       |
       V
 ¿Otra acción?
       |
       |--Sí--> 
       |      |
       |      V
       | Menú de Administrador
       |
       |--No-->
              |
              V
        Fin del Programa

Aquí se detallan las opciones disponibles para los usuarios y los administradores del sistema. Dependiendo de la elección del usuario, se puede acceder al registro, inicio de sesión, menú principal o cierre de sesión. Finalmente, para los administradores, se incluyen acciones específicas como la gestión de usuarios y citas. 
Este diagrama de flujo describe el flujo de interacción de un sistema de gestión de usuarios y citas, diferenciando entre nuevos usuarios y administradores. 
Inicio: El programa comienza aquí. 
¿Nuevo Usuario o Administrador?
 Nuevo Usuario: Si el usuario es nuevo, se le dirige al proceso de registro de nuevo usuario. Registro de Nuevo Usuario: El usuario completa su registro. 
Iniciar Sesión: Después del registro, se le pide al usuario que inicie sesión. 
Menú Principal: Una vez iniciada la sesión, se accede al menú principal.
 Acciones: El usuario puede realizar diversas acciones, como dar de alta un doctor, dar de alta un paciente, crear una cita, relacionar una cita con un doctor y un paciente, o cerrar sesión.
 ¿Otra acción? Si el usuario desea realizar otra acción, se redirige al menú principal; de lo contrario, el programa termina.
 Administrador: Si el usuario es un administrador, se le pide que inicie sesión. 
Iniciar Sesión: El administrador inicia sesión en el sistema. 
Menú de Administrador: Una vez iniciada la sesión, se accede al menú de administrador. Acciones: El administrador puede realizar diversas acciones, como gestionar usuarios, gestionar citas o cerrar sesión.
 ¿Otra acción? Si el administrador desea realizar otra acción, se redirige al menú de administrador; de lo contrario, el programa termina. 
Fin del Programa: El programa termina su ejecución.





*********Diseño del programa (diagrama de clases): 

El programa esta creado por varias clases que representan las entidades del sistema y una clase principal que servirá como punto de entrada.
 Clases del Programa:
 Main: La clase principal que contiene el método main y sirve como punto de entrada del programa. 
Usuario: Una clase abstracta que representa a un usuario del sistema.
 Doctor: Una subclase de Usuario que representa a un doctor. 
Paciente: Una subclase de Usuario que representa a un paciente. 
Cita: Una clase que representa una cita médica. 
SistemaCitas: Una clase que contiene la lógica principal del sistema de administración de citas.

Diseño del programa: 
// Clase Usuario
public abstract class Usuario {
    private int id;
    private String nombre;

    public Usuario(int id, String nombre) {
        this.id = id;
        this.nombre = nombre;
    }

    // Getters y setters
}

// Clase Doctor
public class Doctor extends Usuario {
    private String especialidad;

    public Doctor(int id, String nombre, String especialidad) {
        super(id, nombre);
        this.especialidad = especialidad;
    }

    // Getters y setters
}

// Clase Paciente
public class Paciente extends Usuario {
    public Paciente(int id, String nombre) {
        super(id, nombre);
    }
}

// Clase Cita
public class Cita {
    private int id;
    private String fechaHora;
    private String motivo;
    private Doctor doctor;
    private Paciente paciente;

    public Cita(int id, String fechaHora, String motivo, Doctor doctor, Paciente paciente) {
        this.id = id;
        this.fechaHora = fechaHora;
        this.motivo = motivo;
        this.doctor = doctor;
        this.paciente = paciente;
    }

    // Getters y setters
}

// Clase SistemaCitas (Clase principal del programa)
public class SistemaCitas {
    private List<Doctor> doctores;
    private List<Paciente> pacientes;
    private List<Cita> citas;
    private List<Administrador> administradores;

    public SistemaCitas() {
        // Inicializar listas
    }

    public void agregarDoctor(Doctor doctor) {
        // Agregar doctor a la lista de doctores
    }

    public void agregarPaciente(Paciente paciente) {
        // Agregar paciente a la lista de pacientes
    }

    public void crearCita(Cita cita) {
        // Crear una nueva cita y agregarla a la lista de citas
    }

    public void relacionarCita(Doctor doctor, Paciente paciente, Cita cita) {
        // Relacionar una cita con un doctor y un paciente
    }

    // Otros métodos para gestionar citas, usuarios, etc.
}

// Clase Main (Clase principal del programa)
public class Main {
    public static void main(String[] args) {
        // Aquí se puede iniciar el programa
    }
}


Este diseño contiene y especifica las clases que son vitales para representar a los usuarios, doctores, pacientes, citas y administradores en el sistema de administración de citas. La clase SistemaCitas contiene la lógica principal para agregar doctores, pacientes, crear citas y relacionar citas con doctores y pacientes. La clase Main servirá como punto de entrada del programa donde se puede iniciar la ejecución del sistema.


******Diagrama de clases:
___________________________________
|           Usuario                |
|----------------------------------|
| - nombre: String                 |
| - correo: String                 |
|----------------------------------|
| + Usuario(nombre: String,       |
|   correo: String)                |
|----------------------------------|
| + getNombre(): String            |
| + setNombre(nombre: String): void|
| + getCorreo(): String            |
| + setCorreo(correo: String): void|
 ----------------------------------
             /\
             |
             |
_____________________________________
|              Doctor               |
|-----------------------------------|
| - especialiad: String             |
|-----------------------------------|
| + Doctor(nombre: String,         |
|   correo: String,                 |
|   especialiad: String)            |
| + getEspecialiad(): String       |
| + setEspecialiad(especialiad:    |
|   String): void                   |
| + toString(): String             |
 -----------------------------------

             /\
             |
             |
_____________________________________
|             Paciente              |
|-----------------------------------|
| - motivo: String                  |
|-----------------------------------|
| + Paciente(nombre: String,       |
|   correo: String,                 |
|   motivo: String)                 |
| + getMotivo(): String            |
| + setMotivo(motivo: String): void|
| + toString(): String             |
 -----------------------------------
             /\
             |
             |
             
____________________________________
|               Cita                |
|-----------------------------------|
| - idDoctor: Integer               |
| - idPaciente: int                 |
| - fechaYHora: LocalDateTime      |
|-----------------------------------|
| + Cita(idDoctor: Integer,        |
|   idPaciente: int,                |
|   fechaYHora: LocalDateTime)      |
| + getIdDoctor(): Integer         |
| + setIdDoctor(idDoctor: Integer): |
|   void                            |
| + getIdPaciente(): int           |
| + setIdPaciente(idPaciente: int):|
|   void                            |
| + getFechaYHora(): LocalDateTime|
| + setFechaYHora(fechaYHora:      |
|   LocalDateTime): void           |
| + toString(): String             |
 -----------------------------------
             /\
             |
             |
     
____________________________________
|           SistemaCitas            |
|-----------------------------------|
| - doctores: List<Doctor>          |
| - pacientes: List<Paciente>       |
| - citas: List<Cita>               |
|-----------------------------------|
| + SistemaCitas()                  |
| + agregarDoctor(nombre: String,   |
|   correo: String,                 |
|   especialiad: String): void      |
| + agregarPaciente(nombre: String, |
|   correo: String,                 |
|   motivo: String): void           |
| + crearCita(idPaciente: int,      |
|   fechaYHora: LocalDateTime):    |
|   void                            |
| + actualizarCita(idCita: int,     |
|   idDoctor: Integer): boolean     |
| + obtenerCita(idCita: int): void  |
 -----------------------------------

____________________________
|           Main             |
|----------------------------|
| + main(args: String[]):    |
|   void                     |
 ----------------------------

Este diagrama muestra las clases Usuario, Doctor, Paciente, Cita, SistemaCitas y Main, con sus respectivos atributos y métodos. Las relaciones entre las clases se indican mediante líneas que conectan las clases relacionadas. Por ejemplo, Doctor y Paciente tienen una relación con Usuario, ya que ambas son subclases de Usuario. Además, Cita tiene asociaciones con las clases Doctor y Paciente, ya que cada cita está relacionada con un doctor y un paciente específicos.


Guia: Para configurar, ejecutar el programa y crear un JAR ejecutable desde el código almacenado en el repositorio, seguimos estos pasos:

Configuración del entorno de desarrollo:

Asegúrate de tener instalado Java Development Kit (JDK) en tu sistema.
Puedes utilizar cualquier IDE de Java como Eclipse, IntelliJ IDEA o NetBeans para editar y compilar el código. O simplemente puedes usar un editor de texto y compilar desde la línea de comandos.
Clonar el repositorio:

Clona el repositorio que contiene el código del programa en tu sistema local. Puedes usar Git para clonar el repositorio. Si no tienes Git instalado, también puedes descargar el código como un archivo ZIP desde el repositorio en línea.
Configuración del proyecto:

Abre tu IDE de preferencia y abre el proyecto que acabas de clonar.
Ejecución del programa:

Localiza la clase Main dentro de tu proyecto.
Dentro de la clase Main, encontrarás el método main(String[] args). Este es el punto de entrada del programa.
Ejecuta el programa haciendo clic derecho en la clase Main y seleccionando la opción para ejecutar el programa (por lo general, "Run As" -> "Java Application").
Compilación y creación del JAR ejecutable:

Abre una terminal o línea de comandos en la carpeta raíz del proyecto donde se encuentra el código fuente.
Ejecuta el siguiente comando para compilar el código y generar archivos .class:

javac *.java
Una vez compilado con éxito, ejecuta el siguiente comando para crear el JAR ejecutable:
arduino

jar cfe SistemaCitas.jar Main *.class
Este comando crea un archivo JAR llamado SistemaCitas.jar con la clase Main como clase principal y todos los archivos .class en el directorio actual.
Ejecución del JAR:

Puedes ejecutar el JAR generado usando el siguiente comando en la terminal:

java -jar SistemaCitas.jar
Esto ejecutará tu programa desde el JAR y deberías poder interactuar con él como lo harías normalmente.
¡Eso es todo! Ahora has configurado, ejecutado y creado un JAR ejecutable desde el código almacenado en el repositorio.

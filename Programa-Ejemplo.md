# Programa Ejemplo

### Concurrent Program

````scala
/* Se define un objeto singleton llamado ConcurrentProgram que extiende la trait App
 Esto permite que el objeto se ejecute como una aplicación Scala */
object ConcurrentProgram extends App {
  val executor = new TaskExecutor(32) // Se crea una instancia de TaskExecutor de 32 hilos

  val tasks = List(
    Task("Task 1", 2000), Task("Task 2", 3000), Task("Task 3", 1000),
    Task("Task 4", 4000), Task("Task 5", 2500), Task("Task 6", 1800),
    Task("Task 7", 2200), Task("Task 8", 3400), Task("Task 9", 1633),
    Task("Task 10", 4200), Task("Task 11", 2300), Task("Task 12", 1900),
    Task("Task 13", 2700), Task("Task 14", 3100), Task("Task 15", 1500),
    Task("Task 16", 4300), Task("Task 17", 2100), Task("Task 18", 1700),
    Task("Task 19", 2900), Task("Task 20", 3500), Task("Task 21", 1400),
    Task("Task 22", 4100), Task("Task 23", 2400), Task("Task 24", 1619),
    Task("Task 25", 2800)
  )

  /* Se envían todas las tareas al TaskExecutor para su ejecución concurrente
     La sintaxis tasks: _* desempaqueta la lista de tareas en argumentos individuales */
  executor.execute(tasks: _*)

  println("Esperando a que se completen las tareas...")

  // Se llama al método shutdown() del TaskExecutor para cerrar el pool de hilos
  executor.shutdown()

  println("Todas las tareas han terminado.")
}
````

### Task

````scala
class Task(val name: String, val duration: Long) extends Runnable {
  def run(): Unit = {
    println(s"Task '$name' iniciado.")
    Thread.sleep(duration)
    println(s"Task '$name' finalizado.")
  }
}
````

### TaskExecutor

````scala
import java.util.concurrent.Executors

// La clase TaskExecutor se encarga de ejecutar tareas concurrentemente utilizando un conjunto de hilos
class TaskExecutor(maxThreads: Int) {

  /* Se crea un pool de hilos de tamaño fijo utilizando el método newFixedThreadPool de Executors
     El número de hilos en el pool se define por el parámetro maxThreads */
  private val executor = Executors.newFixedThreadPool(maxThreads)

  // Este método toma una secuencia de tareas (Task) como argumento
  def execute(tasks: Task*): Unit = {
    // Para cada tarea en la secuencia, se envía la tarea al pool de hilos executor para que se ejecute concurrentemente
    tasks.foreach(task => executor.execute(task))
  }

  // Se cierra el pool de hilos
  def shutdown(): Unit = {
      /* Se llama al método shutdown() del pool de hilos executor
         Esto evita que se inicien nuevas tareas y espera a que todas las tareas en progreso se completen */
    executor.shutdown()
  }
}
````
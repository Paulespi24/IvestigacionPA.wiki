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
    Task("Task 25", 2800), Task("Task 26", 3200), Task("Task 27", 1850),
    Task("Task 28", 4400), Task("Task 29", 2000), Task("Task 30", 1900),
    Task("Task 31", 2700), Task("Task 32", 3300), Task("Task 33", 1700),
    Task("Task 34", 4500), Task("Task 35", 2300), Task("Task 36", 1600),
    Task("Task 37", 2900), Task("Task 38", 3100), Task("Task 39", 1500),
    Task("Task 40", 4300), Task("Task 41", 2100), Task("Task 42", 1800),
    Task("Task 43", 2600), Task("Task 44", 3400), Task("Task 45", 1400),
    Task("Task 46", 4200), Task("Task 47", 2500), Task("Task 48", 1700),
    Task("Task 49", 2900), Task("Task 50", 3500), Task("Task 51", 1670),
    Task("Task 52", 4100), Task("Task 53", 2300), Task("Task 54", 1900),
    Task("Task 55", 2700), Task("Task 56", 3300), Task("Task 57", 1800),
    Task("Task 58", 4500), Task("Task 59", 2100), Task("Task 60", 1680),
    Task("Task 61", 2800), Task("Task 62", 3400), Task("Task 63", 1500),
    Task("Task 64", 4300), Task("Task 65", 2200), Task("Task 66", 1700),
    Task("Task 67", 2900), Task("Task 68", 3600), Task("Task 69", 1400),
    Task("Task 70", 4100), Task("Task 71", 2400), Task("Task 72", 1800),
    Task("Task 73", 2600), Task("Task 74", 3200), Task("Task 75", 1900),
    Task("Task 76", 4400), Task("Task 77", 2000), Task("Task 78", 1700),
    Task("Task 79", 2800), Task("Task 80", 3500), Task("Task 81", 1690),
    Task("Task 82", 4300), Task("Task 83", 2100), Task("Task 84", 1800),
    Task("Task 85", 2900), Task("Task 86", 3700), Task("Task 87", 1500),
    Task("Task 88", 4200), Task("Task 89", 2300), Task("Task 90", 1660),
    Task("Task 91", 2700), Task("Task 92", 3400), Task("Task 93", 1700),
    Task("Task 94", 4500), Task("Task 95", 2000), Task("Task 96", 1900),
    Task("Task 97", 2800), Task("Task 98", 3600), Task("Task 99", 1400),
    Task("Task 100", 4100), Task("Task 101", 2500), Task("Task 102", 1800),
    Task("Task 103", 2600), Task("Task 104", 3300), Task("Task 105", 1900),
    Task("Task 106", 4400), Task("Task 107", 2200), Task("Task 108", 1700),
    Task("Task 109", 2900), Task("Task 110", 3700), Task("Task 111", 1625),
    Task("Task 112", 4300), Task("Task 113", 2100), Task("Task 114", 1800),
    Task("Task 115", 2700), Task("Task 116", 3500), Task("Task 117", 1500),
    Task("Task 118", 4200), Task("Task 119", 2400), Task("Task 120", 1675),
    Task("Task 121", 2800), Task("Task 122", 3600), Task("Task 123", 1700),
    Task("Task 124", 4500), Task("Task 125", 2000), Task("Task 126", 1900),
    Task("Task 127", 2900), Task("Task 128", 3800), Task("Task 129", 1400),
    Task("Task 130", 4100), Task("Task 131", 2300), Task("Task 132", 1800),
    Task("Task 133", 2600), Task("Task 134", 3400), Task("Task 135", 1900),
    Task("Task 136", 4400), Task("Task 137", 2100), Task("Task 138", 1700),
    Task("Task 139", 2800), Task("Task 140", 3600), Task("Task 141", 1640),
    Task("Task 142", 4300), Task("Task 143", 2500), Task("Task 144", 1800),
    Task("Task 145", 2700), Task("Task 146", 3500), Task("Task 147", 1500),
    Task("Task 148", 4200), Task("Task 149", 2400), Task("Task 150", 1650)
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
# Prevención de Problemas Comunes en Programación Concurrente

**Los lenguajes de programación analizados ofrecen mecanismos para prevenir problemas comunes en programación concurrente:**

### 1. Data race condition (Condición de carrera)

•	**Inmutabilidad por defecto:** Los datos en Scala son inmutables por defecto, lo que significa que no se pueden modificar una vez creados. Esto ayuda a prevenir las condiciones de carrera, ya que dos hilos no pueden modificar simultáneamente el mismo valor.

•	**Variables atómicas:** Para datos mutables, Scala ofrece variables atómicas, las cuales garantizan que las operaciones de lectura y escritura se ejecuten de forma atómica, evitando condiciones de carrera.

•	**Monads:** Los monads proporcionan una forma segura de encapsular y manipular datos mutables, aislando las operaciones concurrentes y previniendo conflictos.

````scala
import scala.concurrent.Future
import scala.concurrent.ExecutionContext.Implicits.global
// Definir una variable mutable compartida
var counter = 0
// Función para incrementar el contador de forma segura
def incrementCounter(): Unit = synchronized {
  counter += 1
}
// Crear múltiples futuros para incrementar el contador simultáneamente
val futures = (1 to 100).map { _ =>
  Future {
    incrementCounter()
  }
}
// Esperar a que todos los futuros terminen
Future.sequence(futures).onComplete { _ =>
  println(s"Valor final del contador: $counter")
}
````

### 2. Deadlock (Bloqueo mutuo)
•	**Actores:** Los actores en Scala se comunican mediante mensajes asincrónicos, lo que evita que dos actores se bloqueen mutuamente al esperar recursos compartidos.

•	**Mecanismos de resolución de deadlock:** Scala ofrece mecanismos de resolución de deadlock integrados, como la detección y eliminación de ciclos de espera.

•	**Diseño cuidadoso de sistemas concurrentes:** Un diseño cuidadoso de los sistemas concurrentes, evitando la dependencia circular de recursos, puede prevenir el deadlock.

````scala
import scala.concurrent.Future
import scala.concurrent.ExecutionContext.Implicits.global
// Definir dos recursos mutuos compartidos
val resource1 = new Object
val resource2 = new Object
// Función para adquirir los recursos de forma segura
def acquireResources(resourceA: Object, resourceB: Object): Unit = {
  resourceA.synchronized {
    println("Adquirido recurso A")
    Thread.sleep(100) // Simular trabajo
    resourceB.synchronized {
      println("Adquirido recurso B")
      // Realizar trabajo utilizando los recursos
    }
  }
}
// Crear futuros para adquirir recursos en diferentes órdenes
val future1 = Future { acquireResources(resource1, resource2) }
val future2 = Future { acquireResources(resource2, resource1) }
// Esperar a que todos los futuros terminen
Future.sequence(Seq(future1, future2)).onComplete { _ =>
  println("Tareas completadas")
}
````

### 3. Livelock (Ciclo infinito de espera)
•	**Detección y recuperación de livelock:** Scala no tiene un mecanismo específico para detectar y recuperar automáticamente del livelock. Sin embargo, el uso de técnicas de programación concurrente asíncrona y la evitación de ciclos de espera infinitos pueden prevenir el livelock.

•	**Diseño de algoritmos concurrentes eficientes:** Un diseño eficiente de algoritmos concurrentes que evitan ciclos de espera innecesarios puede prevenir el livelock.

````scala
import scala.concurrent.Future
import scala.concurrent.ExecutionContext.Implicits.global
// Definir dos recursos compartidos
val resource1 = new Object
val resource2 = new Object
// Función para intentar adquirir los recursos sin livelock
def acquireResourcesWithoutLivelock(resourceA: Object, resourceB: Object): Unit = {
  while (!resourceA.synchronized { resourceB.synchronized { true } }) {
    Thread.sleep(100) // Esperar antes de volver a intentar
  }
  println("Recursos adquiridos sin livelock")
}
// Crear futuros para intentar adquirir recursos sin livelock
val future1 = Future { acquireResourcesWithoutLivelock(resource1, resource2) }
val future2 = Future { acquireResourcesWithoutLivelock(resource2, resource1) }
// Esperar a que todos los futuros terminen
Future.sequence(Seq(future1, future2)).onComplete { _ =>
  println("Tareas completadas")
}
````

### 4. Resource starvation (Inanición de recursos)
•	**Planificación justa:** Scala utiliza un planificador justo que asigna tiempo de CPU a las tareas concurrentes de forma equitativa, evitando que una tarea acapare todos los recursos y cause inanición a otras.

•	**Colas de prioridades:** Las colas de prioridades permiten asignar prioridades a las tareas concurrentes, asegurando que las tareas críticas obtengan acceso a los recursos de manera oportuna.

•	**Monitoreo y ajuste del sistema:** El monitoreo del uso de recursos y el ajuste del sistema en caso de inanición pueden ayudar a prevenir este problema.

````scala
import scala.concurrent.Future
import scala.concurrent.ExecutionContext
// Definir un ExecutionContext con planificación justa
val fairExecutionContext = ExecutionContext.fromExecutor(new java.util.concurrent.ForkJoinPool(
  Runtime.getRuntime.availableProcessors(), // Número de procesadores
  ForkJoinPool.defaultForkJoinWorkerThreadFactory,
  null,
  true // Planificación justa
))
// Función para realizar trabajo utilizando un recurso compartido
def doWorkWithResource(): Unit = {
  // Realizar trabajo
}
// Crear futuros para realizar trabajo utilizando el recurso compartido
val futures = (1 to 100).map { _ =>
  Future {
    doWorkWithResource()
  }(fairExecutionContext)
}
// Esperar a que todos los futuros terminen
Future.sequence(futures).onComplete { _ =>
  println("Tareas completadas")
}
````


### 5. Priority inversion (Inversión de prioridades)
•	**Modelo de actores sin inversión de prioridades:** El modelo de actores en Scala está diseñado para evitar la inversión de prioridades. Los mensajes entre actores se procesan en el orden en que se reciben, independientemente de la prioridad de las tareas que los envían.

•	**Mecanismos de escalamiento:** En situaciones donde se requiere escalamiento horizontal, se pueden utilizar técnicas como la fragmentación de actores para evitar la inversión de prioridades.

•	**Diseño cuidadoso de la asignación de prioridades:** Un diseño cuidadoso de la asignación de prioridades, evitando la dependencia de recursos de alta prioridad por parte de tareas de baja prioridad, puede prevenir la inversión de prioridades.

````scala
import akka.actor._
// Definir un actor con una prioridad más alta
class HighPriorityActor extends Actor {
  override def receive: Receive = {
    case msg =>
      println(s"Actor de alta prioridad recibe mensaje: $msg")
      // Realizar trabajo
  }
}
// Definir un actor con una prioridad más baja
class LowPriorityActor extends Actor {
  override def receive: Receive = {
    case msg =>
      println(s"Actor de baja prioridad recibe mensaje: $msg")
      // Realizar trabajo
  }
}
// Crear el sistema de actores
val system = ActorSystem("priority-inversion")
// Crear los actores
val highPriorityActor = system.actorOf(Props[HighPriorityActor])
val lowPriorityActor = system.actorOf(Props[LowPriorityActor])
// Enviar mensajes a los actores
lowPriorityActor ! "Mensaje de baja prioridad"
highPriorityActor ! "Mensaje de alta prioridad"
// Detener el sistema de actores
system.terminate()
````

### Conclusiones

Los lenguajes de programación analizados (Scala, Go, Erlang y Rust) ofrecen modelos de concurrencia más avanzados y seguros que el modelo basado en hilos de Java. Estos modelos proporcionan mayor abstracción, modularidad y mecanismos de seguridad integrados para prevenir problemas comunes de concurrencia. La elección del lenguaje de programación adecuado para una tarea específica dependerá de los requisitos específicos del proyecto, como el rendimiento, la escalabilidad y la facilidad de uso.






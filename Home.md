# Lenguajes de Programación que Implementan Programación Concurrente: Análisis Comparativo con Scala

## Introducción

En este repositorio se analizarán los modelos de programación concurrente en Scala, comparándolos con el modelo basado en hilos (threads) de Java. Se estudiarán las técnicas de intercambio de datos y trabajo colaborativo entre tareas concurrentes, y cómo se evitan problemas comunes como las condiciones de carrera, el deadlock, el livelock, la inanición de recursos y la inversión de prioridades. Además, se realizará una comparación con otros lenguajes de programación populares que implementan concurrencia.

## Lenguajes de Programación y sus Modelos de Concurrencia

Scala: Scala ofrece diversos modelos de concurrencia, incluyendo actores, futuros, promesas y flujos. Estos modelos se caracterizan por su mayor abstracción, modularidad y seguridad en comparación con los hilos de Java.

## Técnicas de intercambio de datos y colaboración en Scala

Scala proporciona diversas técnicas para que tareas concurrentes intercambien datos o colaboren, incluyendo:

•	El uso de variables inmutables y estructuras de datos funcionales para evitar problemas de concurrencia.

•	El uso de actores en Akka para crear sistemas concurrentes basados en el modelo de actores.

El uso de futuros (Futures) y promesas (Promises) para la programación asíncrona y la gestión de resultados futuros. Compararemos estas técnicas con las utilizadas en Java, como la sincronización de métodos y bloques con la palabra clave synchronized, y las clases del paquete java.util.concurrent para la gestión de concurrencia.

## Similitudes y Diferencias con el Modelo de Hilos de Java

Scala, al igual que Java, permite la programación concurrente utilizando hilos (Threads). Sin embargo, Scala también ofrece modelos de concurrencia más avanzados, como el modelo de actores a través del framework Akka. Compararemos estos modelos con el enfoque basado en Threads de Java, destacando las ventajas y diferencias de cada uno.

**En comparación con el modelo de hilos de Java, los modelos de concurrencia de los lenguajes mencionados anteriormente ofrecen:**

•	Mayor abstracción: Los modelos de concurrencia proporcionan una capa de abstracción más alta que los hilos, lo que facilita el diseño y la implementación de sistemas concurrentes.

•	Mejor modularidad: Los modelos de concurrencia fomentan el modularidad y la composición de sistemas concurrentes, ya que las unidades de concurrencia (actores, goroutines, etc.) encapsulan datos y comportamiento.

•	Mayor seguridad: Los modelos de concurrencia ofrecen mecanismos de seguridad integrados, como la inmutabilidad y la comunicación asincrónica, para prevenir problemas comunes como las condiciones de carrera.

## Técnicas de Intercambio de Datos y Trabajo Colaborativo

Los lenguajes de programación analizados proporcionan diversas técnicas para el intercambio de datos y el trabajo colaborativo entre tareas concurrentes:

•	Mensajes: Los actores se comunican mediante mensajes asincrónicos, lo que permite un intercambio de datos seguro y fiable.

•	Canales: Los canales proporcionan una forma de compartir datos entre múltiples unidades de concurrencia.

•	Variables compartidas: Las variables compartidas se pueden utilizar para compartir datos entre hilos, pero deben utilizarse con cuidado para evitar problemas de concurrencia.









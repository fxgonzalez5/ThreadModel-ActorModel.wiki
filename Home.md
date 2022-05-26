#  Thread Model vs Actor Model

Un hilo es un flujo de ejecución a través del código de proceso, con su propio contador de programa que realiza un seguimiento de qué instrucción ejecutar a continuación, registros del sistema que contienen sus variables de trabajo actuales y una pila que contiene el historial de ejecución.

Cuando Actor recibe un mensaje, realiza alguna acción en respuesta. ¿Cómo se ejecuta el código de acción en la JVM? Nuevamente, si simplifica la situación, podría imaginar la acción ejecutando la tarea de acción en el hilo actual. Además, es posible que el actor decida realizar la tarea de acción en un grupo de subprocesos. Realmente no importa, siempre y cuando el actor se asegure de que solo se procese un mensaje a la vez.  
Pero, el problema es que los programas que funcionan con lógica paralela no solo son difíciles de conceptualizar sino también difíciles de implementar de manera consistente. Incluso si diseñamos la lógica para que funcione en modo paralelo, no podemos estar seguros de su consistencia. La ejecución simultánea de código plantea numerosos problemas, como la sincronización, los puntos muertos, la atomicidad, el uso compartido de recursos, etc. Este artículo es una exploración ligeramente desviada de los subprocesos en general y del modelo de subprocesos de Java en particular.

- Los actores se encuentran en un nivel más alto de abstracción en comparación con los subprocesos.

- Thread es un concepto de JVM, mientras que un Actor es una clase java normal que se ejecuta en la JVM y, por lo tanto, la pregunta no es tanto sobre Actor vs Thread , sino más bien sobre cómo Actor usa Threads .

- Los actores y los objetos son más o menos lo mismo. Por lo general, esperamos que los envíos de mensajes en los sistemas orientados a objetos sean sincrónicos, instantáneos, confiables y ordenados, mientras que tales garantías no existen para los actores. Esa es la principal diferencia entre Actores y Objetos: Los Actores son Objetos donde los Mensajes pueden perderse, reordenarse, tomar mucho tiempo y son asincrónicos. (La única garantía es que un mensaje se puede entregar como máximo una vez). Además, el receptor de un mensaje generalmente no tiene una referencia implícita al remitente, por lo que, si el receptor desea responder al mensaje, el remitente debe pasar su propio mensaje. referencia junto con el Mensaje (a diferencia de los típicos Sistemas Orientados a Objetos, donde siempre puedo enviar retornarlo al Remitente).
  
Un actor puede hacer tres cosas, y exactamente esas tres cosas y nada más:
1.	Crear nuevos actores
2.	Enviar mensajes a las direcciones de los actores que ya conoce (es decir, las direcciones de los actores que creó y las direcciones que envió en un mensaje)
3.	Designe cómo manejar el siguiente mensaje (esencialmente, esto es cómo modelar el estado mutable)
Los hilos, OTOH son solo hilos de ejecución. Básicamente, no son más que un puntero de instrucciones y una pila de llamadas. En particular, los subprocesos no tienen memoria (propia). Todos los subprocesos de un proceso comparten la misma memoria. Lo que significa, entre otras cosas, que un solo subproceso que se comporta mal puede bloquear todos los subprocesos del proceso, y que todo acceso a esta memoria compartida debe controlarse cuidadosamente.



El modelo actor opera en el paso de mensajes. Los procesos individuales (actores) pueden enviar mensajes de forma asíncrona entre sí. Lo que distingue esto de lo que normalmente consideramos el modelo de subprocesos es que (al menos en teoría) no hay un estado compartido. Y si uno cree (creo que con razón) que el estado compartido es la raíz de todos los males, entonces el modelo del actor se vuelve muy atractivo.  
Sin embargo, no debemos emocionarnos demasiado. El modelo de actor no hace (contrariamente a algunas alegaciones) que sea imposible tener puntos muertos. El modelo de actor tampoco le impide tener contienda por recursos entre diferentes procesos, por ejemplo, colas de mensajes. El modelo solo está "sin bloqueo" por encima de cierto nivel. En un nivel inferior, para coordinar las colas de mensajes, aún se requiere el bloqueo.

## Bibliografía

Conceptos básicos de HTML. (s/f). Mozilla.org. Recuperado el 26 de mayo de 2022, de https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/HTML_basics

Difference in definition of actors vs threads? (s/f). Stack Overflow. Recuperado el 26 de mayo de 2022, de https://stackoverflow.com/questions/47248820/difference-in-definition-of-actors-vs-threads

Threads en Java. (s/f). Utfsm.cl. Recuperado el 26 de mayo de 2022, de http://profesores.elo.utfsm.cl/~agv/elo330/2s10/lectures/Java/threads/JavaThreads.html
 

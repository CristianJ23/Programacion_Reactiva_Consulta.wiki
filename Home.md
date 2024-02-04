# Programacion reactiva
La programación reactiva es un paradigma de programación que se centra en el flujo de datos y en la propagación automática de los cambios.

En lugar de escribir código imperativo para manejar eventos y cambios de estado, la programación reactiva utiliza un enfoque declarativo donde se definen las relaciones entre los datos y se permite que el sistema maneje automáticamente los cambios.

La forma de trabajar sería “estoy interesado en tus datos, cada vez que haya un cambio infórmame”. Entonces tendriamos con un software que se actualiza solo cuando las fuentes de datos de las que dependen se modifican.

Su concepción y evolución ha ido ligada a la publicación del manifiesto reactivo, que establecía las bases de los sistemas reactivos.

## Conceptos importantes

![Screenshot 2024-02-03 170748](https://github.com/CristianJ23/Programacion_Reactiva_Consulta/assets/116311718/0e7f641d-afd4-422b-b3b2-16a1ea08e0ab)

Observables:

Definición: Un observable es una fuente de datos que puede emitir eventos a lo largo del tiempo. Estos eventos pueden representar cambios, actualizaciones o cualquier tipo de información que pueda ser observada.

Características clave:

-Puede emitir múltiples eventos a lo largo del tiempo.

-Puede tener múltiples observadores suscritos para recibir notificaciones de eventos.

Observadores:

Definición: Un observador es alguien que está interesado en recibir notificaciones cuando ocurren eventos en un observable. Los observadores reaccionan a los eventos emitidos por el observable.

Características clave:

- Contiene funciones (callbacks) que se ejecutan cuando se reciben eventos del observable.

- Puede haber varios observadores suscritos al mismo observable.

Suscripciones:

Definición: Una suscripción representa la conexión entre un observable y un observador. Cuando un observador se suscribe a un observable, establece una relación para recibir notificaciones de eventos emitidos por ese observable.

Características clave:

- Inicia la relación entre el observable y el observador.

- Puede ser cancelada para detener la recepción de eventos.

## Manifiesto reactivo

![Screenshot (315)](https://github.com/CristianJ23/Programacion_Reactiva_Consulta/assets/116311718/aa31b565-151b-45c8-b4ea-5042ff21f9c7)

El Manifiesto Reactivo es una declaración que define los principios fundamentales de la programación reactiva. Fue creado por un grupo de expertos en desarrollo de software que se reunieron en 2013 en la Reaktor Developer Day en Finlandia. Este manifiesto proporciona una guía y un conjunto de valores que los desarrolladores pueden seguir al adoptar enfoques reactivos en el desarrollo de sistemas.

Los sistemas construidos como sistemas reactivos son más flexibles, débilmente acoplados y escalables. Esto los hace más fáciles de desarrollar y susceptibles de cambio. Son mucho más tolerantes con el fracaso y, cuando este ocurre, lo afrontan con elegancia en lugar de desastre.

El manifiesto reactivo establece que un sistema reactivo es: 

Responsivo:el sistema responde de manera oportuna si es posible.
Los sistemas responsivos se centran en proporcionar tiempos de respuesta rápidos y consistentes, estableciendo límites superiores confiables para brindar una calidad de servicio constante.
Ademas la capacidad de respuesta significa que los problemas pueden detectarse rápidamente y abordarse de manera efectiva.

Resilientes: El sistema permanece responsivo frente a fallos. Esto es aplicable no sólo a sistemas de alta disponibilidad o de misión crítica, cualquier sistema que no sea resiliente dejará de ser responsivo después de un fallo. La resiliencia es alcanzada con replicación, contención, aislamiento y delegación. Los fallos son manejados dentro de cada componente, aislando cada componente de los demás, y asegurando así que cualquier parte del sistema pueda fallar y recuperarse sin comprometer el sistema como un todo.

Elásticos: Un sistema elástico tiene la capacidad de manejar aumentos o disminuciones en la carga de trabajo de manera eficiente y automática, incrementando o reduciendo los recursos asignados para servir dichas peticiones. No tienen puntos de contencion o cuellos de botella centralizados que congestionen o limiten el rendimiento del sistemea, resultando en la capacidad de dividir o replicar componentes y distribuir las peticiones entre ellos.

Orientados a mensajes:En lugar de tener una interacción directa y acoplada entre los componentes, estos se comunican a través de la transmisión de mensajes, esto asegura bajo acoplamiento, aislamiento y transparencia de ubicación. Estas fronteras también proporcionan los medios para delegar fallos como mensajes. El uso del intercambio de mensajes explícito posibilita la gestión de la carga, la elasticidad, y el control de flujo, gracias al modelado y monitorización de las colas de mensajes en el sistema y la aplicación de backpressure cuando sea necesario. La comunicación no bloqueante implica que los componentes pueden enviar y recibir mensajes sin necesidad de esperar de forma activa a que se complete la operación. En otras palabras, un componente puede continuar realizando otras tareas mientras espera una respuesta o un mensaje.

## Patron observer
El patrón Observer es un patrón de diseño de software que se utiliza comúnmente en el contexto de la programación reactiva en el que hay dos tipos de objetos: observadores y sujetos observables. Un observador es un objeto que observa los cambios de uno o más sujetos; un sujeto es un objeto que mantiene una lista de sus observadores.

Este patrón se centra en la definición de una relación de uno a muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus dependientes (observadores) son notificados y actualizados automáticamente.

Otro actor importante en el patron observer son los flujos de datos que se van modificando cada cierto tiempo, y que puede tener interés observar en tiempo real.

En una base de datos o un servidor, cada vez que se modifica cierto valor

En un sensor, cada vez que el valor del sensor cambia

En la localización, cada vez que el usuario se mueve y el punto de localización cambia

## Ventajas y desventajas
* Ventajas:

- La programación reactiva está diseñada para trabajar eficientemente con operaciones asíncronas, permitiendo que el código responda de manera rápida y eficiente a eventos y operaciones que pueden ocurrir en cualquier momento.

- La programación reactiva aprovecha los recursos de forma eficiente y puede escalar fácilmente para manejar un gran número de solicitudes.

-  La programación reactiva se diseña para asegurar que los sistemas estén disponibles durante los períodos de alta demanda.

- La programación reactiva se diseña para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación.

- En aplicaciones con interfaces de usuario interactivas, la programación reactiva puede mejorar la responsividad y la fluidez de la interfaz de usuario, permitiendo actualizaciones en tiempo real y eventos asincrónicos.

- La programación reactiva proporciona abstracciones que facilitan la programación concurrente sin la necesidad de gestionar manualmente la concurrencia.

* Desventajas

-  La programación reactiva puede ser más complicada que otras formas de programación. Esto significa que los desarrolladores deben tener una comprensión más profunda de la programación para poder utilizarla de forma eficaz.

- Debido a la mayor complejidad de la programación reactiva, también hay una mayor curva de aprendizaje para los desarrolladores.

- Al trabajar con flujos de datos y eventos, especialmente en sistemas de transmisión continua (streaming), puede haber un aumento en el consumo de memoria, ya que se deben almacenar los datos que fluyen a través de los flujos.

- En algunos casos, la programación reactiva puede considerarse una solución demasiado compleja para problemas simples.

## Frameworks reactivos
### Framework de Scala ->> Akka
Akka es un conjunto de herramientas y un entorno de ejecución para construir aplicaciones altamente concurrentes, distribuidas y tolerantes a fallos basadas en eventos en la JVM (Java Virtual Machine). Akka puede utilizarse tanto con Java como con Scala.
Los actores son la unidad de ejecución en Akka. Esta plataforma pretende ser un sistema reactivo. Esto quiere decir que está diseñado para reaccionar a eventos y escalar ante distintas cargas.

El modelo Actor es una abstracción que facilita la escritura de sistemas concurrentes, paralelos y distribuidos correctos.
Un actor es la unidad fundamental del sistema y engloba un estado y un comportamiento.
Cada actor tiene una dirección única en el sistema y es referenciable a través de ella. Además, la única manera que tienen los actores de comunicarse entre ellos es mediante mensajes.

Akka también se conforma ahora mismo como el núcleo de procesamiento de numerosas aplicaciones Big Data basadas en Spark (Incluso fue el framework base de comunicaciones del propio Spark en sus orígenes).

### Framework de Scala ->> Play
Play es un Framework de desarrollo web para Java y Scala. Ha sido desarrollado por Guillaume Bort como proyecto interno para su empresa Zenexity y luego liberado como Open Source.Play puede ser utilizado para construir sitios y aplicaciones web tanto en Java como en Scala comparten gran parte de la API ya que Scala puede importar y utilizar librerías de Java sin problemas.

Esta construido sobre Pekko (Play 3) y Akka (Play 2), proporciona un consumo de recursos mínimo y predecible (CPU, memoria, subprocesos) para aplicaciones altamente escalables. Este framework cumple con el manifiesto reactivo lo que significa que en Play podemos programar servicios Asíncronos adicional a los típicos servicios síncronos.

## Operadores
En programación reactiva, los operadores son funciones o construcciones que se utilizan para manipular y transformar secuencias de eventos o flujos de datos. Estos operadores permiten realizar diversas operaciones sobre los flujos de datos de manera declarativa, componiendo y transformando la información de manera eficiente y reactiva.
Los operadores en programación reactiva se dividen comúnmente en dos categorías:

### Operadores de Transformación:

- Map: Transforma cada elemento del flujo de datos aplicando una función.

- Filter: Filtra los elementos del flujo según ciertos criterios.

- FlatMap: Transforma cada elemento en otro flujo de datos, y luego aplana esos flujos en uno solo.

- Scan: Acumula los resultados de aplicar una función a los elementos sucesivos del flujo.

### Operadores de Combinación:

- Merge: Combina varios flujos en uno solo, sin garantizar el orden de los elementos.

- Concatenate: Combina varios flujos en uno solo, manteniendo el orden de los elementos.

- Zip: Combina dos o más flujos emitiendo elementos combinados en pares.

- CombineLatest: Combina los elementos más recientes de varios flujos en función de una función definida.

Cada lenguaje o plataforma puede tener sus propias implementaciones específicas de operadores reactivos.

## Ejemplos de programacion reactiva

## Ejemplo en Scala usando la libreria akka-actor = 2.6.19

```scala
import akka.actor.{Actor, ActorSystem, Props}

object SimpleActorExampleApp extends App {
  class FirstActor extends Actor {
    //El método receive especifica cómo el actor debe manejar los mensajes que recibe
    def receive: Receive = {
      case s: String => println("String: " + s)
      case i: Int    => println("Number: " + i)
    }
  }

  // Se crea una instancia de ActorSystem llamada "actor_1"
  //El ActorSystem es el contenedor que gestiona y coordina los actores.
  val system: ActorSystem = ActorSystem("actor_1")

  // Se crea una instancia del actor FirstActor utilizando actorOf y Props.
  //El segundo argumento de actorOf es el nombre del actor en el sistema
  val actor = system.actorOf(Props(classOf[FirstActor]), "simpleActor")

  // envio de mensajes a el actor creado
  println("message 1")
  actor ! "hi there"
  println("message 2")
  actor ! 42
  println("message 3")


  // cierra el sistema de actores para liberar recursos
  system.terminate()
}
```

## Ejemplo en Python usando la libreria Rx = 3.2.0

```python
import time
from rx import from_, of, operators as ops

frutas = ["pera", "manzana", "naranja"]

# Crea un observable a partir de la lista de frutas(from_(frutas))
frutasObs = from_(frutas).pipe(
    # of(item) se utiliza aquí para introducir un nuevo nivel de observabilidad
    # Para cada fruta en el observable, crea un nuevo observable que emite la fruta después de un retraso
    # of(item) se utiliza aquí para introducir un nuevo nivel de observabilidad
    ops.flat_map(lambda item: of(item).pipe(ops.delay(1)))
)

print("Voy a comprar frutas")

# Función que se llama cada vez que el observable emite una fruta
def imprimir(fruta):
    print(f"Me llegó una {fruta}")

# Suscríbete al observable. imprimir se llama cada vez que se emite una fruta.
#se suscribe al observable incluso sin crear un observador
frutasObs.subscribe(on_next=imprimir, on_completed=lambda: print("Ya realicé el pedido"))

#se imprime siguiendo la sincronia del codigo comprobando que los observables funcionan de forma asincrona
print("comprobar asincronia")

# Espera a que se emitan todas las frutas antes de cerrar el programa
time.sleep(len(frutas) + 1)
```


## Bibliografía
https://profile.es/blog/que-es-la-programacion-reactiva-una-introduccion/

https://www.reactivemanifesto.org/es

https://emanuelpeg.blogspot.com/2021/09/el-patron-observador-en-la-programacion.html#:~:text=El%20patr%C3%B3n%20Observer%20es%20un,autom%C3%A1ticamente%20cuando%20cambia%20de%20estado.

https://devexpert.io/programacion-reactiva/

https://radiomichi.com/programacion-reactiva-ventajas-y-desventa/

https://developer.lightbend.com/guides/akka-quickstart-scala/

https://decidesoluciones.es/programacion-reactivo-funcional-con-akka-y-scala-y-su-aplicacion-a-la-optimizacion-combinatoria/

https://elblogpython.com/tecnologia/definicion-y-ejemplos-de-programacion-reactiva-en-python/

https://www.genbeta.com/desarrollo/introduccion-play-framework-2-parte-i-scala

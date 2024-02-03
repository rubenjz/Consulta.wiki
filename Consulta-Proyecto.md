## Programación Reactiva

La programación reactiva es otro paradigma de programación, Su concepción y evolución se dio gracias al "Manifiesto Reactivo", este paradigma de programación tiene enfoque en el flujo de datos de manera asíncrona. La programación Reactiva viene a solucionar la necesidad de construir sistemas escalables y de alta disponibilidad.

Ventajas:
* Es un paradigma de programación que esta enfocado al flujo de datos asincrónicos por lo cual se usa en aplicaciones donde hay un gran numero de usuarios.
* Es muy útil para llevar a cabo el manejo del Big Data.
* Gran cantidad de grandes empresas usan este paradigma de programación y el aprenderlo da una ventaja o competitividad en el ámbito laboral.

Desventajas:
* Aun que este paradigma a tenido un gran crecimiento, este es muy reciente y tiene una curva de aprendizaje muy grande, lo cual lo hace difícil de aprender.
* Esta enfocado en sistemas que se trabaje con gran cantidad de datos y que se maneje con usuarios simultáneos a la vez, por lo que puede ser una complejidad innecesaria en aplicaciones pequeñas o que no necesite trabajar con lo anteriormente mencionado.

![image](https://github.com/rubenjz/Consulta/assets/116139598/4ce5afcd-81c9-4921-bb49-0849f9667040)


***

## Manifiesto Reactivo
Podemos entender el Manifiesto Reactivo como un conjunto de sistemas que tienen las siguientes características:
* Responsivos

Significa que el sistema debe tener una respuesta rápida a las peticiones del usuario.
* Resilientes

Que el sistema no deje de funcionar por la aparición de errores.
* Elásticos

El sistema debe soportar cualquier cantidad de usuarios, ya sea grande o pequeña.
* Orientados a Mensajes

No ser un sistema monolítico, donde se tenga componentes individuales y estos se comuniquen entre ellos.

![image](https://github.com/rubenjz/Consulta/assets/116139598/48940ac0-2f9d-4dd7-91bf-1c6806c5e239)

Imagen extraída de: https://www.reactivemanifesto.org/es


Al ver las características anteriores se puede ver que los Sistemas Reactivos tienen ciertas características de otros sistemas, pero estos se diferencian al trabajar con microservicios reactivos los cuales son elásticos, lo que significa que pueden ampliarse y reducirse de forma independiente sin causar una ralentización general del sistema, tienden a ser más redundantes y tolerantes a fallos, con un tiempo de inactividad mínimo o nulo.

Además de los microservicios también tenemos que es Orientados a Mensajes, esto se refiere a su capacidad para aprovechar el paso de mensajes asíncronos para definir los límites y las responsabilidades entre los componentes individuales, como los microservicios reactivos. Este enfoque basado en mensajes permite que los sistemas reactivos tengan un acoplamiento suelto, aislamiento y transparencia de ubicación. Además, permite la elasticidad, la gestión de la carga y el control del flujo mediante el paso explícito de mensajes.

***

## Patrón Observer
Este es un patrón de diseño usado para establecer una comunicación de uno a muchos objetos, lo principal que vamos a tener en este patrón es un Observable el cual en algún momento puede cambiar de estado y este cambio será reflejado notificando a unos Observadores. Algunos conceptos que pueden ayudar a entender este patrón aplicado a la programación reactiva:
* Observable

Como se va a estar trabajando con un flujo de datos, al haber un cambio el **Observable** captura estos cambios.
* Subject

Se puede decir que un subject es como un puente, el observable a través del subject envía los cambios que se realizaron a los observers.
* Observer

Este es el objeto el cual es necesario que se "subscriba" al observable para poder estar notificado cuando exista algún cambio.
* Operator

Son funciones puras que permiten manipular y transformar el flujo de datos que llega a el observer

***

## Operadores

La programación funcional potencia al paradigma de programación reactiva, llevando conceptos como funciones puras y operadores inmutables.
Profundizando un poco mas en los operadores, estos son esenciales para realizar operaciones como filtrado, mapeo, combinación y más.

Los operadores vienen a resolver problemas de una manera muy declarativa. Se usan combinaciones de operadores que facilitan hacerse una imagen mental del funcionamiento, haciendo el código mas comprensible. Estos operadores van a depender de las Librerias y Frameworks.

***

## Frameworks Reactivos
Algunos de los frameworks reactivos que existen son:
* Spring el cual es usado con el lenguaje de programación Java.

![image](https://github.com/rubenjz/Consulta/assets/116139598/80126f75-fb1c-47c0-b235-81b0ea967807)

* Play Framework (Scala/Java): Play Framework es un framework web reactivos para Java y Scala.

![image](https://github.com/rubenjz/Consulta/assets/116139598/e6ecd2af-7c9e-4616-ad7b-6fbf88163e5d)

***

Entre otros muchos, pero el que se va a usar en este proyecto es akka.
Akka ayuda a proporcionar concurrencia y evitar el mecanismo de bloqueo.

![image](https://github.com/rubenjz/Consulta/assets/116139598/9f7383c3-c01f-4811-8118-fc7a26c843e8)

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
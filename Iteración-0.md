# Iteración 0

## Diagrama de requisitos

Lo primero que hemos realizado es un análisis textual del documento del cliente sobre las funciones que debe tener su aplicación. De ese documento hemos sacado los siguientes requisitos. 

### Diagrama de requisitos v_1.0

<a href="https://gyazo.com/fcfbb9e9385177e3348f0892d09b5aa6"><img src="https://i.gyazo.com/fcfbb9e9385177e3348f0892d09b5aa6.jpg" alt="Image from Gyazo" width="1827"/></a>

Realización de la versión inicial del diagrama de requisitos de uso (Diagrama de Requisitos v_1.0), en la que incluimos los requisitos funcionales a tener en cuenta de nuestro proyecto. Este consta de los siguientes:
* Ver configuración de mesas
  * Muestra la configuración de mesas.
* Asignar una mesa a cliente y camarero
  * Al asignar la mesa al cliente se marca la mesa como ocupada.
* Cancelar la asignación de mesa
  * Si el cliente se retrasa 20 minutos, se cancela la asignación de mesa y su estado pasa a disponible.
* Anotar la comanda de los usuarios
  * Los camareros apuntan la comanda de los usuarios, teniendo a su disposición la información de los platos disponibles.
* Secuenciar estado de mesas
  * Cambio de estados de las mesas del restaurante: {Libre, Reservada, Ocupada, Pidiendo, En Espera de Comida, Servidos, Esperando la Cuenta, Pagando, En Preparación}; se almacenan todas las transacciones.
* Aviso a camarero tras la expiración del tiempo de estado
  * Se avisa a los camareros cuando el estado de una mesa expira en tiempo preestablecido.
* Guardar la hora en la que el camarero le dedica atención a los usuarios al comienzo de cada estado
  * El camarero se acerca a una mesa y automáticamente se guarda la hora en la que se le empieza a dedicar atención a los usuarios en cada uno de los estados.
* Notificar a los camareros de que los platos y la bebida están listos
  * Los cocineros avisan a los camareros cuando los platos y bebidas están disponibles para ser servidos a los clientes, en un plazo no superior a lo establecido, pasando del estado "En Espera de Comida" a "Servidos".
* Realización de estadísticas (por restaurante y ciudad, y por número de clientes en cada mesa)
  * Tiempo medio de toma de comandas
  * Tiempo medio de preparación de comidas
  * Tiempo medio de estrega de la nota
  * Tiempo medio de preparación para que la mesa quede libre
* Pago y liberación de mesa
  * Los clientes terminan de comer, piden al camarero la cuenta y el estado pasa a "Esperando la Cuenta". El camarero solicita al sistema que imprima la cuenta de la consumición, que podrá ser pagado en efectivo o tarjeta de crédito por los clientes. Una vez los clientes abandonan la mesa el camarero la prepara para los siguientes comensales (estado "En Preparación"). Cuando finaliza, devuelve la mesa al estado "Libre".

[Diagrama de requisitos v_1.0](https://i.gyazo.com/fcfbb9e9385177e3348f0892d09b5aa6.jpg)

### Diagrama de requisitos v_1.2

<a href="https://gyazo.com/c7479afcaf74af4036ff4bd6349eccfc"><img src="https://i.gyazo.com/c7479afcaf74af4036ff4bd6349eccfc.jpg" alt="Image from Gyazo" width="1825"/></a>

Realización de la segunda versión del diagrama de requisitos del proyecto (Diagrama de requisitos v_1.2), en la que se incluyen dos nuevos requisitos, descritos a continuación:
* Aprovisionar el almacén cuando se hace una previsión de las comidas
  * Se realiza una previsión de comidas a realizar, y al determinar los ingredientes necesarios se aprovisiona el almacén en base a nuestra previsión, actualizando la base de datos (también para las bebidas).
* Actualizar el stock del almacén al preparar un plato
  * Cuando las reservas de un determinado ingrediente caen por debajo de un determinado umbral de calidad, el sistema lanza una alarma a Almacén para que aprovisione más ingredientes.

[Diagrama de requisitos v_1.2](https://i.gyazo.com/c7479afcaf74af4036ff4bd6349eccfc.jpg)

### Diagrama de requisitos v_1.3 Final

<a href="https://gyazo.com/c381bd6797651dc9ae1fa171f7a06de5"><img src="https://i.gyazo.com/c381bd6797651dc9ae1fa171f7a06de5.jpg" alt="Image from Gyazo" width="1825"/></a>

Versión final del diagrama de requisitos del proyecto (Diagrama de requisitos v_1.3 Final), en la que se incluye un último requisito al diagrama:
* Autenticarse
  * Como van a acceder varios tipos de usuarios al sistema y cada uno debe tener unas funciones específicas, será necesario un control de autentificación que les permita acceder a la parte del sistema que necesitan.

[Diagrama de requisitos v_1.3](https://i.gyazo.com/c381bd6797651dc9ae1fa171f7a06de5.jpg)


Los requisitos finales que hemos recogido son:

<a href="https://gyazo.com/d58882afdb6f58cf52060893cbc56fb6"><img src="https://i.gyazo.com/d58882afdb6f58cf52060893cbc56fb6.png" alt="Image from Gyazo" width="1120"/></a>

En esta tabla se incluyen la lista de requisitos final, con el número asignado a cada de uno de los mismos en base a un estándar (REQ###, donde ### representa la numeración del requisito en la lista), seguidos cada uno de ellos de una descripción en la que se remarca el objetivo a cumplir por cada requisito.

[Requisitos finales](https://i.gyazo.com/d58882afdb6f58cf52060893cbc56fb6.png)

## Casos de uso global

### Diagrama de casos de uso global v_1.0

<a href="https://gyazo.com/1847cb11b680fc715fad50645259304f"><img src="https://i.gyazo.com/1847cb11b680fc715fad50645259304f.jpg" alt="Image from Gyazo" width="1069"/></a>

[Diagrama de caso de usos global v_1.0](https://i.gyazo.com/1847cb11b680fc715fad50645259304f.jpg)

### Diagrama de casos de uso global v_1.1

<a href="https://gyazo.com/c7687fc55d1161f7f17d5f00b86d6b1f"><img src="https://i.gyazo.com/c7687fc55d1161f7f17d5f00b86d6b1f.jpg" alt="Image from Gyazo" width="1131"/></a>

[Diagrama de caso de usos global v_1.1](https://i.gyazo.com/c7687fc55d1161f7f17d5f00b86d6b1f.jpg)

### Diagrama de casos de uso global v_1.2


<a href="https://gyazo.com/4e673201ee825953e99034f91d29b58f"><img src="https://i.gyazo.com/4e673201ee825953e99034f91d29b58f.jpg" alt="Image from Gyazo" width="1349"/></a>

[Diagrama de caso de usos global v_1.2](https://i.gyazo.com/4e673201ee825953e99034f91d29b58f.jpg)

## Diagrama de casos de uso global v_1.4 Final

<a href="https://gyazo.com/10e475e5830235036422f07a2ff0256b"><img src="https://i.gyazo.com/10e475e5830235036422f07a2ff0256b.jpg" alt="Image from Gyazo" width="1197"/></a>

[Diagrama de caso de usos global v_1.4](https://i.gyazo.com/10e475e5830235036422f07a2ff0256b.jpg)

<a href="https://gyazo.com/92f4af239f7ae27113d30f3e14d63f18"><img src="https://i.gyazo.com/92f4af239f7ae27113d30f3e14d63f18.png" alt="Image from Gyazo" width="944"/></a>

[Casos de uso finales](https://i.gyazo.com/92f4af239f7ae27113d30f3e14d63f18.png)
## Estimacion 

<a href="https://gyazo.com/d904ed871f1df8e62735360124d9de33"><img src="https://i.gyazo.com/d904ed871f1df8e62735360124d9de33.png" alt="Image from Gyazo" width="1030"/></a>

[Estimacion final](https://i.gyazo.com/d904ed871f1df8e62735360124d9de33.png)

Cada tarea será desempeñada por dos personas, las iteraciones principales (aquellas con prioridad 1 a 6) tienen una carga de trabajo de 73 horas con lo cual para finalizarlo en la fecha prevista (23 noviembre) se necesita una media de horas de trabajo semanales por cada grupo de empleados de 10 horas. Cada trabajador tendra un salario hora de 18 euros.

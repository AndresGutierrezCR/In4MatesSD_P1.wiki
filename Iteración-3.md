# Iteración 3

En esta iteración se va a desarrollar el tercer caso de uso: Cancelar una reserva

### Documento Resumen de la Iteración 3

[Documento Resumen Iteración 3](https://drive.google.com/file/d/1iMv0YfK8PctOX-X7Iu5-1K3BWvtXLIIH/view?usp=sharing)

## Requisitos

El jefe de sala tiene a su disposición una pantalla donde aparecen las distintas reservas de mesas que se han realizado para ese día. Desde esa pantalla se podrá seleccionar la reserva deseada y pulsando el botón de cancelar realizar la eliminación de la reserva.

## Análisis

### Diagrama de analisis de la iteracion 3 V1.0.0

<a href="https://gyazo.com/2d03c0dd65af41fdcd58613dc6855a8e"><img src="https://i.gyazo.com/2d03c0dd65af41fdcd58613dc6855a8e.jpg" alt="Image from Gyazo" width="676"/></a>

La interfaz IU_P_CancelarReserva se comunica con la funcionalidad de controlReservas, la cual muestra los datos recibidos de la base de datos BBDD_Reservas.

### Diagrama de secuencia de la iteracion 3 V1.0.0

<a href="https://gyazo.com/64cb6341e99569c20210e6165de3b273"><img src="https://i.gyazo.com/64cb6341e99569c20210e6165de3b273.jpg" alt="Image from Gyazo" width="373"/></a>

El Jefe de Sala solicita eliminar una reserva, y el sistema devuelve que la reserva se borró con éxito.

### Diagrama de secuencia alternativo de la iteracion 3 V1.0.0

<a href="https://gyazo.com/eaed38327576572ca8572c43a2ab9ca3"><img src="https://i.gyazo.com/eaed38327576572ca8572c43a2ab9ca3.jpg" alt="Image from Gyazo" width="387"/></a>

El Jefe de Sala solicita eliminar una reserva, y el sistema devuelve un error a la hora de borra la reserva.

### Diagrama de comunicación de la iteracion 3 V1.0.0

<a href="https://gyazo.com/f640e3adbc1866479829dc8b0a2f8713"><img src="https://i.gyazo.com/f640e3adbc1866479829dc8b0a2f8713.jpg" alt="Image from Gyazo" width="1046"/></a>

El Jefe de Sala selecciona la reserva que se dispone a eliminar, si todo va bien los datos de dicha reserva se envían a controlReservas y esta funcionalidad elimina los datos correspondientes de la base de datos de reservas de mesas. Finalmente el Jefe de Sala recibe una confirmación visual de que la reserva se ha borrado correctamente.

### Diagrama de comunicación alternativo de la iteracion 3 V1.0.0

<a href="https://gyazo.com/d257d5e4aa6353cf1b0bcf1fccb0ff9e"><img src="https://i.gyazo.com/d257d5e4aa6353cf1b0bcf1fccb0ff9e.jpg" alt="Image from Gyazo" width="1145"/></a>

El Jefe de Sala selecciona la reserva que se dispone a eliminar, si todo va bien los datos de dicha reserva se envían a controlReservas pero no consigue eliminar los datos correspondientes de la base de datos de reservas de mesas. Finalmente el Jefe de Sala recibe una confirmación visual de que la reserva no ha podido ser borrada.
## Diseño

### Diagrama de clases de la iteracion 3 V1.0.0

<a href="https://gyazo.com/fc40d79e07cab4dd215b01e76bd4bc99"><img src="https://i.gyazo.com/fc40d79e07cab4dd215b01e76bd4bc99.jpg" alt="Image from Gyazo" width="1694"/></a>

En el paquete de Presentación tendremos las interfaces IU_AsigMesa, IU_VerReservas, e IU_VerConfMesas.
En el paquete de Dominio tendremos las clases Reserva, Mesa y la clase de enumeración de esta última, Estados.
En el paquete de Persistencia tendremos las clases de GestorReserva y GestorMesa, con su Agente común.

### Diagrama de secuencia de la iteracion 3 V1.0.0

<a href="https://gyazo.com/359c4ca80c9e2ddf12d167dc5a2d1a56"><img src="https://i.gyazo.com/359c4ca80c9e2ddf12d167dc5a2d1a56.jpg" alt="Image from Gyazo" width="1295"/></a>

Se selecciona una reserva creada previamente y se da a cancelar, aplicando la función "eliminar" sobre dicha reserva, borrando los datos de la misma, actualizando el estado de la mesa (ahora desasignada) a LIBRE en la base de datos de mesas y devolviendo una confirmación de eliminación de reserva.

### Tablas de la iteracion 2 V1.0.0

No se ha añadido ninguna nueva tabla a la BBDD.

### Panel de la iteracion 3 V1.0.0

<a href="https://gyazo.com/e46edd45df67bdd9589495b0558a626e"><img src="https://i.gyazo.com/e46edd45df67bdd9589495b0558a626e.png" alt="Image from Gyazo" width="1234"/></a>

Tabla con los datos de las reservas correspondientes a las mesas reservadas con la opción de ser canceladas una vez seleccionadas si se pulsa el botón "Cancelar Reserva".

## Implementación

### Presentacion

<a href="https://gyazo.com/ce35d42f3dcbe19dfac18da7e33d86f3"><img src="https://i.gyazo.com/ce35d42f3dcbe19dfac18da7e33d86f3.png" alt="Image from Gyazo" width="2384"/></a>

Panel que contiene una tabla con los datos de las reservas correspondientes a las mesas reservadas con la opción de ser canceladas una vez seleccionadas si se pulsa el botón "Cancelar".

### Dominio

No se añade ninguna clase nueva.

### Persistencia

No se añade ninguna clase nueva.
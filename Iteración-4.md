# Iteración 4

En esta iteración se va a desarrollar el cuarto caso de uso: Cambiar estado mesa.

### Documento Resumen de la Iteración 4

[Documento Resumen Iteración 4](https://drive.google.com/file/d/1hvzEtZMXO0XEkP4A9ioMjUF3b9I7GaO1/view?usp=sharing)

## Requisitos

El camarero podrá acceder a una interfaz desde la cual podrá tener acceso a las distintas mesas con los distintos estados en las que estas se pueden encontrar, aparecerá a su vez por que estados ya ha pasado la mesa, en que estado se encuentra actualmente y se podrá cambiar a los siguientes estados si el camarero así lo cree oportuno.

## Análisis

### Diagrama de analisis de la iteracion 4 V1.0.0

<a href="https://gyazo.com/4b7609067bc16f3720c4abb5031e2c40"><img src="https://i.gyazo.com/4b7609067bc16f3720c4abb5031e2c40.jpg" alt="Image from Gyazo" width="714"/></a>

La interfaz IU_EstadoMesas se comunica con la funcionalidad de ControlMesas y esta a su vez recoge y comunica datos de la base de datos BBDD_Mesas.

### Diagrama de secuencia de la iteracion 4 V1.0.0

<a href="https://gyazo.com/af1244537fa3544e212b5a74b2dc9aca"><img src="https://i.gyazo.com/af1244537fa3544e212b5a74b2dc9aca.jpg" alt="Image from Gyazo" width="358"/></a>

El Camarero selecciona la interfaz y puede visualizar el estado de las mesas, tras lo cual puede efectuar correctamente un cambio en el estado de cualquiera de las mesas.

### Diagrama de secuencia alternativo de la iteracion 4 V1.0.0

<a href="https://gyazo.com/d34adf1a250b0d0d0ca1b7fbff9f9fba"><img src="https://i.gyazo.com/d34adf1a250b0d0d0ca1b7fbff9f9fba.jpg" alt="Image from Gyazo" width="378"/></a>

El Camarero selecciona la interfaz y puede visualizar el estado de las mesas, tras lo cual puede intentar cambiar el estado de las mesas pero surge un error que le impide realizar la acción.

### Diagrama de comunicación de la iteracion 4 V1.0.0

<a href="https://gyazo.com/962f6710541ca227766b1316ec87d8dd"><img src="https://i.gyazo.com/962f6710541ca227766b1316ec87d8dd.jpg" alt="Image from Gyazo" width="1143"/></a>

El Camarero pulsa en un nuevo estado que es enviado al sistema para ser actualizado, devolviendo una conformación positiva en caso de que los cambios se apliquen correctamente.

### Diagrama de comunicación alternativo de la iteracion 4 V1.0.0

<a href="https://gyazo.com/a1623f0a9bf6967f8ea84baa1779502f"><img src="https://i.gyazo.com/a1623f0a9bf6967f8ea84baa1779502f.jpg" alt="Image from Gyazo" width="1044"/></a>

El Camarero pulsa en un nuevo estado que es enviado al sistema pero no logra actualizarse correctamente y al Camarero se le devuelve un mensaje de error al actualizar el estado.

## Diseño

### Diagrama de clases de la iteracion 4 V1.0.0

<a href="https://gyazo.com/7fd27958b77dde4f702c1d2b32dee0be"><img src="https://i.gyazo.com/7fd27958b77dde4f702c1d2b32dee0be.jpg" alt="Image from Gyazo" width="1512"/></a>

En el paquete de presentación tenemos las interfaces IU_VerReservas, IU_AsigmMesa, IU_VerConfMesas, IU_P_EstadoPorMesa, e IU_EstadoMesas.
En el paquete de dominio tenemos las clases Reserva, Mesa y Estados.
En el paquete de persistencia tenemos las clases GestorReserva y GestorMesa, con un Agente común.

### Diagrama de secuencia de la iteracion 4 V1.0.0

<a href="https://gyazo.com/802979babcd7c4dd69baf299b07d30ee"><img src="https://i.gyazo.com/802979babcd7c4dd69baf299b07d30ee.jpg" alt="Image from Gyazo" width="1008"/></a>

El Camarero selecciona un estado para una mesa, y este se actualiza en la base de datos de Mesas gracias al gestor de mesas y la función "modificar" del Agente, tras lo cual el Camarero podrá ver como se ha producido el cambio de estado de la mesa.

### Tablas de la iteracion 4 V1.0.0

No se ha añadido ninguna nueva tabla a la BBDD.

### Panel de la iteracion 4 V1.0.0

<a href="https://gyazo.com/01c9e01feb1b519cba9778f4f4f8a984"><img src="https://i.gyazo.com/01c9e01feb1b519cba9778f4f4f8a984.png" alt="Image from Gyazo" width="1974"/></a>

Panel con los diferentes estados de las mesas (un botón para cada uno).

<a href="https://gyazo.com/ad755bd1dafd1742972035186c5d701b"><img src="https://i.gyazo.com/ad755bd1dafd1742972035186c5d701b.png" alt="Image from Gyazo" width="2206"/></a>

Panel de estados de mesas en el que se agrupan los paneles de estados para cada una de las mesas del restaurante.

## Implementación

### Presentacion

<a href="https://gyazo.com/69184e1ad039cb8afac4cbd1af9b1084"><img src="https://i.gyazo.com/69184e1ad039cb8afac4cbd1af9b1084.png" alt="Image from Gyazo" width="2074"/></a>

Panel de estados de mesas en el que se agrupan los paneles de estados para cada una de las mesas del restaurante, con el numero de mesa sobre cada uno de los paneles generados.

### Dominio

No se añade ninguna clase nueva.

### Persistencia

No se añade ninguna clase nueva.
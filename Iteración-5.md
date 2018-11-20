# Iteración 5

En esta iteración se va a desarrollar el quinto caso de uso: Guardar la hora inicio nuevo estado.

### Documento Resumen de la Iteración 5

[Documento Resumen Iteración 5](https://drive.google.com/file/d/1CX11af_Aj02_nkXMvUwIS7ZtWoEAC3pR/view?usp=sharing)

## Requisitos

El sistema registrara en la base de datos de manera automática la hora en la que se produce un cambio en el estado de una mesa.

## Análisis

### Diagrama de analisis de la iteracion 5 V1.0.0

<a href="https://gyazo.com/f05cd0be6e8688f3a46ab5222168abfb"><img src="https://i.gyazo.com/f05cd0be6e8688f3a46ab5222168abfb.png" alt="Image from Gyazo" width="746"/></a>

La interfaz IU_EstadoMesas se comunica con la funcionalidad ControlMesas para el acceso a la información de la base de datos de mesas (BBDD_Mesas).

### Diagrama de secuencia de la iteracion 5 V1.0.0

<a href="https://gyazo.com/63737af3be3c87c0523482db20015aba"><img src="https://i.gyazo.com/63737af3be3c87c0523482db20015aba.jpg" alt="Image from Gyazo" width="351"/></a>

En la interfaz de estados de mesas el Camarero cambia de estado la mesa y el sistema registra y devuelve la fecha y hora del último cambio de estado.

### Diagrama de secuencia alternativo de la iteracion 5 V1.0.0

<a href="https://gyazo.com/3a4902a60e76e36cc997c81bc0258e0c"><img src="https://i.gyazo.com/3a4902a60e76e36cc997c81bc0258e0c.png" alt="Image from Gyazo" width="320"/></a>

En la interfaz de estados de mesas el Camarero cambia de estado la mesa pero el sistema falla a la hora de actualizar el tiempo del último cambio de estado.

### Diagrama de comunicación de la iteracion 5 V1.0.0

<a href="https://gyazo.com/3a3fb0a698c43f6fc462ac5e6afabc5b"><img src="https://i.gyazo.com/3a3fb0a698c43f6fc462ac5e6afabc5b.png" alt="Image from Gyazo" width="1167"/></a>

El Camarero pulsa el botón de un estado diferente al estado actual y el sistema registra la hora a la cual se produce el cambio.

### Diagrama de comunicación alternativo de la iteracion 5 V1.0.0

<a href="https://gyazo.com/2c32369473fefb34074e81dba3531cde"><img src="https://i.gyazo.com/2c32369473fefb34074e81dba3531cde.png" alt="Image from Gyazo" width="1155"/></a>

El Camarero pulsa el botón de un estado diferente al estado actual pero el sistema falla y no registra la hora a la cual se produce el cambio.

## Diseño

### Diagrama de clases de la iteracion 5 V1.0.0

<a href="https://gyazo.com/d61ce956e5c4151d29ec91f27275d17c"><img src="https://i.gyazo.com/d61ce956e5c4151d29ec91f27275d17c.jpg" alt="Image from Gyazo" width="1576"/></a>

En el paquete de presentación tenemos las interfaces IU_EstadoMesas, IU_P_EstadoPorMesa, IU_VerConfMesas, IU_AsigMesa, e IU_VerReservas.
En el paquete de dominio tenemos las clases Mesa, Reserva y Estados.
En el paquete de persistencia tenemos las clases de GestorMesa y GestorReserva, con un Agente común.

### Diagrama de secuencia de la iteracion 5 V1.0.0

<a href="https://gyazo.com/c150691d618cd0fedadd83dfeeb775c6"><img src="https://i.gyazo.com/c150691d618cd0fedadd83dfeeb775c6.jpg" alt="Image from Gyazo" width="1013"/></a>

El Camarero selecciona un estado en la interfaz de estados de mesas, para lo cual se actualiza el estado de la mesa correspondiente a dicho panel y se devuelve una confirmación visual de que se ha cambiado el estado y se ha registrado la fecha y hora del evento.

### Tablas de la iteracion 5 V1.0.0

No se ha añadido ninguna nueva tabla a la BBDD.

### Panel de la iteracion 5 V1.0.0

No se ha añadido ninguna nueva interfaz para esta iteración.

### Documento cambios realizados para el desarrollo Iteración 5

[Documento Cambios Iteración 5](https://drive.google.com/file/d/1-QQVMKW5r9Ds6PwR52kW_CWVQF0njQit/view?usp=sharing)

## Implementación

### Presentacion

No hay interfaz para esta iteración.

### Dominio

No se añaden clases en esta iteración.

### Persistencia

No se añaden clases en esta iteracion.
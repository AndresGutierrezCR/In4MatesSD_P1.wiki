# Iteración 1

En esta iteración se va a desarrollar el primer caso de uso: Ver configuracion de mesas

## Requisitos

El jefe de sala tiene a su disposición una pantalla donde aparecen los tres turnos que hay por comida y por cena, con una configuración de mesas de 2, 4 y 6 comensales. 

## Análisis

### Diagrama de analisis de la iteracion 1 V1.0.0

<a href="https://gyazo.com/b8fbcbb6861753b98b98272167603831"><img src="https://i.gyazo.com/b8fbcbb6861753b98b98272167603831.jpg" alt="Image from Gyazo" width="661"/></a>

### Diagrama de comunicación de la iteracion 1 V1.0.0

<a href="https://gyazo.com/ee24e7bc0ad83a0fc8093d5ba58288ec"><img src="https://i.gyazo.com/ee24e7bc0ad83a0fc8093d5ba58288ec.jpg" alt="Image from Gyazo" width="1078"/></a>

### Diagrama de comunicación alternativo de la iteracion 1 V1.0.0

<a href="https://gyazo.com/1568f7ca1409627c9b03aa5b775f24ff"><img src="https://i.gyazo.com/1568f7ca1409627c9b03aa5b775f24ff.jpg" alt="Image from Gyazo" width="1183"/></a>

### Diagrama de secuencia de la iteracion 1 V1.0.0

<a href="https://gyazo.com/c38f7544cef71190a46347b0e63f095d"><img src="https://i.gyazo.com/c38f7544cef71190a46347b0e63f095d.jpg" alt="Image from Gyazo" width="443"/></a>

### Diagrama de secuencia alternativo de la iteracion 1 V1.0.0

<a href="https://gyazo.com/7e174092674f69ed4b9b808d50d143cf"><img src="https://i.gyazo.com/7e174092674f69ed4b9b808d50d143cf.jpg" alt="Image from Gyazo" width="353"/></a>

## Diseño

### Diagrama de clases de la iteracion 1 V1.0.0

<a href="https://gyazo.com/8cfddeb7d21bdbc85171989fd8714051"><img src="https://i.gyazo.com/8cfddeb7d21bdbc85171989fd8714051.jpg" alt="Image from Gyazo" width="1419"/></a>

### Tablas de la iteracion 1 V1.0.0

<a href="https://gyazo.com/897a905d4c37a26e81dffda9c8d64a2a"><img src="https://i.gyazo.com/897a905d4c37a26e81dffda9c8d64a2a.png" alt="Image from Gyazo" width="156"/></a>

## Implementación

### Presentacion

### Dominio

#### Clase Mesa

package org.ReservaMesas.Dominio;

import org.ReservaMesas.Persistencia.GestorMesa;

public class Mesa {
	
	private int idMesa;
	private int comensales;
	private Estados estado;
	
	private GestorMesa gestorMesa;
	
	public Mesa() {
		this.gestorMesa= new GestorMesa();
	}
	
	public Mesa(int idMesa, int comensales, Estados estado) {
		this.idMesa=idMesa;
		this.comensales=comensales;
		this.estado=estado;
		this.gestorMesa= new GestorMesa();
	}

	public int getIdMesa() {
		return idMesa;
	}

	public void setIdMesa(int idMesa) {
		this.idMesa = idMesa;
	}

	public int getComensales() {
		return comensales;
	}

	public void setComensales(int comensales) {
		this.comensales = comensales;
	}

	public Estados getEstado() {
		return estado;
	}

	public void setEstado(Estados estado) {
		this.estado = estado;
	}
	
	public GestorMesa getGestorMesa() {
		return gestorMesa;
	}
	
	
	public void eliminar() {
		gestorMesa.delete(this);
	}
	
	public void modificar() {
		gestorMesa.update(this);
	}
	
	public void insertar() {
		gestorMesa.insert(this);
	}
	
	public void leer() {
		gestorMesa.read(this);
	}
	
	public void leerTodo() {
		gestorMesa.readAll();
	}
	

}

#### Enumerado Estados

package org.ReservaMesas.Dominio;

public enum Estados {
	
	LIBRE, 
	RESERVADA,
	OCUPADA,
	PIDIENDO,
	ESPERA_COMIDA,
	SERVIDOS,
	ESPERA_CUENTA,
	PAGANDO,
	PREPARACION

}

### Persistencia
# Iteración 6

En esta iteración se va a desarrollar el sexto caso de uso: Autenticarse.

### Documento Resumen de la Iteración 6

[Documento Resumen Iteración 6](https://drive.google.com/file/d/1GAmDUrsdg0Kq4FA2PRvmiBeluA7IYPl-/view?usp=sharing)

## Requisitos

Los usuarios que accedan al sistema deben autenticarse mediante el uso de un nombre de usuario y una contraseña que se encontraran almacenados previamente en la base de datos.

## Análisis

### Diagrama de analisis de la iteracion 6 V1.0.0

<a href="https://gyazo.com/4417571025e4ef7912bf4f1f972df9c7"><img src="https://i.gyazo.com/4417571025e4ef7912bf4f1f972df9c7.png" alt="Image from Gyazo" width="746"/></a>

La interfaz IU_Autenticación se comunica con la funcionalidad de Gestor_Login y a su vez accede a los datos de la base de datos de usuarios registrados (empleados).

### Diagrama de secuencia de la iteracion 6 V1.0.0

<a href="https://gyazo.com/3433e1fc0453213cf9db35c306fbfb82"><img src="https://i.gyazo.com/3433e1fc0453213cf9db35c306fbfb82.png" alt="Image from Gyazo" width="379"/></a>

El usuario envia datos de login y si son correctos se muestra una confirmación de validez y permite el acceso al programa.

### Diagrama de secuencia alternativo de la iteracion 6 V1.0.0

<a href="https://gyazo.com/34959b11e672a1b54026987b92edac5d"><img src="https://i.gyazo.com/34959b11e672a1b54026987b92edac5d.png" alt="Image from Gyazo" width="442"/></a>

El usuario envia datos de login pero si son incorrectos se muestra una ventana de "error al introducir datos, datos incorrectos" y de deniega el acceso al programa.

### Diagrama de comunicación de la iteracion 6 V1.0.0

<a href="https://gyazo.com/ae4ea05b2d1c458b03a10a95885255ee"><img src="https://i.gyazo.com/ae4ea05b2d1c458b03a10a95885255ee.png" alt="Image from Gyazo" width="1076"/></a>

El usuario introduce datos de login en la interfaz de LogIn, que los envía para ser contrastados con los existentes en la base de datos de usuarios, y si coinciden con un usuario registrado se le permite el acceso.

### Diagrama de comunicación alternativo de la iteracion 6 V1.0.0

<a href="https://gyazo.com/c2f6faa22f4bb30de50e856d17d13063"><img src="https://i.gyazo.com/c2f6faa22f4bb30de50e856d17d13063.png" alt="Image from Gyazo" width="1097"/></a>

El usuario introduce datos de login en la interfaz de LogIn, que los envía para ser contrastados con los existentes en la base de datos de usuarios, y si no coinciden con un usuario registrado se le deniega el acceso.

## Diseño

### Diagrama de clases de la iteracion 6 V1.0.0

<a href="https://gyazo.com/06c1bd03cbfa0dbc3685bfcc709a5cb2"><img src="https://i.gyazo.com/06c1bd03cbfa0dbc3685bfcc709a5cb2.png" alt="Image from Gyazo" width="1180"/></a>

En el paquete de presentación tenemos la interfaz IU_Autenticacion.
En el paquete de dominio tenemos la clase Usuario, con los datos más importantes del mismo (Nombre, Contraseña y Tipo).
En el paquete de persistencia tenemos la clase GestorAutenticacion justo con su Agente. 

### Diagrama de secuencia de la iteracion 6 V1.0.0

<a href="https://gyazo.com/fe3dbfa02703b1f1b91296e641641830"><img src="https://i.gyazo.com/fe3dbfa02703b1f1b91296e641641830.jpg" alt="Image from Gyazo" width="1143"/></a>

El usuario escribe un nombre de usuario registrado y una contraseña, que se envían y contrastan con datos existentes para confirmar o denegar el acceso al programa para el usuario que introduce los datos de login.

### Diagrama de clases de la iteracion 6 V1.1.0 Final

<a href="https://gyazo.com/0a88b6c68ced59ee100703eec848b48c"><img src="https://i.gyazo.com/0a88b6c68ced59ee100703eec848b48c.png" alt="Image from Gyazo" width="1180"/></a>

En el paquete de presentación tenemos la interfaz IU_Autenticacion.
En el paquete de dominio tenemos la clase Usuario, con los datos más importantes del mismo (Nombre, Contraseña y Tipo).
En el paquete de persistencia tenemos la clase GestorAutenticacion justo con su Agente.
Se añaden nuevas funcionalidades dentro de la clase Usuario para esta versión final del Diagrama de Clases de la iteración 6.

### Documento cambios realizados para el desarrollo Iteración 6

[Documento Cambios Iteración 6](https://drive.google.com/file/d/1Sqyfce8Uf-YiwO6r7x-XQth29z8l6ZRN/view?usp=sharing)

### Panel de la iteracion 6 V1.0.0

<a href="https://gyazo.com/cfcca0ab8ae9455adaf2065b89d0a724"><img src="https://i.gyazo.com/cfcca0ab8ae9455adaf2065b89d0a724.jpg" alt="Image from Gyazo" width="904"/></a>

Boceto de ventana correspondiente a la Autenticación del programa por parte de los usuarios. Presenta los campos para Usuario, Contraseña, y un botón con el texto "Entrar" para verificar los datos y acceder al programa.

## Implementación

### Presentacion

<a href="https://gyazo.com/6b9c0139135e8045f1b305801ae2fa62"><img src="https://i.gyazo.com/6b9c0139135e8045f1b305801ae2fa62.png" alt="Image from Gyazo" width="930"/></a>

Ventana correspondiente a la Autenticación del programa por parte de los usuarios. Presenta los campos para Nombre de Usuario, Contraseña, y un botón de acceso con el texto "Entrar".

### Dominio

#### Clase Usuario

Clase usuario para la generacion de objetos de tipo usuario, para su creacion primero declaramos los distintos atributos y creamos un constructor vacio y otro con todos los atributos, a su vez creamos los distintos getters y setters.

package org.Autenticacion.Dominio;

import org.Autenticacion.Persistencia.GestorUsuario;

public class Usuario {

	private String nombre;
	private String password;
	private String tipo;
	
	private GestorUsuario gestorUsuario;
	
	public Usuario() {
		this.gestorUsuario=new GestorUsuario();
	}
	
	public Usuario(String nombre,String password,String tipo) {
		this.gestorUsuario= new GestorUsuario();
		this.nombre=nombre;
		this.password=password;
		this.tipo=tipo;
	}

	public String getNombre() {
		return nombre;
	}

	public void setNombre(String nombre) {
		this.nombre = nombre;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

	public String getTipo() {
		return tipo;
	}

	public void setTipo(String tipo) {
		this.tipo = tipo;
	}

	public GestorUsuario getGestorUsuario() {
		return gestorUsuario;
	}
	
	
	public void eliminar () {
		gestorUsuario.delete(this);
	}
	
	public boolean leer() {
		return gestorUsuario.read(this);
	}
	
	public void leerTodo() {
		gestorUsuario.readAll();
	}
	
	public void modificar() {
		gestorUsuario.update(this);
	}
	
	public void insertar() {
		gestorUsuario.insert(this);
	}
	
	
	
}

### Persistencia

#### Clase Gestor Autenticacion

El gestor de autenticacion nos servira de intermediario ente el agente de la base de datos y la capa de dominio, para ello crearemos una lista de usuarios donde se recogeran los distintos usuarios que esten registrados en la BBDD, este gestor nos permitira, añadir, leer, eliminar y modificar usuarios en nuestra BBDD.

package org.Autenticacion.Persistencia;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import org.Autenticacion.Dominio.Usuario;



public class GestorUsuario {

	
	private ArrayList <Usuario> listaUsuarios;
	
	public GestorUsuario() {
		this.listaUsuarios=new ArrayList<Usuario>();
	}
	
	public ArrayList<Usuario> getListaUsuarios() {
		return this.listaUsuarios;
	}
	
	public void delete(Usuario usuario) {
		try {
			Agente.getAgente().modificar("DELETE FROM usuarios WHERE nombre = '"+usuario.getNombre()+"'");
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
	
	public void update(Usuario usuario) {
		try {
			Agente.getAgente().modificar("UPDATE usuarios SET nombre='"+usuario.getNombre()+"', "
					+ "pass='"+usuario.getPassword()+"', tipo='"+usuario.getTipo()+"'"
							+ " WHERE nombre = "+usuario.getNombre()+" AND pass='"+usuario.getPassword()+"' AND "
									+ "tipo='"+usuario.getTipo()+"'");
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
	
	public void insert(Usuario usuario) {
		try {
			Agente.getAgente().modificar("INSERT INTO usuarios VALUES ('"+usuario.getNombre()+"',"
					+ "'"+usuario.getPassword()+"','"+usuario.getTipo()+"')");
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

	
	public boolean read(Usuario usuario) {
		ResultSet resultado;
		boolean existe=false;
		try {
			resultado=Agente.getAgente().leer("SELECT * FROM usuarios WHERE nombre='"+usuario.getNombre()+"'"
					+ " AND pass='"+usuario.getPassword()+"'");
			
			
			
			while(resultado.next()) {
				existe=true;
				usuario.setNombre(resultado.getString(1));
				usuario.setPassword(resultado.getString(2));
				usuario.setTipo(resultado.getString(3));
				
			}
			
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return existe;
	}
	
	public void readAll() {
	ResultSet resultado;
		
		try {
			resultado = Agente.getAgente().leer("SELECT * FROM usuarios");
			Usuario usuario;
			
			while (resultado.next()){
				
				usuario=new Usuario(resultado.getString(1),resultado.getString(2),resultado.getString(3));
				listaUsuarios.add(usuario);
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
	
}
## **Requisitos funcionales**

### 1.  Requisitos Funcionales

### 2. Requisitos de Información
@startuml
!theme plain
top to bottom direction
skinparam linetype ortho

class Categoria {
  nombre
}

class Producto {
  nombre
  descripcion
  precio
  esOferta
  estado
}

class Menu {
  nombre
  descripcion
  precio
  esOferta
  estado
}

class Ingrediente {
  nombre
  descripcion
  estado
}

class Cliente {
  nombre
  email
  telefono
  puntos
}

class Empleado {
  nombre
  email
  telefono
}

class Rol {
  nombre
}

class Establecimiento {
  direccion
  horario
  informacion
  telefono
}

class Pedido {
  fecha
  estado
  total
  direccion
  aDomicilio
  paraLlevar
}

class DetallePedido {
  cantidad
  precioUnitario
}

' Relaciones
Categoria "1" -- "0..*" Producto
Menu "1" -- "0..*" Producto
Pedido "1" -- "1..*" DetallePedido
DetallePedido "*" -- "1" Producto
Cliente "1" -- "0..*" Pedido
Empleado "1" -- "0..*" Pedido
Empleado "0..*" -- "0..*" Rol
Producto "0..*" -- "0..*" Ingrediente

@enduml


### 3. Requisitos de tecnología
A continuación se detallan los requisitos de tecnología utilizados:

#### Lenguaje de Programación
- **Java 21**: El lenguaje de programación utilizado para el desarrollo del sistema web.

#### Frameworks
- **Spring Framework 6**: Framework utilizado para el desarrollo de aplicaciones Java, estructurando el sistema de manera eficiente.
- **Vaadin 24**: Framework para la creación de interfaces de usuario web modernas basado en Java.

#### Herramientas de Gestión de Proyecto
- **Apache Maven**: Herramienta para la gestión de proyectos y dependencias en Java.
- **Render**: Plataforma en la nube de Amazon para el despliegue y gestión de aplicaciones web.

#### Base de Datos
- **Tipo**: Relacional
- **Herramienta**: PostgreSQL (sistema de gestión de bases de datos).

#### Herramientas de Gestión
- **GitHub**: Herramienta utilizada para la colaboración en el código y control de versiones.
- **Projects de GitHub**: Herramienta para la gestión del tiempo y los recursos del proyecto.
- **Wiki de GitHub**: Plataforma utilizada para la gestión de la documentación del proyecto.

### 4. Reglas de negocio

## **Requisitos no funcionales**: 

### 1. Requisitos No Funcionales de Seguridad

* El sistema debe garantizar la confidencialidad de los datos de los usuarios.

### 2. Requisitos No Funcionales de Interoperabilidad 

### 3. Requisitos No Funcionales de Operabilidad 

* El sistema debe ser fácil de usar tanto para los interesados en los proyectos como para el personal técnico y de gestión.

### 4. Requisitos No Funcionales de Portabilidad

* La aplicación debe poder ejecutarse en diferentes navegadores y dispositivos sin perder funcionalidad.

### 5. Requisitos No Funcionales de Eficiencia

* El sistema debe ser capaz de manejar múltiples solicitudes de manera simultánea sin afectar el rendimiento.

### 6. Requisitos No Funcionales de Fiabilidad

* Debe garantizar una alta disponibilidad, con un tiempo de inactividad mínimo.

### 7. Requisitos No Funcionales de Mantenibilidad

* El código debe estar diseñado de manera modular y ser fácilmente ampliable, manteniendo un nivel mínimo de deuda técnica y contando con una documentación clara para simplificar su mantenimiento y posibles actualizaciones.



## **Requisitos técnicos**

* Entorno de gráfico: _Intellij_
* Requisitos de tecnología:
    * _Java 21_
    * _Spring Framework 6_
    * _Vaadin 24_
* Herramienta de gestión de proyecto: _Apache Maven_
* Plataforma de servicios en la nube: _Render_
* Base de Datos: _PostgreSQL_

## **Dependencias y tecnologías utilizadas**: Bibliotecas, APIs, herramientas y servicios externos, con detalles de las versiones utilizadas.

### Dependencias y Tecnologías


### Herramientas y Servicios Externos

#### Maven:
- Utilizado para la gestión de dependencias y la construcción del proyecto.
- **maven-wrapper** incluido en el proyecto.

#### IDE:
- En el proyecto utilizamos de IDE, IntelliJ DEA.

#### Servidor de Aplicaciones:
- El proyecto se ejecuta en un servidor embebido de Spring Boot, normalmente en el puerto 8080.

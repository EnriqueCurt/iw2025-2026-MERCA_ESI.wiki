## **Requisitos funcionales**

### 1.  Requisitos Funcionales
Uno de los muchos requisitos funcionales es detallado a continuación

## CU-02 – Crear producto

**Actor principal:**  
Empleado

**Objetivo:**  
Permitir a un empleado crear un nuevo producto en el sistema para que esté disponible en el catálogo.

**Precondiciones:**  
1. El empleado está registrado en el sistema.  
1. El empleado ha iniciado sesión.  
1. El empleado dispone de permisos para la gestión de productos.

**Postcondiciones:**  
1. El producto queda registrado en el sistema.  
1. El producto pasa a estar disponible (o pendiente de activación) en el catálogo.

---

### Flujo principal de eventos

1. El empleado accede a la sección de gestión de productos.  
1. El empleado selecciona la opción **Crear producto**.  
1. El sistema muestra el formulario de creación de producto.  
1. El empleado introduce los datos del producto (nombre, descripción, precio, categoría, estado, etc.).  
1. El empleado confirma la creación del producto.  
1. El sistema valida la información introducida.  
1. El sistema registra el nuevo producto.  
1. El sistema muestra un mensaje confirmando que el producto ha sido creado correctamente.

---

### Flujos alternativos

**A1: Datos incompletos o incorrectos**

1. En el paso de validación, el sistema detecta que faltan datos obligatorios o que alguno de los valores introducidos no es válido.  
1. El sistema muestra un mensaje indicando los errores detectados.  
1. El empleado corrige la información introducida.  
1. El caso de uso se retoma desde la confirmación de la creación del producto.

---

### Excepciones

**E1: Empleado sin permisos**

1. Si el empleado no dispone de permisos para crear productos, el sistema cancela la operación.  
1. El sistema muestra un mensaje informativo al empleado.

---

**Notas:**  
Este caso de uso se describe a nivel de análisis y no incluye detalles técnicos de implementación ni de interfaz.


### 2. Requisitos de Información
<img width="680" height="852" alt="image" src="https://github.com/user-attachments/assets/4cb3c66c-d288-4e3a-b79e-6c85d4d66891" />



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

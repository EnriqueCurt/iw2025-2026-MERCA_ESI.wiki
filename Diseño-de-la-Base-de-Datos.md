## 1. **Modelo de Clases**
<img width="1536" height="1024" alt="UMLmercaesi" src="https://github.com/user-attachments/assets/1535604f-25d7-4242-af26-74d41b61b993" />


##  **2. Descripción de las tablas y relaciones**: Estructura detallada de las tablas, claves primarias, foráneas y relaciones.

* **Producto** tiene 7 atributos:
  - Id_producto, es la clave primaria.
  - Nombre
  - Descripción
  - Precio
  - Es_oferta, booleano que indica si el producto está en oferta.
  - Estado, booleano que indica si el producto está activo.
  - Puntos, booleano que indica si el producto acumula puntos.

* **Categoria** tiene 2 atributos:
  - Id_categoria, es la clave primaria.
  - Nombre

* **Menu** tiene 7 atributos:
  - Id_menu, es la clave primaria.
  - Nombre
  - Descripción
  - Precio
  - Es_oferta, booleano que indica si el menú está en oferta.
  - Estado, booleano que indica si el menú está activo.
  - Puntos, booleano que indica si el menú acumula puntos.
  - CalcularPrecio(), método que calcula el precio del menú.

* **Empleado** tiene 6 atributos:
  - Id_empleado, es la clave primaria.
  - Nombre
  - Email
  - Teléfono
  - Username
  - Contraseña

* **Rol** tiene 2 atributos:
  - Id_rol, es la clave primaria.
  - Nombre

* **Cliente** tiene 7 atributos:
  - Id_cliente, es la clave primaria.
  - Nombre
  - Username
  - Contraseña
  - Email
  - Teléfono
  - Puntos, número de puntos acumulados por el cliente.

* **Pedido** tiene 4 atributos:
  - Id_pedido, es la clave primaria.
  - Fecha, fecha y hora del pedido.
  - Total, importe total del pedido.
  - Estado, estado del pedido.

* **DetallePedido** tiene 4 atributos:
  - Id_pedido, identificador del pedido, FK, no nulo.
  - Id_producto, identificador del producto, FK, no nulo.
  - Cantidad
  - Precio_unitario
  - CalcularSubtotal(), método que calcula el subtotal del detalle.

* **Ingrediente** tiene 5 atributos:
  - Id_ingrediente, es la clave primaria.
  - Nombre
  - Descripción
  - Unidad
  - Estado, booleano que indica si el ingrediente está activo.

* **ProductoIngrediente** tiene 3 atributos:
  - Id_producto, identificador del producto, FK, no nulo.
  - Id_ingrediente, identificador del ingrediente, FK, no nulo.
  - Cantidad




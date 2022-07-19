# Tablero de control wiki!

## Tabla de contenido

- [Tabla de consulta](#tabla-de-consulta)
- [Mock-up](#mock-up)
- [Tablero de control](#tablero-de-control)

## Mock-up

El MockUp fue realizado en la herramienta `ninjamock` y se planteo un diseño sencillo y fácil de entender, que cubriera a cabalidad los requerimientos solicitados por el cliente.

- <https://ninjamock.com/>

El Mock creado en esta herramienta es:

![image](https://user-images.githubusercontent.com/35436861/179846004-9a31d0ff-5c25-4391-923a-5221b793bda6.png)

### Análisis del Mock:

Se construye un banner superior en el que se espera indexar el logotipo de la universidad, justo a su lado derecho se quiere colocar el titulo del tablero de control como introducción a su objetivo, debajo de este en el mismo banner se ingresa la fecha inicial y final que esperamos contenga la data, y de esta manera lograr informar los rangos en los cuales se estan realizando las consultas.
Se colocan solo dos filtros ya que estos cumplen con la necesidad del requerimiento, filtrando por clientes y por proveedores, y se hace uso de tres graficas para expresar la relación de la fecha con respecto a la cantidad de ítems por movimiento y el porcentaje dentro de esa fecha tanto para clientes como para proovedores y sus datos.

## Tabla de consulta

Se realiza la siguiente creación de una tabla movimientos para posteriormente ser poblada por la tabla hecho movimientos y sus dimensiones

```sql
CREATE TABLE Movimientos (
  Id_proveedor INT,
  Nombre_proveedor VARCHAR(100),
  Categoria_proveedor VARCHAR(100),
  Contacto_principal_proveedor VARCHAR(100),
  Referencia_proveedor VARCHAR(100),
  Dias_pago_proveedor INT,
  Codigo_postal_proveedor INT,
  Id_tipo_transaccion TINYINT,
  Nombre_tipo_transaccion VARCHAR(100),
  Id_producto SMALLINT,
  Nombre_producto VARCHAR(100),
  Marca_producto VARCHAR(30),
  Paquete_de_compra_producto VARCHAR(30),
  Color_producto VARCHAR(20),
  Necesita_refrigeracion_producto TINYINT(1),
  Dias_tiempo_entrega_producto SMALLINT,
  Cantidad_por_salida_producto INT,
  Precio_minorista_recomendado_producto FLOAT,
  Paquete_de_venta_producto VARCHAR(20),
  Precio_unitario_producto FLOAT,
  Id_color_producto INT,
  Id_cliente INT,
  Id_categoria_cliente INT,
  Id_grupo_compra_cliente INT,
  Nombre_cliente TEXT,
  Cliente_factura_cliente INT,
  Id_ciudad_entrega_cliente INT,
  Limite_credito_cliente DECIMAL(10),
  Fecha_apertura_cuenta_cliente TIMESTAMP,
  Dias_pago_cliente INT,
  Nombre_grupo_compra_cliente TEXT,
  Nombre_categoria_cliente TEXT,
  Fecha_movimiento_hecho VARCHAR(100),
  Cantidad_hecho INT);
```
Posterior a esto se procede a insertar los datos requeridos con el siguiente script:

```sql
INSERT INTO Movimientos(
  SELECT
  proveedor.ID_Proveedor AS Id_proveedor,
  proveedor.Nombre AS Nombre_proveedor,
  proveedor.Categoria AS Categoria_proveedor,
  proveedor.Contacto_principal AS Contacto_principal_proveedor,
  proveedor.Referencia AS Referencia_proveedor,
  proveedor.Dias_pago AS Dias_pago_proveedor,
  proveedor.Codigo_postal AS Codigo_postal_proveedor,
  tipo_transaccion.ID_Tipo_transaccion AS Id_tipo_transaccion,
  tipo_transaccion.Tipo AS Nombre_tipo_transaccion,
  producto.ID_Producto AS Id_producto,
  producto.Nombre AS Nombre_producto,
  producto.Marca AS Marca_producto,
  producto.Paquete_de_compra AS Paquete_de_compra_producto,
  producto.Color AS Color_producto,
  producto.Necesita_refrigeracion AS Necesita_refrigeracion_producto,
  producto.Dias_tiempo_entrega AS Dias_tiempo_entrega_producto,
  producto.cantidad_por_salida AS Cantidad_por_salida_producto,
  producto.Precio_minorista_recomendado AS Precio_minorista_recomendado_producto,
  producto.Paquete_de_venta AS Paquete_de_venta_producto,
  producto.Precio_unitario AS Precio_unitario_producto,
  producto.ID_Color AS Id_color_producto,
  cliente.ID_Cliente AS Id_cliente,
  cliente.ID_Categoria AS Id_categoria_cliente,
  cliente.ID_GrupoCompra AS Id_grupo_compra_cliente,
  cliente.Nombre AS Nombre_cliente,
  cliente.ClienteFactura AS Cliente_factura_cliente,
  cliente.ID_CiudadEntrega AS Id_ciudad_entrega_cliente,
  cliente.LimiteCredito AS Limite_credito_cliente,
  cliente.FechaAperturaCuenta AS Fecha_apertura_cuenta_cliente,
  cliente.DiasPago AS Dias_pago_cliente,
  cliente.NombreGrupoCompra AS Nombre_grupo_compra_cliente,
  cliente.NombreCategoria AS Nombre_categoria_cliente,
  movimiento.Fecha_movimiento AS Fecha_movimiento_hecho,
  movimiento.Cantidad AS Cantidad_hecho
  FROM
    Estudiante_14.Proveedor AS proveedor,
    Estudiante_14.TipoTransaccion AS tipo_transaccion,
    Estudiante_14.Producto AS producto,
    Estudiante_14.Cliente AS cliente,
    Estudiante_14.Hecho_Movimiento AS movimiento
  WHERE
    producto.ID_Producto = movimiento.ID_Producto
    AND proveedor.ID_Proveedor = movimiento.ID_proveedor
    AND movimiento.ID_Cliente = cliente.ID_Cliente
    AND movimiento.ID_Tipo_transaccion = tipo_transaccion.ID_Tipo_transaccion);
```

## Tablero de control

Fue realizado en la herramienta

- <https://datastudio.google.com>

Dando como resultado:

- [Modo edición del tablero de control](https://datastudio.google.com/reporting/30a3fc77-522d-4380-a14d-1147f4be8e97)

![image](https://user-images.githubusercontent.com/35436861/179847872-9563fd14-6e9e-4ab4-81fe-de672b285326.png)


# Índice

1. [Descripción del Proyecto](#descripción-del-proyecto)
2. [Estructura de Carpetas](#estructura-de-carpetas)
3. [Endpoints y Funcionalidades](#endpoints-y-funcionalidades)
   
   3.1. [Autenticación](#autenticación)
   
   3.2. [Carrito de Compras](#carrito-de-compras)
   
   3.3. [Búsqueda con Autocompletado](#búsqueda-con-autocompletado)
   
   3.4. [Listado de Archivos](#listado-de-archivos)
4. [Mejoras Implementadas en P2](#mejoras-implementadas-en-p2)
5. [Requisitos Técnicos](#requisitos-técnicos)
6. [Flujo General del Sistema](#flujo-general-del-sistema)
7. [Manual de Usuario – Práctica P2](#manual-de-usuario---práctica-p2)
   
   7.1. [Introducción](#introducción)
   
   7.2. [Requisitos Previos](#requisitos-previos)
   
   7.3. [Instrucciones de Uso](#instrucciones-de-uso)
      
       7.3.1. [Iniciar el Servidor](#iniciar-el-servidor)
       
       7.3.2. [Acceder a la Tienda](#acceder-a-la-tienda)
       
       7.3.3. [Uso de la Búsqueda con Autocompletado](#uso-de-la-búsqueda-con-autocompletado)
       
       7.3.4. [Visualización del Detalle de un Producto](#visualización-del-detalle-de-un-producto)
       
       7.3.5. [Revisar y Finalizar el Pedido](#revisar-y-finalizar-el-pedido)
       
       7.3.6. [Cerrar Sesión](#cerrar-sesión)
8. [Notas Adicionales](#notas-adicionales)

# Documentación Técnica – Práctica P2

## Descripción del Proyecto
Esta aplicación es una tienda online implementada en Node.js que:
- Sirve archivos estáticos (HTML, CSS, JavaScript, imágenes).
- Maneja peticiones para la autenticación de usuarios, adiciones al carrito (con selección de cantidad y actualización de stock), finalización de pedidos y búsqueda con autocompletado.
- Permite consultar un listado dinámico de los archivos mediante el endpoint `/ls`.

> **Nota:** El servidor atiende las peticiones en el puerto **8001**.

## Estructura de Carpetas
```
P2
├── index.html
├── login.html
├── main.js
├── order.html
├── product.js
├── product1.html
├── product2.html
├── product3.html
├── producto1.jpg
├── producto2.jpg
├── producto3.jpg
├── README.md
├── styles.css
├── tienda.js
├── tienda.json
└── wiki
    ├── technical-documentation.md   <-- Este archivo
    └── user-manual.md
```

## Endpoints y Funcionalidades

### 1. Autenticación
- **/login (POST):**  
  Valida el `username` y `password` en `tienda.json`.  
  Si las credenciales son correctas, se genera un `sessionId` y se inicializa el carrito para la sesión.

### 2. Carrito de Compras
- **/add-to-cart (POST):**  
  Permite agregar un producto con la cantidad deseada al carrito, validando que exista stock suficiente.  
  **Mejora implementada:** En `product.js` se muestra un campo numérico para seleccionar la cantidad, y se actualiza en tiempo real el stock mostrado en la página.
- **/get-cart (GET):**  
  Devuelve el contenido del carrito para el `sessionId` proporcionado.
- **/finalize-order (POST):**  
  Finaliza el pedido registrando la información de usuario (dirección, tarjeta) junto con los productos del carrito. Tras la confirmación, el carrito se reinicia.

### 3. Búsqueda con Autocompletado
- En la página principal (`index.html`), se incluye una caja de búsqueda que, a partir de 3 caracteres, muestra sugerencias obtenidas de `tienda.json`.
- Al presionar el botón "Buscar" o elegir una sugerencia, el usuario es redirigido a la página de detalle del producto correspondiente.

### 4. Listado de Archivos
- **/ls:**  
  Endpoint especial que genera dinámicamente un listado HTML de todos los archivos de la carpeta principal (útil para depuración).

## Mejoras Implementadas en P2
- **Selección de Cantidad y Actualización de Stock:**  
  En la página de detalle del producto (a través de `product.js`), el usuario puede seleccionar la cantidad, siempre que haya suficiente stock. El stock mostrado se actualiza inmediatamente tras agregar productos.
- **Recibo de Compra:**  
  En `order.html` se agrupa el contenido del carrito y se genera un recibo de compra detallado (con el total) que se muestra al finalizar el pedido.
- **Búsqueda con Autocompletado:**  
  Se incorpora autocompletado en `index.html`, que ofrece sugerencias a partir de 3 caracteres y redirige a la página de producto correspondiente.

## Requisitos Técnicos
- Node.js (para ejecutar el servidor)
- Las peticiones se atienden en el puerto **8001**.
- Ejecutar el servidor usando el comando:
  ```
  node tienda.js
  ```

## Flujo General del Sistema
1. **Login:** El usuario se autentica en `login.html` y se guarda el `sessionId` en el navegador.
2. **Exploración:** Desde `index.html`, el usuario puede buscar y seleccionar productos.
3. **Detalle del Producto:** Mediante `product.js`, se muestran la descripción, precio, stock y se permite seleccionar la cantidad.
4. **Carrito y Pedido:** En `order.html` se agrupa el carrito, se muestra un resumen (recibo) y se finaliza el pedido.
5. **Listados Adicionales:** El endpoint `/ls` ofrece un listado completo de archivos para soporte interno.

# Manual de Usuario – Práctica P2

## Introducción
Este manual ofrece instrucciones para utilizar la tienda online. La aplicación se ejecuta en Node.js y atiende las peticiones en el puerto **8001**.

## Requisitos Previos
- Tener [Node.js](https://nodejs.org/) instalado.
- Un navegador web actualizado.
- Ejecutar el servidor con el comando:
  ```
  node tienda.js
  ```
  en la carpeta `P2`.

## Instrucciones de Uso

### 1. Iniciar el Servidor
1. Abrir una terminal de Windows.
2. Navegar a la carpeta `P2` (donde se encuentran `tienda.js` y `tienda.json`).
3. Ejecutar el comando:
   ```
   node tienda.js
   ```
4. El servidor comenzará a atender en:  
   ```
   http://localhost:8001/
   ```

### 2. Acceder a la Tienda
- Abra el navegador y diríjase a:
  ```
  http://localhost:8001/
  ```
- En la página principal se muestran los productos disponibles.

### 3. Uso de la Búsqueda con Autocompletado
- En la parte superior de la página principal, hay una caja de búsqueda.
- Escriba al menos 3 caracteres para activar el autocompletado.
- Se mostrará un menú desplegable con las sugerencias basadas en los productos disponibles.
- Haga clic sobre una sugerencia para ser redirigido a la página de detalle del producto.

### 4. Visualización del Detalle de un Producto
- Al hacer clic en un producto, se abrirá su página de detalle (por ejemplo, `product1.html`, `product2.html`, `product3.html`).
- En esta página se mostrará la descripción, precio y stock del producto.
- Se incluye un campo numérico para seleccionar la cantidad a agregar, que está limitado al stock disponible.
- Haga clic en el botón "Agregar al Carrito" para incluir el producto en su carrito y actualizar el stock mostrado.

### 5. Revisar y Finalizar el Pedido
1. Haga clic en “Mi Carrito” (en el menú) para acceder a `order.html`.
2. La página mostrará un resumen del carrito, agrupando los productos por nombre y detallando la cantidad y precio unitario.
3. Se mostrará el total de la compra y se generará un recibo de compra.
4. Complete el formulario con:
   - **Dirección de Envío**
   - **Número de Tarjeta**
5. Presione "Finalizar Compra".  
   Si el pedido se procesa correctamente, aparecerá una alerta con el recibo detallado y se redirigirá a la página principal.

### 6. Cerrar Sesión
- Un botón "Cerrar Sesión" se encuentra en el encabezado.
- Haga clic en él para borrar la sesión actual y volver a la página de login.

## Notas Adicionales
- **Mensajes de Error:** Si ocurre algún error (por ejemplo, falta de stock, credenciales incorrectas o problemas en el pedido), se mostrarán alertas con las correspondientes instrucciones.
- **Actualización en Tiempo Real:** En la página de detalle del producto, el stock se actualiza según la cantidad agregada al carrito.
- **Soporte:** Para más detalles técnicos, consulte la documentación técnica.

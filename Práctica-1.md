# Documentación Técnica

## Descripción del Proyecto

La aplicación es una tienda online implementada en Node.js.  
- Utiliza los módulos `http` y `fs` para servir archivos estáticos (HTML, CSS, JS e imágenes).  
- El servidor escucha en el puerto **8001**.  
- Si se solicita un recurso no existente, se devuelve una página de error HTML.

## Estructura de Carpetas
```
P1
├── tienda.js
├── index.html
├── product1.html
├── product2.html
├── product3.html
├── styles.css
├── main.js
└── (Imágenes y otros recursos)
```

## Mejoras Implementadas

- **Recurso `/ls`**: Se añadió un endpoint que genera dinámicamente una página HTML con un listado de todos los archivos en la carpeta principal.
- Se incorporó un sencillo script JavaScript en el front-end que alerta al usuario al hacer clic en un producto.

# Manual de Usuario

## Instrucciones de Uso

1. **Inicio del Servidor:**  
   - Abrir la terminal de Windows.
   - Navegar a la carpeta `P1` (donde se encuentra `tienda.js`).
   - Ejecutar el comando:
     ```
     node [tienda.js](http://_vscodecontentref_/8)
     ```
2. **Acceso a la Tienda:**  
   - En el navegador, abrir la URL:  
     ```
     http://localhost:8001/
     ```
3. **Navegación:**  
   - Desde la página principal verá tres productos.
   - Haga clic en los enlaces de cada producto para ver más detalles.
   - Dentro de la página de cada producto, hay un menú para volver a la página principal.

4. **Recurso Especial `/ls`:**  
   - Para ver un listado dinámico de todos los archivos en la carpeta principal, navegue a:
     ```
     http://localhost:8001/ls
     ```

## Notas

- **Compatibilidad:** La aplicación funciona en el entorno de Windows.
- **Requisitos:** Tener Node.js instalado.

## Pruebas

- Verificar que los archivos estáticos (HTML, CSS, JS, imágenes) se sirven correctamente.
- Acceder a un recurso inexistente para asegurar que se muestra la página de error.
- Acceder al endpoint `/ls` y comprobar que se lista el contenido de la carpeta.

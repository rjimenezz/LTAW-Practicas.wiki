# Índice de la Documentación

## Documentación Técnica – Práctica P3: Aplicación Web de Chat
1. [Descripción del Proyecto](#descripcion-del-proyecto)
2. [Especificaciones Funcionales](#especificaciones-funcionales)
   - Mensajes de bienvenida y notificaciones
   - Reenvío de mensajes
   - Procesamiento de comandos especiales
3. [Mejoras Implementadas y Propuestas](#mejoras-implementadas-y-propuestas)
   - Gestión de Nicknames
   - Notificaciones de Conexión/Desconexión
   - Procesamiento de Comandos Especiales
   - Propuestas de Mejoras Futuras
4. [Flujo General del Sistema](#flujo-general-del-sistema)
   - Conexión del Usuario
   - Intercambio de Mensajes
   - Gestión de Comandos
5. [Consideraciones Técnicas](#consideraciones-tecnicas)
   - Puerto
   - Librerías y Dependencias

## Manual de Usuario – Práctica 3: Chat en Tiempo Real
1. [Introducción](#introduccion)
2. [Requisitos y Preparación](#requisitos-y-preparacion)
3. [Cómo Usar la Aplicación](#como-usar-la-aplicacion)
   - Acceso a la Aplicación
   - Interfaz del Chat
   - Envío y Recepción de Mensajes
   - Uso de Comandos Especiales
4. [Mejoras y Sugerencias de Uso](#mejoras-y-sugerencias-de-uso)
   - Personalización del Nickname
   - Notificaciones de Estado
   - Mejoras Futuras (Propuestas)
5. [Desconexión](#desconexion)

# Documentación Técnica – Práctica P3: Aplicación Web de Chat

## Descripción del Proyecto
Esta aplicación implementa un chat en tiempo real en el que múltiples usuarios pueden conversar desde sus navegadores. La arquitectura consiste en:
- **Servidor en Node.js** que utiliza:
  - El paquete [express](https://expressjs.com/) para servir archivos estáticos (HTML, CSS, JS).
  - La biblioteca [socket.io](https://socket.io/) para el intercambio de mensajes en tiempo real entre cliente y servidor.
- **Cliente Web:** Se compone de archivos HTML, CSS y JavaScript que permiten la interacción con el servidor a través de socket.io.

## Especificaciones Funcionales
- Al conectarse un usuario, se le envía un mensaje de bienvenida (visible solo para él) y se notifica al resto que se ha conectado un nuevo participante.
- Los mensajes enviados por los usuarios se reenvían a todos los participantes. 
- El servidor detecta y procesa comandos especiales que comienzan por el carácter `/` de forma exclusiva para el cliente remitente:
  - `/help`: Muestra la lista de comandos soportados.
  - `/list`: Devuelve el número de usuarios conectados y la lista de nicknames.
  - `/hello`: Devuelve un saludo desde el servidor.
  - `/date`: Devuelve la fecha y hora actual.
  - `/nick <nuevo_nickname>`: Permite cambiar el nickname del usuario.

## Mejoras Implementadas y Propuestas
- **Gestión de Nicknames:**  
  Cada usuario se le asigna un nickname temporal al conectarse, pudiendo luego modificarlo mediante el comando `/nick`. La lista de usuarios conectados se actualiza en tiempo real.  
  *Mejora: Se ha implementado esta funcionalidad en el servidor (`server.js`) y en el cliente (`cliente.js`) para identificar a cada usuario.*

- **Notificaciones de Conexión/Desconexión:**  
  El servidor notifica a todos los usuarios cuando alguien se conecta o se desconecta, mostrando mensajes informativos en el chat.

- **Procesamiento de Comandos Especiales:**  
  Los comandos enviados por los usuarios se procesan de forma local y la respuesta se envía únicamente al usuario que inició el comando.
  
- **Propuestas de Mejoras Futuras:**
  - **Incluir sonidos** al recibir mensajes para mejorar la experiencia de usuario.
  - **"El usuario está escribiendo..."**: Mostrar una notificación cuando un usuario está escribiendo un mensaje.
  - **Mensajes Directos:** Habilitar la posibilidad de enviar mensajes privados entre usuarios.

## Flujo General del Sistema
1. **Conexión del Usuario:**  
   El cliente se conecta al servidor por medio de socket.io. El servidor asigna un nickname temporal y envía un mensaje de bienvenida.  
2. **Intercambio de Mensajes:**  
   Los usuarios envían mensajes al servidor. Si el mensaje es un comando (empieza por '/'), se procesa y responde solo al remitente; en caso contrario, el mensaje se difunde a todos.
3. **Gestión de Comandos:**  
   Los comandos se procesan y devuelven respuestas específicas, manteniendo la privacidad de la respuesta.

## Consideraciones Técnicas
- **Puerto:** El servidor se ejecuta en el puerto **8080**.
- **Librerías y Dependencias:**  
  Entre las dependencias se encuentran `express`, `socket.io` y `colors` (para mejorar la salida del servidor en la consola).

# Manual de Usuario – Práctica 3: Chat en Tiempo Real

## Introducción
Esta aplicación de chat en tiempo real permite que múltiples usuarios se conecten y conversen desde sus navegadores. Cada usuario recibe un mensaje de bienvenida al conectarse, y el sistema notifica al resto de participantes cuando alguien se une o se retira.

## Requisitos y Preparación
- Tener instalado [Node.js](https://nodejs.org/).
- El proyecto usa [express](https://expressjs.com/) y [socket.io](https://socket.io/), las cuales se especifican en el archivo `package.json`.
- Para iniciar la aplicación, abra una terminal de Windows, navegue a la carpeta `P3` y ejecute el siguiente comando:
  ```
  node server.js
  ```
- Asegúrese de que el puerto **8080** esté libre.

## Cómo Usar la Aplicación
1. **Acceso a la Aplicación:**
   - Abra su navegador y diríjase a:  
     ```
     http://localhost:8080/
     ```
2. **Interfaz del Chat:**
   - Al conectarse, verá un mensaje de bienvenida exclusivo para usted.
   - Se notificará al resto de usuarios que se ha conectado un nuevo participante.
   - La ventana principal muestra los mensajes del chat y, a la derecha, la lista actualizada de usuarios conectados.
   
3. **Envío y Recepción de Mensajes:**
   - Escriba su mensaje en el campo de texto y presione el botón "Enviar" o la tecla Enter.
   - Todos los mensajes enviados serán visibles para todos los usuarios.

4. **Uso de Comandos Especiales:**
   - Si inicia su mensaje con el carácter `/`, el mensaje se tratará como un comando especial. A continuación se muestra una lista de comandos disponibles:
     - **/help:** Muestra una lista de comandos soportados.
     - **/list:** Muestra la cantidad de usuarios conectados junto con sus nicknames.
     - **/hello:** Recibe un saludo directo del servidor.
     - **/date:** Muestra la fecha y hora actual.
     - **/nick <nuevo_nickname>:** Permite cambiar su nickname. Por ejemplo, escribir `/nick Juan` cambiará su nickname a "Juan".
   - *Nota:* La respuesta a estos comandos solo la verá usted.

## Mejoras y Sugerencias de Uso
- **Personalización del Nickname:**  
  Puede cambiar su nickname utilizando el comando `/nick` para identificarse de forma personalizada.
  
- **Notificaciones de Estado:**  
  El chat actualiza en tiempo real la lista de usuarios conectados, permitiéndole ver con quiénes está chateando.

- **Mejoras Futura (Propuestas):**
  - Disfrutar de **sonidos** que indiquen la llegada de nuevos mensajes.
  - Visualización de notificaciones del tipo **"El usuario X está escribiendo..."**.
  - Enviar mensajes directos de forma privada a otros usuarios.

## Desconexión
- Para salir del chat, simplemente cierre la pestaña del navegador. El servidor notificará a los demás usuarios de la desconexión.

¡Disfrute de la experiencia de chat en tiempo real!

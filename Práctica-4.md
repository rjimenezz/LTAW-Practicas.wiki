# Documentación Técnica – Práctica 4: Chat nativo con Electron

# Índice – Práctica 4: Chat nativo con Electron

## Documentación Técnica

1. [Descripción general](#1-descripción-general)
2. [Estructura de ficheros](#2-estructura-de-ficheros)
3. [Módulos y dependencias](#3-módulos-y-dependencias)
4. [Flujo de arranque](#4-flujo-de-arranque)
5. [Mejoras y extensiones implementadas](#5-mejoras-y-extensiones-implementadas)
6. [Posibles futuras mejoras](#6-posibles-futuras-mejoras)

---

## Manual de Usuario

1. [Requisitos previos](#requisitos-previos)
2. [Instalación y arranque](#instalación-y-arranque)
3. [Conectar clientes](#conectar-clientes)
4. [Uso de la interfaz de servidor](#uso-de-la-interfaz-de-servidor)
5. [Cerrar la aplicación](#cerrar-la-aplicación)

## 1. Descripción general  
Esta aplicación convierte el servidor de chat de la Práctica 3 en un cliente nativo Electron.  
- Arranca un servidor HTTP + Socket.IO en el puerto 8080 para gestionar el chat.  
- Crea una ventana Electron con una interfaz que muestra información de sistema, la URL de chat (dinámica), un QR para escanearla, el número de usuarios, últimos mensajes y un botón de test.  
- Los clientes se conectan desde cualquier navegador a `http://<IP-local>:8080`, interactúan con Socket.IO y chatean en tiempo real.

## 2. Estructura de ficheros  
```
P4
├── chat.html            # Cliente web del chat (Práctica 3)
├── cliente.js           # Lógica cliente Socket.IO
├── chat.css             # Estilos del cliente web
├── main.js              # Proceso principal Electron + servidor chat
├── preload.js           # Puente seguro IPC (contextBridge)
├── index.html           # Interfaz gráfica Electron
├── index.js             # Renderer Electron: rellena UI / genera QR / escucha IPC
├── style.css            # Estilos UI Electron
├── package.json         # Dependencias y script `npm start`
└── wiki
    ├── technical-documentation.md  # Esta documentación
    └── user-manual.md             # Manual de usuario
```

## 3. Módulos y dependencias  
- **Electron**: `app`, `BrowserWindow`, `ipcMain`, `ipcRenderer`  
- **Express** & **http**: servidor HTTP para servir `chat.html`, `cliente.js`, `chat.css`  
- **Socket.IO**: WebSockets para mensajería en tiempo real  
- **os** & **process**: obtención de IP, versiones, ruta de aplicación y directorios  
- **qrcodejs** (CDN): generación del código QR en el renderer

```jsonc
// package.json
"dependencies": {
  "express": "^5.1.0",
  "socket.io": "^4.8.1"
},
"devDependencies": {
  "electron": "^35.2.1"
}
```

## 4. Flujo de arranque  
1. **`npm install`**  
2. **`npm start`** → lanza `electron .`  
3. **main.js** crea servidor chat (`chatServer.listen(8080)`) y abre ventana (`win.loadFile('index.html')`).  
4. `preload.js` expone en `window.electronAPI` las funciones IPC:
   - `getInfo()` → versiones, IP y `usersCount`
   - `broadcastTest()` → mensaje de prueba a todos
   - eventos `server-message` y `users-updated`
5. **index.js**  
   - invoca `getInfo()` y pinta todos los `<span id="info…">`  
   - genera QR con [`new QRCode(...)`](https://github.com/davidshimjs/qrcodejs)  
   - suscribe `onServerMsg` y `onUsersUpdated` para actualizar la UI  
   - maneja el botón de test


## 5. Mejoras y extensiones implementadas  
- **Código QR** para la URL de conexión (móvil → escanea y entra automáticamente)  
- **Información extra del sistema**: arquitectura, plataforma, hostname, home/temporal/working dirs y ruta de la app  
- **Conteo en tiempo real** de usuarios en la UI de servidor  
- **Botón “Enviar Test”** que envía un mensaje global desde el servidor

## 6. Posibles futuras mejoras  
- Empaquetado multiplataforma (Windows/macOS/Linux)  
- Autenticación de usuarios y canales privados  
- “Usuario está escribiendo…”  
- Sonidos y notificaciones de escritorio  
- Historial persistente en base de datos  

---

# Manual de Usuario – Práctica 4: Chat Server nativo

## Requisitos previos  
- Windows/macOS/Linux con Node ≥ 16  
- Navegador web moderno para los clientes del chat  
- Red local donde los dispositivos puedan verse

## Instalación y arranque  
1. Clona o descarga la carpeta `P4`.  
2. Abre una terminal en  
   ```
   c:\…\LTAW-Practicas\P4
   ```  
3. Ejecuta:
   ```
   npm install
   npm start
   ```
4. Se abrirá la ventana Electron “Chat Server”. El servidor HTTP+Socket.IO escuchará en el puerto 8080.

## Conectar clientes  
- Apunta tu navegador (o escanea el QR mostrado) a la **Chat URL** que aparece en la interfaz, p.ej.:  
  ```
  http://192.168.1.42:8080
  ```
- Verás la pantalla web de chat (`chat.html`). Allí escribe tu mensaje y pulsa **Enviar** o **Enter**.

## Uso de la interfaz de servidor  
1. **Información de sistema**  
   - Node/Electron/Chrome: versiones de runtime  
   - Arquitectura, plataforma, hostname, directorios (home, temp, cwd) y ruta de la app  
2. **Chat URL**  
   - Texto clickable con la dirección IP local + puerto  
   - Código QR para escanear desde móviles  
3. **Usuarios conectados**  
   - Se actualiza en tiempo real al conectar/desconectar un cliente  
4. **Mensajes recibidos**  
   - Muestra los últimos mensajes que envían los clientes  
   - Scroll automático a medida que llegan mensajes nuevos  
5. **Enviar Test**  
   - Pulsa **Enviar Test** para que el servidor difunda el mensaje  
     ```
     *** TEST desde servidor ***
     ```
   - Útil para comprobar que la conexión con todos los clientes está activa

## Cerrar la aplicación  
- Simplemente cierra la ventana Electron o presiona **Ctrl +C** en la terminal donde ejecutaste `npm start`.

¡Y ya está! Con estos pasos tendrás un servidor de chat nativo, fácil de instalar y usar en tu red local.// filepath: c:\Users\raulj\Desktop\Universidad\URJC\Quinto año\Segundo cuatri\LTAW\LTAW-Practicas\P4\wiki\user-manual.md
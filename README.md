# SUWA

**Sistema de riego automático para plantas, con monitoreo y control desde una
aplicación móvil.**

SUWA integra un kit físico con sensores y una bomba, una API y una app móvil
para consultar las condiciones de una planta y controlar su riego. El sistema
permite riego automático por umbral y pulsos, riego manual y programación
diaria.

Proyecto de grado de Ingeniería de Software / ADSI — FET, Neiva (Huila).

## Contenido

- [Cómo funciona](#cómo-funciona)
- [Funciones principales](#funciones-principales)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Puesta en marcha](#puesta-en-marcha)
- [Conectar el kit físico](#conectar-el-kit-físico)
- [Documentación](#documentación)
- [Notas y limitaciones](#notas-y-limitaciones)

## Cómo funciona

```text
Sensores ──► Firmware WiFiS3 ──HTTP──► Backend Express ──► MongoDB
                 │                         ▲
               GPIO                        │ REST
                 ▼                         ↕
            Relé y bomba             Aplicación Expo
```

1. El firmware lee humedad del suelo, temperatura y humedad ambiental cada
   cinco segundos, y envía las lecturas al backend.
2. El backend guarda los datos y la app los consulta mediante la API REST.
3. La placa consulta periódicamente el backend para recibir comandos de riego
   y la configuración de la planta.
4. El firmware controla la bomba y reporta los ciclos de riego ejecutados.

El backend también emite eventos por Socket.IO, pero la placa recibe órdenes
mediante polling HTTP y la app actual obtiene sus datos mediante REST.

## Funciones principales

- Registro, inicio de sesión, recuperación de contraseña y edición del perfil.
- Escaneo de plantas con cámara o ingreso de nombre para identificar especies.
- Gestión de plantas, con parámetros de cuidado y foto.
- Monitoreo de humedad del suelo, temperatura, humedad ambiental y nivel
  estimado del depósito.
- Riego automático configurable por planta, riego manual y programación diaria.
- Alertas e historial de lecturas y ciclos de riego.

## Tecnologías

| Componente   | Tecnologías                                  |
| ------------ | --------------------------------------------- |
| App móvil   | React Native, Expo, React Navigation, Axios   |
| Backend      | Node.js, Express, Socket.IO, Mongoose         |
| Persistencia | MongoDB                                       |
| Firmware     | C++ para Arduino IDE, WiFiS3                  |
| Sensores     | Humedad de suelo, DHT11 y sensor ultrasónico |
| Actuador     | Relé y bomba de agua                         |

## Estructura del proyecto

```text
.
├── app/       # Aplicación móvil Expo
├── backend/   # API REST, Socket.IO y acceso a MongoDB
├── firmware/  # Sketch para el kit SUWA
└── docs/      # Manuales y documentación de arquitectura
```

## Puesta en marcha

### Requisitos

- Node.js y npm.
- MongoDB local o una instancia de MongoDB Atlas.
- Expo Go o un emulador Android/iOS para ejecutar la app.
- Arduino IDE y una placa compatible con WiFiS3 para el firmware.

### 1. Iniciar el backend

Desde la carpeta del proyecto:

```bash
cd backend
npm install
cp .env.example .env
```

Edita `backend/.env` y configura `MONGODB_URI` si no vas a usar MongoDB local.
El backend usa `mongodb://localhost:27017/suwa` cuando esa variable no está
definida. En Windows, puedes copiar `.env.example` a `.env` desde el explorador
de archivos.

```bash
npm run dev
```

El servidor escucha en el puerto `3000` por defecto. Comprueba que esté activo
abriendo `http://localhost:3000/`; debe responder:

```json
{"status":"ok","service":"suwa-backend"}
```

`npm start` inicia el servidor sin Nodemon. Las integraciones de identificación
de plantas y correo pueden requerir credenciales adicionales; consulta el
[manual técnico](docs/MANUAL_TECNICO_Y_MANTENIMIENTO.md) para configurarlas.

### 2. Iniciar la aplicación

En otra terminal, desde la raíz del proyecto:

```bash
cd app
npm install
npx expo start
```

Sigue las instrucciones de Expo para abrir la app en un dispositivo o
emulador. Para usar el backend local desde un teléfono, el teléfono y el
computador deben estar en la misma red. En `app/.env`, configura
`EXPO_PUBLIC_LOCAL_RIEGO_URL` con la dirección IPv4 del computador —no
`localhost`—:

```text
EXPO_PUBLIC_LOCAL_RIEGO_URL=http://192.168.1.20:3000
```

Después de cambiar variables `EXPO_PUBLIC_*`, reinicia Expo limpiando la
caché:

```bash
npx expo start --clear
```

La app también permite definir `EXPO_PUBLIC_API_URL` para usar una URL propia
como backend principal. La URL local de riego se utiliza para las operaciones
que deben llegar al backend que consulta el kit. Más detalles en el
[README de la app](app/README.md).

### Conectar el kit físico

Abre `firmware/suwa_firmware/suwa_firmware.ino` en Arduino IDE, selecciona la
placa y el puerto, instala las librerías DHT de Adafruit y ArduinoJson, y carga
el sketch. Configura la red Wi-Fi y la dirección del backend desde el portal
`SUWA-Config` siguiendo el [README del firmware](firmware/README.md).

## Documentación

- [Manual de uso](docs/MANUAL_DE_USO.md): flujos y funciones para usuarios.
- [Manual técnico y de mantenimiento](docs/MANUAL_TECNICO_Y_MANTENIMIENTO.md):
  instalación, configuración, API, firmware, despliegue y solución de problemas.
- [Arquitectura](docs/arquitectura.md): componentes y flujo de datos.
- [README del backend](backend/README.md): instalación, endpoints y eventos.
- [README de la app](app/README.md): ejecución y configuración de red.
- [README del firmware](firmware/README.md): placa, sensores y comunicación.

## Notas y limitaciones

- El dispositivo configurado en el firmware es `suwa-kit-01`.
- El kit debe poder alcanzar por red al backend que recibe sus lecturas y
  entrega sus comandos. Para control local, el computador y el teléfono deben
  estar en la misma red Wi-Fi.
- Los comandos pendientes se guardan en memoria del backend y pueden perderse
  si el servidor se reinicia antes de que la placa los consulte.
- Socket.IO está disponible en el backend, pero la comunicación operativa
  actual de la app y el firmware no depende de él.
- No subas archivos `.env`, contraseñas, tokens ni claves de servicios al
  repositorio. Usa valores propios para cada entorno.

# MedAlerta

MedAlerta ayuda a organizar los horarios de medicamentos, registrar las tomas y consultar un historial. También incluye una vista para que cuidadores acompañen el seguimiento de sus pacientes.

## Prueba la demo

[**Abrir demo interactiva**](https://medalerta-demo.onrender.com)

Escanea el código QR desde tu teléfono para abrirla:

![Código QR para abrir la demo web de MedAlerta](https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https%3A%2F%2Fmedalerta-demo.onrender.com)

La demo incluye datos de ejemplo. Puedes agregar medicamentos, registrar tomas y recorrer las pantallas de inicio, medicamentos, historial y cuidador. Los cambios quedan guardados en el navegador que estés usando.

## ¿Qué problema aborda?

Llevar varios horarios de medicamentos puede ser difícil de organizar y recordar. MedAlerta reúne la agenda y el registro de tomas en un mismo lugar para que pacientes y cuidadores tengan una referencia sencilla del seguimiento diario.

## Funciones

- Registro y gestión de medicamentos, dosis y horarios.
- Recordatorios programados en la aplicación móvil.
- Registro de tomas e historial con fecha y hora.
- Resumen de actividad diaria.
- Acceso para pacientes y panel de seguimiento para cuidadores.

## Capturas

Las pantallas principales se pueden explorar directamente en la [demo web](https://medalerta-demo.onrender.com).

## Tecnologías

- React Native y Expo
- JavaScript
- Expo Notifications
- AsyncStorage
- Node.js, Express y PostgreSQL para la API

## Ejecutar la aplicación móvil

Requiere Node.js y npm.

```bash
npm install
npx expo start
```

Usa Expo Go o un emulador Android/iOS para abrir la aplicación. La API del proyecto está en `api/`.

## Estructura

```
app/       Pantallas y navegación móvil
api/       API REST y conexión con PostgreSQL
config/    Configuración de conexión de la app
assets/    Recursos visuales
demo/      Demo web interactiva
```

---

Desarrollado como proyecto de ingeniería de software.

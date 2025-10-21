# 📱 CHAT - Aplicación de Mensajería Instantánea

## 📋 Resumen del Proyecto

Aplicación de mensajería instantánea básica desarrollada en Angular con las siguientes características principales:

- ✅ Registro e inicio de sesión (email + contraseña y/o OTP)
- 🔑 Perfil con PIN único generado automáticamente
- 🔍 Búsqueda de usuarios por PIN o correo electrónico
- 💬 Chats 1:1 en tiempo real (WebSocket/WebRTC)
- 📤 Envío de texto, imágenes y estados
- 🔔 Notificaciones push
- 📱 Interfaz responsive y moderna

---

## 🎯 Funcionalidades Principales (MVP)

### 👤 Autenticación y Perfil
- **Registro de cuenta**: Email, contraseña, nombre, foto opcional
- **Generación automática de PIN único** al crear cuenta
- **Inicio de sesión**: Email + contraseña
- **Recuperación de contraseña** por email
- **Perfil de usuario**: PIN, nombre, foto, estado

### 🔍 Búsqueda y Contactos
- Buscar usuarios por PIN exacto
- Buscar usuarios por correo electrónico
- Envío de solicitud de contacto (opcional)
- Permitir mensajes directos al encontrar usuario

### 💬 Mensajería
- Chat 1:1 en tiempo real
- Mensajes persistentes
- Historial por conversación
- Estados de mensaje (enviado, entregado, leído)

### 🔔 Notificaciones
- Push notifications para mensajes nuevos
- Notificaciones cuando el usuario está offline

### 🛡️ Seguridad y Privacidad
- Bloquear/reportar usuario
- Presencia opcional (en línea/última vez)
- Encriptación de datos

---

## 👥 Actores del Sistema

### 🆕 Usuario No Registrado
- Crear cuenta nueva
- Buscar usuarios (sin capacidad de enviar mensajes)

### ✅ Usuario Registrado
- Iniciar sesión
- Editar perfil personal
- Ver y compartir PIN único
- Buscar usuarios por PIN/correo
- Enviar y recibir mensajes
- Recibir notificaciones
- Bloquear/reportar usuarios

### ⚙️ Sistema
- Validar credenciales de usuario
- Gestionar conexiones WebSocket
- Almacenar y recuperar mensajes
- Generar PINs únicos
- Enviar notificaciones push

---

## 📋 Requisitos Funcionales

| ID | Descripción |
|---|---|
| **RF1** | El sistema debe permitir registro con email y generar PIN único automáticamente |
| **RF2** | El sistema debe permitir login y mantener sesión segura (JWT + refresh tokens) |
| **RF3** | El sistema debe permitir buscar por PIN exacto y por correo (búsqueda por coincidencia) |
| **RF4** | El sistema debe permitir iniciar chat 1:1 y entregar mensajes en tiempo real |
| **RF5** | El sistema debe almacenar mensajes (persistencia) y entregarlos cuando el usuario se conecte |
| **RF6** | El sistema debe enviar notificaciones push a usuarios offline |

---

## ⚡ Requisitos No Funcionales

### 🔐 Seguridad
- Autenticación segura con hash de contraseñas
- Tokens JWT para mantener sesiones
- Encriptación en tránsito (TLS)
- Validación de entrada de datos

### 🚀 Rendimiento
- Latencia baja en mensajería (WebSocket)
- Escalabilidad horizontal (API stateless)
- Estado almacenado en BD/cache
- Optimización de imágenes

### 🛡️ Privacidad
- Opción para eliminar mensajes localmente
- Opción para eliminar mensajes del servidor
- Control de privacidad de perfil

---

## 🏗️ Arquitectura del Sistema

### 📱 Frontend (Angular)
```
src/
├── app/
│   ├── auth/                 # Módulo de autenticación
│   │   ├── login/
│   │   ├── register/
│   │   └── forgot-password/
│   ├── chat/                 # Módulo de chat
│   │   ├── chat-list/
│   │   ├── chat-window/
│   │   └── message/
│   ├── profile/              # Módulo de perfil
│   │   ├── view-profile/
│   │   └── edit-profile/
│   ├── search/               # Búsqueda de usuarios
│   ├── shared/               # Componentes compartidos
│   │   ├── services/
│   │   ├── guards/
│   │   └── interceptors/
│   └── core/                 # Servicios principales
└── assets/
```

### 🔧 Servicios Principales
- **AuthService**: Manejo de autenticación y tokens
- **ChatService**: Gestión de mensajes y WebSocket
- **UserService**: Gestión de usuarios y perfiles
- **NotificationService**: Manejo de notificaciones
- **SearchService**: Búsqueda de usuarios

---

## 🛠️ Stack Tecnológico

### Frontend
- **Framework**: Angular 17+ con SSR
- **UI/UX**: Angular Material o Bootstrap
- **State Management**: NgRx (opcional)
- **WebSocket**: Socket.io-client o nativo
- **PWA**: Angular Service Worker

### Backend (Recomendado)
- **Runtime**: Node.js con Express/NestJS
- **Base de Datos**: PostgreSQL/MongoDB
- **Cache**: Redis
- **WebSocket**: Socket.io
- **Auth**: JWT + Passport.js
- **Storage**: AWS S3/Firebase Storage

### DevOps
- **Hosting**: Vercel/Netlify (Frontend), Railway/Heroku (Backend)
- **CI/CD**: GitHub Actions
- **Monitoring**: Sentry/LogRocket

---

## 📅 Roadmap de Desarrollo

### 🏃‍♂️ Fase 1: Fundación (Semanas 1-2)
- [ ] Configurar proyecto Angular
- [ ] Implementar sistema de autenticación
- [ ] Crear componentes básicos de UI
- [ ] Configurar routing y guards

### 🚀 Fase 2: Core Features (Semanas 3-4)
- [ ] Sistema de perfiles y PIN único
- [ ] Búsqueda de usuarios
- [ ] Chat básico con WebSocket
- [ ] Persistencia de mensajes

### ⭐ Fase 3: Features Avanzadas (Semanas 5-6)
- [ ] Notificaciones push
- [ ] Envío de imágenes
- [ ] Estados de mensaje
- [ ] Bloqueo/reporte de usuarios

### 🎨 Fase 4: Polish & Deploy (Semana 7)
- [ ] Optimización de rendimiento
- [ ] Testing completo
- [ ] Deployment y CI/CD
- [ ] Documentación final

---

## 🚀 Comandos de Desarrollo

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
ng serve

# Build para producción
ng build --prod

# Tests unitarios
ng test

# Tests e2e
ng e2e

# Linting
ng lint
```

---

## 📝 Casos de Uso Detallados

### 📋 CU-01: Registro de Usuario
**Actor**: Usuario no registrado
**Flujo Principal**:
1. Usuario accede a pantalla de registro
2. Ingresa email, contraseña, nombre
3. Opcionalmente sube foto de perfil
4. Sistema valida datos y crea cuenta
5. Sistema genera PIN único
6. Usuario recibe confirmación por email

### 🔐 CU-02: Inicio de Sesión
**Actor**: Usuario registrado
**Flujo Principal**:
1. Usuario ingresa email y contraseña
2. Sistema valida credenciales
3. Sistema genera JWT token
4. Usuario accede a dashboard principal

### 🔍 CU-03: Buscar Usuario
**Actor**: Usuario registrado
**Flujo Principal**:
1. Usuario ingresa PIN o email en búsqueda
2. Sistema busca usuarios coincidentes
3. Sistema muestra resultados
4. Usuario puede iniciar chat o enviar solicitud

### 💬 CU-04: Enviar Mensaje
**Actor**: Usuario registrado
**Flujo Principal**:
1. Usuario selecciona chat o inicia nuevo chat
2. Usuario escribe mensaje
3. Usuario envía mensaje
4. Sistema entrega mensaje en tiempo real
5. Sistema almacena mensaje en BD

---

## 🧪 Testing Strategy

### 🔧 Tests Unitarios
- Componentes Angular
- Servicios y guards
- Pipes y directivas
- Utilidades

### 🔄 Tests de Integración
- Flujos de autenticación
- WebSocket connections
- API calls

### 🎭 Tests E2E
- Flujo completo de registro
- Flujo completo de chat
- Navegación entre páginas

---

## 📊 Métricas y Analytics

### 📈 KPIs Principales
- Tiempo de carga de la aplicación
- Latencia de mensajes
- Tasa de registro exitoso
- Engagement de usuarios
- Retención de usuarios

### 🔍 Monitoreo
- Error tracking con Sentry
- Performance monitoring
- User analytics
- Real-time metrics

---

## 🤝 Contribución

1. Fork el repositorio
2. Crear rama feature (`git checkout -b feature/AmazingFeature`)
3. Commit cambios (`git commit -m 'Add: AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

---

## 👨‍💻 Autor

**Staillim** - [GitHub](https://github.com/Staillim)

---

⭐ ¡No olvides darle una estrella al repositorio si te parece útil!

---

## Development Information

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 17.3.17.

### Development server
Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`.

### Build
Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

### Running tests
Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

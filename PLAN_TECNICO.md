# 🛠️ Plan Técnico de Desarrollo - CHAT App

## 📋 Índice
1. [Análisis Técnico](#análisis-técnico)
2. [Arquitectura Detallada](#arquitectura-detallada)
3. [Plan de Implementación](#plan-de-implementación)
4. [Estructura de Base de Datos](#estructura-de-base-de-datos)
5. [APIs y Endpoints](#apis-y-endpoints)
6. [Seguridad](#seguridad)
7. [Performance y Optimización](#performance-y-optimización)

---

## 🔍 Análisis Técnico

### 📊 Complejidad del Proyecto
- **Nivel**: Intermedio-Avanzado
- **Duración estimada**: 6-8 semanas
- **Equipo recomendado**: 2-3 desarrolladores
- **Tecnologías principales**: Angular, Node.js, Socket.IO, PostgreSQL/MongoDB

### 🎯 Componentes Críticos
1. **Sistema de Autenticación** (JWT + Refresh Tokens)
2. **WebSocket para mensajería en tiempo real**
3. **Generador de PINs únicos**
4. **Sistema de notificaciones push**
5. **Manejo de archivos (imágenes)**

---

## 🏗️ Arquitectura Detallada

### 📱 Frontend Architecture (Angular)

```
src/
├── app/
│   ├── core/                          # Servicios singleton
│   │   ├── services/
│   │   │   ├── auth.service.ts
│   │   │   ├── websocket.service.ts
│   │   │   ├── notification.service.ts
│   │   │   └── storage.service.ts
│   │   ├── guards/
│   │   │   ├── auth.guard.ts
│   │   │   └── no-auth.guard.ts
│   │   ├── interceptors/
│   │   │   ├── auth.interceptor.ts
│   │   │   ├── error.interceptor.ts
│   │   │   └── loading.interceptor.ts
│   │   └── models/
│   │       ├── user.model.ts
│   │       ├── message.model.ts
│   │       └── chat.model.ts
│   │
│   ├── shared/                        # Componentes reutilizables
│   │   ├── components/
│   │   │   ├── loading-spinner/
│   │   │   ├── user-avatar/
│   │   │   ├── message-bubble/
│   │   │   └── confirmation-dialog/
│   │   ├── pipes/
│   │   │   ├── time-ago.pipe.ts
│   │   │   └── safe-url.pipe.ts
│   │   └── validators/
│   │       └── custom-validators.ts
│   │
│   ├── features/                      # Módulos funcionales
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   │   ├── login/
│   │   │   │   ├── register/
│   │   │   │   ├── forgot-password/
│   │   │   │   └── verify-email/
│   │   │   ├── services/
│   │   │   └── auth-routing.module.ts
│   │   │
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   │   ├── chat-list/
│   │   │   │   ├── user-search/
│   │   │   │   └── sidebar/
│   │   │   └── dashboard-routing.module.ts
│   │   │
│   │   ├── chat/
│   │   │   ├── components/
│   │   │   │   ├── chat-window/
│   │   │   │   ├── message-input/
│   │   │   │   ├── message-list/
│   │   │   │   └── typing-indicator/
│   │   │   ├── services/
│   │   │   │   └── chat.service.ts
│   │   │   └── chat-routing.module.ts
│   │   │
│   │   ├── profile/
│   │   │   ├── components/
│   │   │   │   ├── view-profile/
│   │   │   │   ├── edit-profile/
│   │   │   │   └── change-password/
│   │   │   └── profile-routing.module.ts
│   │   │
│   │   └── search/
│   │       ├── components/
│   │       │   ├── user-search/
│   │       │   └── search-results/
│   │       └── search-routing.module.ts
│   │
│   ├── layout/                        # Layout components
│   │   ├── header/
│   │   ├── sidebar/
│   │   └── footer/
│   │
│   └── app-routing.module.ts
└── environments/
    ├── environment.ts
    └── environment.prod.ts
```

### 🔧 Servicios Principales

#### AuthService
```typescript
interface AuthService {
  login(email: string, password: string): Observable<AuthResponse>
  register(userData: RegisterData): Observable<User>
  logout(): void
  refreshToken(): Observable<string>
  getCurrentUser(): Observable<User>
  isAuthenticated(): boolean
}
```

#### WebSocketService
```typescript
interface WebSocketService {
  connect(): void
  disconnect(): void
  joinRoom(chatId: string): void
  sendMessage(message: Message): void
  onMessage(): Observable<Message>
  onTyping(): Observable<TypingEvent>
  onUserOnline(): Observable<UserStatus>
}
```

#### ChatService
```typescript
interface ChatService {
  getChats(): Observable<Chat[]>
  getChatMessages(chatId: string): Observable<Message[]>
  sendMessage(chatId: string, content: string, type: MessageType): Observable<Message>
  createChat(userId: string): Observable<Chat>
  markAsRead(chatId: string): Observable<void>
}
```

---

## 🗂️ Estructura de Base de Datos

### 📊 Modelo de Datos (PostgreSQL)

```sql
-- Tabla de Usuarios
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    pin VARCHAR(10) UNIQUE NOT NULL,
    avatar_url VARCHAR(500),
    status VARCHAR(50) DEFAULT 'offline',
    last_seen TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabla de Chats
CREATE TABLE chats (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type VARCHAR(20) DEFAULT 'direct', -- 'direct' o 'group'
    name VARCHAR(100),
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabla de Participantes del Chat
CREATE TABLE chat_participants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chat_id UUID REFERENCES chats(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    role VARCHAR(20) DEFAULT 'member', -- 'admin', 'member'
    UNIQUE(chat_id, user_id)
);

-- Tabla de Mensajes
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chat_id UUID REFERENCES chats(id) ON DELETE CASCADE,
    sender_id UUID REFERENCES users(id),
    content TEXT NOT NULL,
    message_type VARCHAR(20) DEFAULT 'text', -- 'text', 'image', 'file'
    file_url VARCHAR(500),
    reply_to UUID REFERENCES messages(id),
    is_edited BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabla de Estado de Mensajes
CREATE TABLE message_status (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id UUID REFERENCES messages(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(20) DEFAULT 'sent', -- 'sent', 'delivered', 'read'
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(message_id, user_id)
);

-- Tabla de Tokens de Refresh
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(500) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tabla de Usuarios Bloqueados
CREATE TABLE blocked_users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    blocker_id UUID REFERENCES users(id) ON DELETE CASCADE,
    blocked_id UUID REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(blocker_id, blocked_id)
);

-- Índices para optimización
CREATE INDEX idx_users_pin ON users(pin);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_messages_chat_id ON messages(chat_id);
CREATE INDEX idx_messages_created_at ON messages(created_at);
CREATE INDEX idx_chat_participants_user_id ON chat_participants(user_id);
CREATE INDEX idx_message_status_user_id ON message_status(user_id);
```

---

## 🔌 APIs y Endpoints

### 🔐 Authentication Endpoints
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
GET    /api/auth/verify-email/:token
```

### 👤 User Endpoints
```
GET    /api/users/profile
PUT    /api/users/profile
GET    /api/users/search?q={query}&type={pin|email}
POST   /api/users/upload-avatar
PUT    /api/users/status
GET    /api/users/:id/profile
POST   /api/users/:id/block
DELETE /api/users/:id/unblock
```

### 💬 Chat Endpoints
```
GET    /api/chats
POST   /api/chats
GET    /api/chats/:id
DELETE /api/chats/:id
GET    /api/chats/:id/messages
POST   /api/chats/:id/messages
PUT    /api/chats/:id/messages/:messageId
DELETE /api/chats/:id/messages/:messageId
POST   /api/chats/:id/mark-read
```

### 🔔 Notification Endpoints
```
POST   /api/notifications/subscribe
DELETE /api/notifications/unsubscribe
GET    /api/notifications/settings
PUT    /api/notifications/settings
```

---

## 🛡️ Seguridad

### 🔐 Autenticación y Autorización
- **JWT Tokens** con expiración corta (15 minutos)
- **Refresh Tokens** con expiración larga (30 días)
- **Password hashing** con bcrypt (salt rounds: 12)
- **Rate limiting** en endpoints sensibles
- **Input validation** con class-validator

### 🔒 Configuración de Seguridad
```typescript
// JWT Configuration
export const JWT_CONFIG = {
  secret: process.env.JWT_SECRET,
  signOptions: {
    expiresIn: '15m',
    issuer: 'chat-app',
    audience: 'chat-users'
  }
};

// Password validation
export const PASSWORD_RULES = {
  minLength: 8,
  requireUppercase: true,
  requireLowercase: true,
  requireNumbers: true,
  requireSpecialChars: true
};

// Rate limiting
export const RATE_LIMITS = {
  login: { max: 5, windowMs: 15 * 60 * 1000 }, // 5 intentos por 15 min
  register: { max: 3, windowMs: 60 * 60 * 1000 }, // 3 intentos por hora
  search: { max: 100, windowMs: 60 * 1000 } // 100 búsquedas por minuto
};
```

### 🛡️ Validaciones Frontend
```typescript
// Validators para formularios
export const EMAIL_PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
export const PIN_PATTERN = /^[A-Z0-9]{8}$/;

// Validador personalizado para contraseña
export function strongPasswordValidator(control: AbstractControl) {
  const value = control.value;
  if (!value) return null;
  
  const errors: any = {};
  if (!/(?=.*[a-z])/.test(value)) errors.lowercase = true;
  if (!/(?=.*[A-Z])/.test(value)) errors.uppercase = true;
  if (!/(?=.*\d)/.test(value)) errors.number = true;
  if (!/(?=.*[@$!%*?&])/.test(value)) errors.special = true;
  if (value.length < 8) errors.minLength = true;
  
  return Object.keys(errors).length ? errors : null;
}
```

---

## ⚡ Performance y Optimización

### 📊 Estrategias de Optimización

#### Frontend
- **Lazy Loading** de módulos
- **OnPush Change Detection** en componentes
- **Virtual Scrolling** para listas de mensajes largas
- **Image optimization** con WebP y lazy loading
- **Service Worker** para cache
- **Bundle analysis** y tree shaking

#### Backend
- **Database indexing** en queries frecuentes
- **Connection pooling** para BD
- **Redis caching** para sesiones y datos frecuentes
- **Pagination** en listados
- **Image resizing** y compression
- **CDN** para assets estáticos

### 🔧 Configuración de Performance

```typescript
// Angular OnPush Strategy
@Component({
  selector: 'app-message-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `...`
})
export class MessageListComponent {
  @Input() messages: Message[] = [];
}

// Virtual Scrolling para mensajes
@Component({
  template: `
    <cdk-virtual-scroll-viewport itemSize="60" class="message-viewport">
      <div *cdkVirtualFor="let message of messages">
        <app-message-bubble [message]="message"></app-message-bubble>
      </div>
    </cdk-virtual-scroll-viewport>
  `
})
export class ChatWindowComponent {}

// Image lazy loading
@Component({
  template: `
    <img 
      [src]="imageSrc" 
      loading="lazy"
      [alt]="imageAlt"
      (error)="onImageError($event)">
  `
})
export class UserAvatarComponent {}
```

### 📈 Métricas de Performance

```typescript
// Performance monitoring
export class PerformanceService {
  measurePageLoad() {
    const navigation = performance.getEntriesByType('navigation')[0] as PerformanceNavigationTiming;
    return {
      domContentLoaded: navigation.domContentLoadedEventEnd - navigation.domContentLoadedEventStart,
      loadComplete: navigation.loadEventEnd - navigation.loadEventStart,
      firstPaint: this.getFirstPaint(),
      firstContentfulPaint: this.getFirstContentfulPaint()
    };
  }
  
  measureMessageDelivery(messageId: string, timestamp: number) {
    return performance.now() - timestamp;
  }
}
```

---

## 🧪 Plan de Testing

### 📋 Testing Strategy

#### Unit Tests (80% coverage mínimo)
```typescript
// Ejemplo: AuthService Test
describe('AuthService', () => {
  let service: AuthService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [AuthService]
    });
    service = TestBed.inject(AuthService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should login user successfully', () => {
    const mockResponse = { token: 'fake-token', user: mockUser };
    
    service.login('test@test.com', 'password').subscribe(response => {
      expect(response).toEqual(mockResponse);
    });

    const req = httpMock.expectOne('/api/auth/login');
    expect(req.request.method).toBe('POST');
    req.flush(mockResponse);
  });
});
```

#### Integration Tests
```typescript
// Ejemplo: Chat Integration Test
describe('Chat Integration', () => {
  it('should send and receive messages in real-time', async () => {
    const chatService = TestBed.inject(ChatService);
    const wsService = TestBed.inject(WebSocketService);
    
    // Simular conexión WebSocket
    wsService.connect();
    
    // Enviar mensaje
    const message = await chatService.sendMessage('chat-1', 'Hello World!', 'text').toPromise();
    
    // Verificar que se recibe por WebSocket
    wsService.onMessage().subscribe(receivedMessage => {
      expect(receivedMessage.id).toBe(message.id);
      expect(receivedMessage.content).toBe('Hello World!');
    });
  });
});
```

#### E2E Tests (Cypress/Playwright)
```typescript
// Ejemplo: E2E Test completo
describe('Chat Flow', () => {
  it('should complete full chat workflow', () => {
    // Registro
    cy.visit('/register');
    cy.get('[data-cy=email]').type('user1@test.com');
    cy.get('[data-cy=password]').type('StrongPass123!');
    cy.get('[data-cy=name]').type('Test User');
    cy.get('[data-cy=submit]').click();
    
    // Login
    cy.url().should('include', '/login');
    cy.get('[data-cy=email]').type('user1@test.com');
    cy.get('[data-cy=password]').type('StrongPass123!');
    cy.get('[data-cy=login]').click();
    
    // Búsqueda de usuario
    cy.url().should('include', '/dashboard');
    cy.get('[data-cy=search]').type('ABC12345');
    cy.get('[data-cy=search-result]').first().click();
    
    // Envío de mensaje
    cy.get('[data-cy=message-input]').type('Hello from E2E test!');
    cy.get('[data-cy=send-button]').click();
    
    // Verificar mensaje enviado
    cy.get('[data-cy=message-bubble]').should('contain', 'Hello from E2E test!');
  });
});
```

---

## 📦 Deployment y DevOps

### 🚀 CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linting
      run: npm run lint
    
    - name: Run unit tests
      run: npm run test:ci
    
    - name: Run E2E tests
      run: npm run e2e:ci

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build application
      run: npm run build --prod
    
    - name: Upload build artifacts
      uses: actions/upload-artifact@v3
      with:
        name: dist
        path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
    - name: Download build artifacts
      uses: actions/download-artifact@v3
      with:
        name: dist
    
    - name: Deploy to Vercel
      uses: amondnet/vercel-action@v20
      with:
        vercel-token: ${{ secrets.VERCEL_TOKEN }}
        vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
        vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
        working-directory: ./
```

### 🌐 Configuración de Hosting

#### Frontend (Vercel)
```json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "env": {
    "PRODUCTION": "true"
  }
}
```

#### Backend (Railway/Heroku)
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

---

## 📊 Monitoreo y Analytics

### 📈 Métricas Clave
- **Performance**: Core Web Vitals, tiempo de carga
- **Errores**: Rate de errores, crashes, excepciones
- **Engagement**: Mensajes por día, usuarios activos
- **Business**: Tasa de registro, retención de usuarios

### 🔧 Herramientas de Monitoreo
```typescript
// Sentry configuration
import * as Sentry from '@sentry/angular';

Sentry.init({
  dsn: environment.sentryDsn,
  environment: environment.production ? 'production' : 'development',
  tracesSampleRate: 1.0,
});

// Google Analytics
import { GoogleAnalytics } from '@angular/google-analytics';

// Custom events tracking
export class AnalyticsService {
  trackUserAction(action: string, category: string, label?: string) {
    gtag('event', action, {
      event_category: category,
      event_label: label
    });
  }
  
  trackMessageSent(chatType: 'direct' | 'group') {
    this.trackUserAction('message_sent', 'chat', chatType);
  }
}
```

---

## 📋 Checklist de Desarrollo

### ✅ Fase 1: Setup y Autenticación
- [ ] Configurar proyecto Angular con SSR
- [ ] Configurar linting y prettier
- [ ] Implementar sistema de autenticación
- [ ] Crear guards y interceptors
- [ ] Configurar routing básico
- [ ] Implementar registro de usuarios
- [ ] Implementar login/logout
- [ ] Generar PIN único al registro
- [ ] Tests unitarios para auth

### ✅ Fase 2: Perfiles y Búsqueda
- [ ] Componente de perfil de usuario
- [ ] Edición de perfil
- [ ] Upload de avatar
- [ ] Sistema de búsqueda por PIN
- [ ] Sistema de búsqueda por email
- [ ] Validaciones de formularios
- [ ] Tests de componentes

### ✅ Fase 3: Chat en Tiempo Real
- [ ] Configurar WebSocket service
- [ ] Componente de lista de chats
- [ ] Componente de ventana de chat
- [ ] Envío de mensajes texto
- [ ] Recepción de mensajes
- [ ] Estados de mensaje
- [ ] Persistencia de mensajes
- [ ] Tests de integración WebSocket

### ✅ Fase 4: Features Avanzadas
- [ ] Envío de imágenes
- [ ] Notificaciones push
- [ ] Indicador de escritura
- [ ] Estados de usuario (online/offline)
- [ ] Sistema de bloqueo
- [ ] Eliminación de mensajes
- [ ] Tests E2E completos

### ✅ Fase 5: Polish y Deploy
- [ ] Optimización de performance
- [ ] PWA configuration
- [ ] Error handling completo
- [ ] Loading states
- [ ] Configurar CI/CD
- [ ] Deploy a producción
- [ ] Monitoreo y analytics
- [ ] Documentación final

---

¡Este plan técnico detallado te guiará paso a paso en el desarrollo de tu aplicación de chat! 🚀
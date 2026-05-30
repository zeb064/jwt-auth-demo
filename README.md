# JWT Auth Demo

Sistema de autenticación seguro con JWT y Refresh Tokens implementado en Node.js.

## Stack

- **Node.js** + **Express**
- **MongoDB Atlas** (Mongoose ODM)
- **JWT** (jsonwebtoken)
- **bcryptjs** para hash de contraseñas

## Requisitos

- Node.js 18+
- Cuenta gratuita en [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register)
- npm

## Instalación

```bash
git clone https://github.com/zeb064/jwt-auth-demo
cd jwt-auth-demo
npm install
```

## Configuración

### 1. MongoDB Atlas

1. Crea un cluster M0 (Free Tier) en MongoDB Atlas.
2. En **Database Access** → crea un usuario con rol "Read and write to any database".
3. En **Network Access** → agrega tu IP actual (o `0.0.0.0/0` para desarrollo).
4. En **Clusters** → Connect → Drivers → copia el connection string.

### 2. Variables de entorno

Copia el archivo `.env.example` a `.env`:

```bash
cp .env.example .env
```

Edita `.env` con tus valores:

```env
PORT=5000
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/jwt-auth
JWT_SECRET=<clave_secreta_aleatoria>
NODE_ENV=development
```

> **Nota:** Si tu conexión falla con `querySrv ECONNREFUSED`, usa el formato directo:
> ```
> MONGO_URI=mongodb://<user>:<password>@<shard-00-00>.mongodb.net:27017,<shard-00-01>.mongodb.net:27017,<shard-00-02>.mongodb.net:27017/jwt-auth?ssl=true&replicaSet=<replica-set>&authSource=admin
> ```

## Uso

```bash
# Desarrollo (con recarga automática)
npm run dev

# Producción
npm start
```

Servidor corriendo en `http://localhost:5000`.

## Endpoints

### `GET /`
Lista de endpoints disponibles.

### `POST /api/auth/register`
Registrar un nuevo usuario.

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@test.com","password":"123456"}'
```

### `POST /api/auth/login`
Iniciar sesión y obtener un JWT.

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"123456"}'
```

### `GET /api/profile/me`
Obtener perfil del usuario autenticado (protegido).

```bash
curl http://localhost:5000/api/profile/me \
  -H "Authorization: Bearer <TOKEN>"
```

## Estructura

```
jwt-auth-demo/
├── server.js              # Punto de entrada
├── config/
│   └── db.js              # Conexión a MongoDB
├── middleware/
│   └── auth.js            # Middleware de verificación JWT
├── models/
│   └── user.js            # Modelo de usuario (Mongoose)
├── routes/
│   ├── auth.js            # Rutas de autenticación
│   └── profile.js         # Rutas de perfil
├── .env                   # Variables de entorno (no commitear)
├── .env.example           # Plantilla de variables de entorno
└── .gitignore
```

## Licencia

MIT

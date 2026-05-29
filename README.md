# JWT Auth Demo

Sistema de autenticación seguro con JWT y Refresh Tokens usando Node.js, Express y PostgreSQL (Neon).

## Tecnologías
- Node.js + Express
- JWT (JSON Web Tokens)
- PostgreSQL (Neon)
- bcryptjs
- cookie-parser

## Requisitos
- Node.js instalado
- Cuenta en [Neon](https://neon.tech)

## Instalación

1. Clona el repositorio:
git clone https://github.com/KEVINPEREA-UNI/jwt-auth-demo.git
cd jwt-auth-demo

2. Instala las dependencias:
npm install

3. Crea el archivo `.env` con tus variables:
DATABASE_URL=tu_connection_string_de_neon
JWT_SECRET=tu_clave_secreta
REFRESH_TOKEN_SECRET=tu_clave_refresh
PORT=3000

4. Corre el servidor:
npx nodemon server.js

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | /api/auth/register | Registrar usuario |
| POST | /api/auth/login | Iniciar sesión |
| GET | /api/profile/me | Perfil (protegido) |
| POST | /api/auth/refresh | Renovar token |
| POST | /api/auth/logout | Cerrar sesión |
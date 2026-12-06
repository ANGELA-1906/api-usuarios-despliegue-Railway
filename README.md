# API de Usuarios — Next.js, MySQL y JWT

API RESTful desarrollada con **Next.js (App Router)**, **MySQL (`mysql2`)**, **`bcryptjs`** y autenticación mediante **JSON Web Tokens (`jsonwebtoken`)**, configurada para desarrollo local y despliegue en **Railway**.

## Requisitos

- **Node.js** 22+
- **MySQL** 8+ (local con XAMPP o servicio MySQL en Railway)
- **npm**

## Variables de entorno

Copia `.env.example` a `.env.local` (en desarrollo local) o configura estas variables en **Railway**:

```env
MYSQLHOST=localhost
MYSQLPORT=3306
MYSQLUSER=root
MYSQLPASSWORD=
MYSQLDATABASE=appdb
JWT_SECRET=tu_clave_secreta_de_al_menos_32_caracteres

## Despliegue en Railway
* **URL pública:** `https://api-usuarios-despliegue-railway-production.up.railway.app`
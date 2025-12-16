# CRUD de Productos con Next.js y MongoDB

Una aplicación web para gestionar productos con autenticación de usuarios, construida con Next.js, MongoDB y Tailwind CSS.

## Características

- Autenticación de usuarios (registro e inicio de sesión)
- CRUD completo de productos (Crear, Leer, Actualizar, Eliminar)
- Base de datos MongoDB local
- Interfaz moderna con Tailwind CSS
- API RESTful con Next.js App Router

## Requisitos Previos

- Node.js 18+
- MongoDB instalado y corriendo en localhost:27017

### Instalación de MongoDB en Windows

1. Descarga MongoDB Community Server desde [mongodb.com](https://www.mongodb.com/try/download/community)
2. Instala el MSI
3. Asegúrate de que el servicio MongoDB esté corriendo

## Instalación

1. Clona o descarga el proyecto
2. Instala las dependencias:

```bash
npm install
```

3. Copia el archivo `.env.local` y configura las variables:

```env
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
MONGODB_URI=mongodb://localhost:27017/mi-crud-productos
```

## Uso

1. Inicia el servidor de desarrollo:

```bash
npm run dev
```

2. Abre [http://localhost:3000](http://localhost:3000) en tu navegador

3. Regístrate con un nuevo usuario o inicia sesión

4. Gestiona tus productos desde la página de productos

## Estructura del Proyecto

- `app/` - Páginas y API routes de Next.js
- `lib/` - Utilidades (conexión a MongoDB, autenticación)
- `models/` - Modelos de Mongoose (User, Product)
- `app/login/` - Página de inicio de sesión
- `app/register/` - Página de registro
- `app/products/` - Página de gestión de productos

## API Endpoints

- `POST /api/auth/register` - Registrar usuario
- `POST /api/auth/login` - Iniciar sesión
- `GET /api/products` - Obtener productos del usuario
- `POST /api/products` - Crear producto
- `PUT /api/products/[id]` - Actualizar producto
- `DELETE /api/products/[id]` - Eliminar producto

## Tecnologías Utilizadas

- Next.js 16
- React 19
- MongoDB con Mongoose
- Tailwind CSS
- TypeScript
- JWT para autenticación
- bcryptjs para hashing de contraseñas

##

Abre [http://localhost:3000](http://localhost:3000) con tu navegador para ver el resultado.

Puedes empezar a editar la página modificando `app/page.tsx`. La página se actualiza automáticamente a medida que editas el archivo.

Este proyecto utiliza [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) para optimizar y cargar automáticamente [Geist](https://vercel.com/font), una nueva familia de fuentes para Vercel.

## Más información

Para obtener más información sobre Next.js, consulta los siguientes recursos:

- [Documentación de Next.js](https://nextjs.org/docs) - conoce las características y la API de Next.js.

- [Aprende Next.js](https://nextjs.org/learn): un tutorial interactivo de Next.js.

Puedes consultar el repositorio de GitHub de Next.js. ¡Agradecemos tus comentarios y contribuciones!

## Implementar en Vercel

La forma más sencilla de implementar tu aplicación Next.js es usar la plataforma Vercel, de los creadores de Next.js.

Consulta nuestra documentación de implementación de Next.js para obtener más información.
```
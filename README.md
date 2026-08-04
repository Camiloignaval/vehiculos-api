# Camilo y Diego Asociados
## Sistema de Gestión de Vehículos

Backend/API del sistema de gestión de vehículos. Esta aplicación se encarga de autenticar usuarios, exponer las rutas REST, conectarse a MongoDB Atlas, subir imágenes a Cloudinary y calcular métricas para el dashboard.

Importante: el frontend del sistema no vive dentro de este repositorio inmediato, sino en la carpeta hermana `../autos-front` dentro de la raíz general `ProyectoAutos`.

## Descripción

El sistema completo permite:

- registrar vehículos con nombre, patente, fecha y precio de compra;
- asociar una imagen por vehículo;
- registrar gastos operativos;
- marcar vehículos como vendidos con fecha y precio de venta;
- calcular utilidad por unidad;
- consultar un dashboard con filtros por fecha y vehículo;
- visualizar métricas de inversión, ingresos, gastos, utilidad, margen, ROI y días promedio de venta.

Este repositorio (`autos-api`) cubre la parte backend de ese flujo.

## Arquitectura

```text
Usuario
   ↓
Frontend React + Vite (`../autos-front`) - Vercel
   ↓ HTTPS mediante `VITE_API_BASE`
API Node.js + Express (`autos-api`) - Render
   ├── MongoDB Atlas
   └── Cloudinary
```

## Despliegue / Infraestructura

| Componente | Tecnología | Hosting | URL pública |
|------------|------------|---------|-------------|
| Frontend | React + Vite | Vercel | Pendiente de completar |
| Backend / API | Node.js + Express | Render | Pendiente de completar |
| Base de datos | MongoDB + Mongoose | MongoDB Atlas | No aplica |
| Imágenes | Cloudinary | Cloudinary | No aplica |

Notas:

- En este repositorio no aparece una URL pública definitiva de Vercel ni de Render.
- El frontend usa `VITE_API_BASE` para apuntar a esta API.
- La API está preparada para ejecutarse con `npm start` usando `node src/index.js`.

## Frontend

El frontend está fuera de esta carpeta, en:

- `../autos-front`

Datos confirmados al revisar el proyecto hermano:

- stack: React 18 + Vite 5;
- variable de entorno usada para la API: `VITE_API_BASE`;
- fallback local de la API: `http://localhost:9494`;
- rutas del frontend:
  - `/login`
  - `/dashboard`
  - `/gestion`

Ejemplo mínimo de `.env` del frontend:

```env
VITE_API_BASE=http://localhost:9494
```

Comandos del frontend:

```bash
cd ../autos-front
npm install
npm run dev
```

Build del frontend:

```bash
cd ../autos-front
npm run build
```

## Backend / API

### Ubicación del código

La API está en esta misma carpeta:

- `autos-api/`

### Tecnologías principales

- Node.js
- Express 4
- Mongoose
- JSON Web Token
- Multer
- Cloudinary SDK
- Luxon
- Morgan
- CORS

### Instalación y ejecución local

```bash
npm install
npm run dev
```

Otros scripts detectados:

```bash
npm start
npm run create-user -- <usuario> <contrasena>
```

### Puerto

La API usa:

```env
PORT=9494
```

Si `PORT` no está definido, el backend igualmente usa `9494`.

### Rutas API reales

Ruta base:

- `GET /`

Autenticación:

- `POST /api/auth/login`

Vehículos:

- `GET /api/vehicles`
- `POST /api/vehicles`
- `PATCH /api/vehicles/:id/sell`

Gastos:

- `GET /api/expenses`
- `POST /api/expenses`
- `DELETE /api/expenses/:id`
- `GET /api/expenses/summary`

Métricas:

- `GET /api/metrics`

### Autenticación JWT

La API:

- recibe `username` y `password` en `POST /api/auth/login`;
- valida el usuario contra MongoDB;
- firma un token con `JWT_SECRET`;
- protege `vehicles`, `expenses` y `metrics` mediante `authMiddleware`;
- espera `Authorization: Bearer <token>` en requests autenticadas.

### Comportamiento relevante

- `GET /api/vehicles` admite `showAll=true` para incluir vendidos.
- `POST /api/vehicles` acepta `multipart/form-data` con campo `image`.
- `PATCH /api/vehicles/:id/sell` marca un vehículo como vendido.
- `GET /api/metrics` acepta filtros `startDate`, `endDate` y `vehicleId`.

## Variables de entorno

No incluyas secretos reales. Los nombres reales detectados en el proyecto son:

### Frontend

```env
VITE_API_BASE=https://api-ejemplo.onrender.com
```

### Backend

```env
PORT=9494
MONGO_URI=mongodb+srv://USUARIO:PASSWORD@CLUSTER/vehiculosApp?retryWrites=true&w=majority
JWT_SECRET=CAMBIAR_POR_UN_SECRET_SEGURO
CLOUDINARY_CLOUD_NAME=TU_CLOUD_NAME
CLOUDINARY_API_KEY=TU_API_KEY
CLOUDINARY_API_SECRET=TU_API_SECRET
```

## Base de datos

La API usa MongoDB Atlas mediante Mongoose.

Datos confirmados:

- variable de conexión: `MONGO_URI`
- base observada en la cadena local: `vehiculosApp`

Modelos / colecciones detectados:

- `User`
  - `username`
  - `password`
- `Vehicle`
  - `name`
  - `patente`
  - `purchaseDate`
  - `purchasePrice`
  - `soldDate`
  - `soldPrice`
  - `imageUrl`
- `Expense`
  - `vehicleId`
  - `date`
  - `name`
  - `amount`

## Cloudinary

Las imágenes de vehículos se suben a Cloudinary desde la API.

Configuración confirmada:

- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`

Carpeta configurada para las subidas:

- `vehiculosApp/<patente>`

MongoDB guarda la URL pública resultante en el campo `imageUrl`.

## Deploy del frontend en Vercel

Resumen del flujo esperado:

1. Se hace `git push` a la rama conectada en Vercel.
2. Vercel detecta el proyecto Vite en `../autos-front`.
3. Ejecuta `npm run build`.
4. Publica `dist`.
5. Usa `VITE_API_BASE` para apuntar a esta API.
6. El `vercel.json` del frontend resuelve las rutas SPA hacia `index.html`.

## Deploy de la API en Render

Resumen del flujo esperado:

1. Render conecta el repositorio.
2. Usa `autos-api` como raíz del servicio.
3. Instala dependencias con `npm install`.
4. Inicia la API con `npm start`.
5. Carga variables de entorno del backend.
6. La API se conecta a MongoDB Atlas y Cloudinary.

Puntos a revisar:

- start command detectado: `npm start`
- proceso real: `node src/index.js`
- CORS en producción debería permitir el dominio real del frontend

Nota:

- hoy el código usa `app.use(cors())`, sin restricción explícita por origen.

## Flujo de producción

1. El usuario entra al frontend desplegado en Vercel.
2. React consume esta API usando `VITE_API_BASE`.
3. La API autentica con JWT.
4. La API lee y escribe datos en MongoDB Atlas.
5. Cuando hay una imagen, la API la sube a Cloudinary.
6. MongoDB guarda la información del vehículo y `imageUrl`.
7. El dashboard consulta `/api/metrics` para generar indicadores.

## Desarrollo local

Backend en una terminal:

```bash
cd autos-api
npm install
npm run dev
```

Frontend en otra terminal:

```bash
cd ../autos-front
npm install
npm run dev
```

Configuración local mínima:

- API: `http://localhost:9494`
- Frontend: `http://localhost:5173`
- Variable del frontend:

```env
VITE_API_BASE=http://localhost:9494
```

## Seguridad

- Nunca subir `.env`.
- Nunca subir una `MONGO_URI` real.
- Nunca subir `JWT_SECRET`.
- Nunca subir `CLOUDINARY_API_SECRET`.
- Configurar secretos en Vercel y Render, no en el repositorio.
- Mantener `.gitignore` actualizado.
- Si alguna credencial fue expuesta, rotarla de inmediato.

## Estructura del proyecto

Estructura real de este backend:

```text
autos-api/
├── scripts/
│   └── fix_dates.js
├── src/
│   ├── lib/
│   │   └── cloudinary.js
│   ├── models/
│   │   ├── Expense.js
│   │   ├── User.js
│   │   └── Vehicle.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── expenses.js
│   │   ├── metrics.js
│   │   └── vehicles.js
│   ├── createUser.js
│   ├── db.js
│   ├── index.js
│   └── seed.js
├── uploads/
├── package.json
├── vercel.json
└── README.md
```

## Troubleshooting

### CORS

Si el frontend no puede llamar a la API:

- revisar `VITE_API_BASE`;
- revisar el dominio real del frontend en Vercel;
- restringir CORS correctamente en producción si hace falta.

### `VITE_API_BASE` mal configurada

Síntomas comunes:

- el login falla;
- el navegador intenta llamar a localhost en producción;
- aparecen errores de red o `404`.

### MongoDB Atlas Network Access

Si la API no conecta:

- revisar `MONGO_URI`;
- revisar usuario y clave cargados como variables;
- revisar `Network Access` en Atlas.

### Cloudinary "Must supply api_key"

Revisar:

- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`

### Diferencias de mayúsculas/minúsculas en Render/Linux

Como producción corre en Linux, revisar:

- nombres exactos de archivos;
- imports con el mismo casing;
- rutas relativas correctas.

### Rutas SPA en Vercel

Si al recargar `/dashboard` o `/gestion` falla el frontend:

- revisar el `vercel.json` del frontend;
- confirmar que redirige a `index.html`.

### Fechas corridas o desfase horario

La API usa `Luxon` con `America/Santiago` en gastos y métricas. Si notas desfases:

- validar que el frontend envíe `YYYY-MM-DD`;
- revisar timezone local del navegador;
- usar `scripts/fix_dates.js` solo en un entorno controlado.

## Estado de la documentación

Este README fue creado en la raíz de `autos-api`, pero documenta la relación real entre:

- `autos-api`
- `../autos-front`

Pendientes explícitos:

- URL pública del frontend en Vercel.
- URL pública de la API en Render.

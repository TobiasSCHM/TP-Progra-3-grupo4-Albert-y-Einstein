# 🎸 SoundStore — Kiosco de autoservicio para instrumentos musicales

Proyecto grupal de la cátedra **Programación 3** — Tecnicatura Universitaria en Programación, UTN Facultad Regional Avellaneda.

SoundStore simula un kiosco de autoservicio: el cliente navega el catálogo de guitarras y bajos, arma su carrito y confirma la compra sin intervención de un vendedor. Un panel de administración permite gestionar el catálogo.

> Es un proyecto académico: la compra se **registra y genera un ticket**, pero no integra ninguna pasarela de pago.

## 📸 Capturas

### Cliente

| Bienvenida | Catálogo |
|---|---|
| ![Pantalla de bienvenida](docs/capturas/01-bienvenida.png) | ![Catálogo de productos](docs/capturas/02-catalogo.png) |

| Carrito | Confirmación de compra |
|---|---|
| ![Carrito de compras](docs/capturas/03-carrito.png) | ![Modal de confirmación](docs/capturas/04-confirmacion.png) |

**Ticket de compra** (descargable en PDF):

![Ticket de compra](docs/capturas/05-ticket.png)

### Panel de administración

| Login | Dashboard |
|---|---|
| ![Login del administrador](docs/capturas/06-admin-login.png) | ![Dashboard de productos](docs/capturas/07-admin-dashboard.png) |

![Alta de producto](docs/capturas/08-admin-alta-producto.png)

## 🧩 Funcionalidades

**Cliente**
- Ingreso con el nombre del cliente y catálogo con filtro por categoría (Guitarras / Bajos) y paginación.
- Carrito con control de cantidades y modal de confirmación antes de comprar.
- Registro de la venta con múltiples productos y cantidades.
- Ticket de compra en pantalla y descarga en **PDF generado en el servidor con Puppeteer**.
- Modo oscuro.

**Panel de administración** (`/admin`)
- Login con sesión por **cookie firmada** (4 horas).
- Alta, edición y baja lógica de productos, con carga de imagen (jpg, jpeg, png, webp, máx. 5 MB).
- Dashboard con los productos agrupados por categoría y las últimas ventas.

**API REST** (`/api`)
- Login de usuarios con **JWT** (expira en 4 horas); contraseñas hasheadas con bcrypt.
- Productos: listado y listado paginado (públicos); alta, modificación y baja protegidas con token.
- Ventas: alta, listado y generación del ticket en PDF.

## 🛠️ Stack

- **Backend:** Node.js, Express 5, Sequelize (ORM), PostgreSQL.
- **Autenticación:** JWT (`jsonwebtoken`) para la API y cookies firmadas (`cookie-parser`) para el panel.
- **Otros:** `bcrypt`, `multer`, `cors`, `dotenv`, `ejs`, `puppeteer`.
- **Frontend:** HTML, CSS y JavaScript sin frameworks, servido como estático por el mismo Express. Vistas EJS para el panel.

## 📁 Estructura

```
├── backend/
│   ├── app.js                # Punto de entrada y configuración de Express
│   └── src/
│       ├── controllers/      # Lógica de productos, ventas y usuarios
│       ├── middlewares/      # requireJWT, requireAuth, validaciones, subida de imágenes
│       ├── models/           # User, Product, Sale y tabla intermedia SaleProducts (con cantidad)
│       ├── routes/           # Rutas de la API y del panel de administración
│       ├── views/            # Vistas EJS (panel y plantilla del ticket PDF)
│       ├── database.js       # Conexión a PostgreSQL con Sequelize
│       ├── seed.js           # Carga 20 productos de ejemplo (las guitarras con foto)
│       ├── crearAdmin.js     # Crea el primer usuario administrador
│       └── public/
│           ├── images/       # Logo y fotos de los productos del seed (images/productos)
│           └── uploads/      # Imágenes que sube el administrador desde el panel
└── frontend/                 # Catálogo, carrito y ticket
```

## 🔑 Modelo de datos

- **User**: `user_email` (único), `user_password` (hash).
- **Product**: nombre, precio, descripción, imagen, categoría y `product_active` (baja lógica).
- **Sale**: nombre del cliente, total y fecha. Se relaciona con **Product** de muchos a muchos mediante `SaleProducts`, que guarda la **cantidad** de cada producto.

## 🚀 Cómo correrlo

**Requisitos:** Node.js 18 o superior y PostgreSQL.

```bash
# 1. Clonar e instalar
git clone https://github.com/TobiasSCHM/TP-Progra-3-grupo4-Albert-y-Einstein.git
cd TP-Progra-3-grupo4-Albert-y-Einstein/backend
npm install

# 2. Crear la base de datos (en psql o pgAdmin)
#    CREATE DATABASE soundstore;
```

3. Crear el archivo `backend/.env`:

```
DB_NAME=soundstore
DB_USER=postgres
DB_PASSWORD=<tu_password>
DB_HOST=localhost
DB_PORT=5432
JWT_SECRET=<un_secreto_largo>
COOKIE_SECRET=<otro_secreto_largo>
PORT=3000
```

```bash
# 4. Levantar el servidor (crea las tablas al iniciar)
npm run dev        # con nodemon
# o: npm start

# 5. En otra terminal: cargar productos y crear el administrador
npm run seed
node src/crearAdmin.js
```

`npm run seed` carga 20 productos (10 guitarras y 10 bajos). Las guitarras vienen con foto, guardada en `backend/src/public/images/productos/`; los bajos quedan sin imagen y se pueden cargar desde el panel (**Dashboard → Editar → Imagen**). Las imágenes que sube el administrador se guardan en `backend/src/public/uploads/`.

- Catálogo: <http://localhost:3000>
- Panel de administración: <http://localhost:3000/admin/login>
  — usuario `admin@soundstore.com`, contraseña `admin123` (**cambiala** si lo desplegás en algún lado).

> El primer administrador se crea con `crearAdmin.js` porque el alta de usuarios por la API (`POST /api/users/alta`) exige un token, y todavía no existe ningún usuario que pueda obtenerlo.

### Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| El catálogo aparece vacío | La base no tiene productos: corré `npm run seed`. Podés confirmarlo en <http://localhost:3000/api/product/listar> (si devuelve `[]`, falta el seed). |
| El catálogo no carga o no hay estilos | Entrá siempre por <http://localhost:3000>. El frontend lo sirve Express: abrir los HTML con doble clic o con Live Server no funciona. |
| El login del panel dice "Usuario no encontrado" | Todavía no existe el administrador: corré `node src/crearAdmin.js` (usa la misma base que el `.env`). |
| `password authentication failed` / `database "soundstore" does not exist` | Revisá `DB_PASSWORD` y `DB_NAME` del `.env` y que hayas creado la base. |
| `ECONNREFUSED` al arrancar | PostgreSQL no está iniciado. |
| `Cannot find module './src/routes/userRoutes'` | El archivo de rutas de usuario debe llamarse exactamente `userRoutes.js` (Linux distingue mayúsculas). |

### Probar la API con JWT

```bash
# Login: devuelve { "token": "..." }
curl -X POST http://localhost:3000/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"user_email":"admin@soundstore.com","user_password":"admin123"}'

# Rutas protegidas: enviar el token en el header
#   Authorization: Bearer <token>
```

| Método | Ruta | Acceso |
|---|---|---|
| POST | `/api/users/login` | Público |
| POST | `/api/users/alta` | JWT |
| GET | `/api/product/listar` | Público |
| GET | `/api/product/listarPaginado?pagina=1&limite=6` | Público |
| POST | `/api/product/alta` | JWT |
| PUT | `/api/product/modificar/:id` | JWT |
| DELETE | `/api/product/baja/:id` | JWT (baja lógica) |
| GET | `/api/sales/listar` | Público |
| POST | `/api/sales/alta` | Público |
| GET | `/api/sales/:id/ticket-pdf` | Público |

## 👥 Autores

- **Luca Famozo**
- **Tobias Schmidt**

---

*Proyecto académico realizado con fines educativos — UTN Avellaneda.*

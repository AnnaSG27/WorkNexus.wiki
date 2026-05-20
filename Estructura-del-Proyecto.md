# Estructura del Proyecto

WorkNexus está organizado como una aplicación web desacoplada entre backend, frontend, base de datos e infraestructura.

## Estructura general

- WorkNexus/
  - BACKEND/
  - FRONTEND/
  - images_wiki/
  - docker-compose.yml
  - README.md
  - ONBOARDING.md
  - .gitignore

## Backend

Ubicación: `/BACKEND`

El backend está desarrollado con Django y Django REST Framework. Se encarga de la autenticación, la lógica del negocio, la API REST, la conexión con PostgreSQL, pagos, órdenes, reseñas y facturación.

### Apps principales del backend

- `Authentication/`: usuarios, login, perfiles de cliente y freelancer.
- `Services/`: servicios ofrecidos por freelancers.
- `Projects/`: proyectos publicados por clientes, postulaciones y favoritos.
- `order/`: órdenes generadas desde servicios o proyectos.
- `payments/`: pagos con Stripe y wallet.
- `Reviews/`: calificaciones y reseñas.
- `facturas/`: generación y almacenamiento de facturas.
- `Messaging/`: mensajería interna.
- `WorkNexus/`: configuración principal del proyecto Django.

## Modelos principales

### Authentication

Contiene:

- `User`
- `ClientProfile`
- `FreelancerProfile`

Responsabilidad:

- Gestionar usuarios.
- Manejar perfiles de clientes.
- Manejar perfiles de freelancers.
- Almacenar información como ciudad, país, empresa, biografía, CV y saldo de wallet.

### Services

Contiene:

- `Service`

Responsabilidad:

- Registrar servicios freelance.
- Asociar servicios a freelancers.
- Manejar categoría, precio, tiempo de entrega y estado activo.

### Projects

Contiene:

- `Project`
- `ProjectApplication`
- `ProjectFavorite`

Responsabilidad:

- Publicar proyectos.
- Permitir postulaciones de freelancers.
- Guardar proyectos favoritos.
- Manejar estados como abierto, en ejecución, finalizado o cerrado.

### order

Contiene:

- `Order`

Responsabilidad:

- Crear órdenes desde servicios o proyectos.
- Relacionar cliente, freelancer, servicio, proyecto o postulación.
- Manejar estados como sin iniciar, en proceso, terminado o cancelado.

### payments

Contiene:

- `Payment`
- `WalletTopUp`

Responsabilidad:

- Registrar pagos asociados a órdenes.
- Manejar pagos por Stripe o wallet.
- Registrar recargas de saldo del cliente.

### Reviews

Contiene:

- `Review`

Responsabilidad:

- Registrar calificaciones.
- Asociar reseñas a proyectos, clientes y freelancers.
- Manejar reputación dentro de la plataforma.

### facturas

Contiene:

- `Factura`

Responsabilidad:

- Asociar facturas a pagos.
- Guardar número de factura.
- Almacenar archivo PDF de factura.

## Frontend

Ubicación: `/FRONTEND`

El frontend está desarrollado con React + Vite. Se encarga de la interfaz de usuario, navegación, formularios y consumo de la API REST del backend.

Responsabilidades:

- Mostrar vistas principales.
- Consumir endpoints del backend.
- Gestionar navegación del usuario.
- Separar componentes reutilizables.
- Mostrar servicios, proyectos, pagos, órdenes y perfiles.

## Base de datos

Motor utilizado: `PostgreSQL`

La base de datos almacena:

- Usuarios
- Perfiles de cliente
- Perfiles de freelancer
- Servicios
- Proyectos
- Postulaciones
- Favoritos
- Órdenes
- Pagos
- Recargas de wallet
- Reseñas
- Facturas

## Infraestructura

El proyecto está preparado para ejecutarse con Docker y Docker Compose.

Archivos principales:

- `Dockerfile`
- `docker-compose.yml`

Comando de ejecución:

`docker-compose up --build`

## Documentación

La documentación del proyecto se encuentra en:

- `README.md`
- `ONBOARDING.md`
- Wiki de GitHub

## Resumen

| Componente | Responsabilidad |
|---|---|
| `BACKEND/` | API REST y lógica del negocio |
| `Authentication/` | Usuarios y perfiles |
| `Services/` | Servicios freelance |
| `Projects/` | Proyectos, postulaciones y favoritos |
| `order/` | Órdenes de trabajo |
| `payments/` | Pagos y wallet |
| `Reviews/` | Calificaciones y reseñas |
| `facturas/` | Facturación |
| `Messaging/` | Mensajería interna |
| `FRONTEND/` | Interfaz web en React |
| `PostgreSQL` | Persistencia de datos |
| `Docker` | Ejecución del entorno |
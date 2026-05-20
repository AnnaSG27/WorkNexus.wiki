# Funcionalidades

WorkNexus cuenta con funcionalidades orientadas a conectar clientes con freelancers mediante publicación de proyectos, oferta de servicios, gestión de órdenes, pagos, reseñas y facturación.

## 1. Gestión de usuarios

La plataforma permite el registro y manejo de diferentes tipos de usuarios:

- Cliente
- Freelancer

Cada usuario puede tener información básica como:

- Nombre de usuario
- Ciudad
- País

Además, según el tipo de usuario, se maneja un perfil específico.

### Cliente

El cliente puede:

- Registrar información de empresa.
- Consultar su saldo en wallet.
- Publicar proyectos.
- Contratar servicios.
- Realizar pagos.
- Calificar freelancers.

### Freelancer

El freelancer puede:

- Crear su perfil profesional.
- Agregar biografía.
- Subir hoja de vida.
- Publicar servicios.
- Postularse a proyectos.
- Recibir órdenes.
- Recibir reseñas.

## 2. Gestión de servicios

Los freelancers pueden publicar servicios dentro de la plataforma.

Cada servicio contiene:

- Título
- Descripción
- Categoría
- Precio
- Tiempo estimado de entrega
- Estado activo/inactivo

Categorías disponibles:

- Desarrollo
- Diseño
- Marketing

Esta funcionalidad permite que los clientes puedan explorar servicios y contratar freelancers directamente.

## 3. Gestión de proyectos

Los clientes pueden publicar proyectos para que los freelancers se postulen.

Cada proyecto incluye:

- Título
- Descripción
- Categoría
- Presupuesto
- Tiempo estimado
- Ubicación
- Habilidades requeridas
- URL de referencia
- Fecha límite
- Modalidad
- Estado del proyecto

Modalidades disponibles:

- Remoto
- Híbrido
- Presencial

Estados del proyecto:

- Abierto
- En revisión
- En ejecución
- Finalizado
- Cerrado

## 4. Postulación a proyectos

Los freelancers pueden postularse a proyectos publicados por clientes.

Cada postulación permite registrar:

- Freelancer interesado
- Proyecto asociado
- Carta de presentación
- Presupuesto propuesto
- Estado de la postulación

Estados posibles:

- Pendiente
- En revisión
- Aceptada
- Rechazada
- Retirada

Cuando una postulación es aceptada, el proyecto cambia a estado de ejecución y las demás postulaciones pueden ser rechazadas automáticamente.

## 5. Proyectos favoritos

Los freelancers pueden guardar proyectos como favoritos.

Esta funcionalidad permite:

- Marcar proyectos de interés.
- Consultarlos posteriormente.
- Evitar duplicados entre un mismo freelancer y proyecto.

## 6. Gestión de órdenes

La plataforma permite crear órdenes de trabajo a partir de:

- Un servicio contratado.
- Un proyecto con postulación aceptada.

Cada orden contiene:

- Cliente
- Freelancer
- Tipo de origen
- Servicio asociado
- Proyecto asociado
- Postulación asociada
- Título
- Descripción
- Presupuesto acordado
- Estado de la orden

Estados de la orden:

- Sin iniciar
- En proceso
- Terminado
- Cancelado

## 7. Gestión de pagos

WorkNexus incluye gestión de pagos asociados a órdenes.

Los pagos pueden realizarse mediante:

- Stripe
- Wallet

Cada pago almacena:

- Orden asociada
- Monto
- Moneda
- Método de pago
- Referencia del procesador
- Estado del pago

Estados del pago:

- Pendiente
- Pagado
- Fallido
- Liberado

## 8. Wallet del cliente

Los clientes cuentan con una wallet dentro de la plataforma.

Esta funcionalidad permite:

- Consultar saldo disponible.
- Registrar recargas.
- Asociar recargas a pagos mediante Stripe.
- Usar saldo para pagos dentro de la plataforma.

Estados de una recarga:

- Pendiente
- Pagada
- Fallida
- Cancelada

## 9. Reseñas y calificaciones

Los clientes pueden calificar a los freelancers después de finalizar un proyecto.

Cada reseña incluye:

- Proyecto asociado
- Cliente
- Freelancer
- Calificación de 1 a 5 estrellas
- Comentario
- Fecha de creación

Esta funcionalidad ayuda a construir reputación dentro de la plataforma.

## 10. Facturación

La plataforma permite generar facturas asociadas a pagos.

Cada factura contiene:

- Pago asociado
- Número único de factura
- Archivo PDF
- Fecha de creación

Esto permite llevar trazabilidad de los pagos realizados dentro del sistema.

## 11. Mensajería interna

WorkNexus contempla un módulo de mensajería para facilitar la comunicación entre usuarios.

Esta funcionalidad permite apoyar la interacción entre clientes y freelancers durante procesos como:

- Negociación de proyectos.
- Seguimiento de órdenes.
- Comunicación sobre entregables.
- Resolución de dudas.

## 12. Consumo de API REST

El frontend consume los servicios expuestos por el backend mediante una API REST.

Esto permite separar responsabilidades:

- El frontend gestiona la interfaz.
- El backend procesa la lógica del negocio.
- La base de datos almacena la información.

## Resumen de funcionalidades

| Módulo | Funcionalidad principal |
|---|---|
| Authentication | Registro, usuarios y perfiles |
| Services | Publicación de servicios freelance |
| Projects | Publicación y gestión de proyectos |
| ProjectApplication | Postulaciones de freelancers |
| ProjectFavorite | Proyectos guardados como favoritos |
| order | Creación y seguimiento de órdenes |
| payments | Pagos con Stripe y wallet |
| WalletTopUp | Recargas de saldo |
| Reviews | Calificaciones y comentarios |
| facturas | Generación de facturas |
| Messaging | Comunicación interna |
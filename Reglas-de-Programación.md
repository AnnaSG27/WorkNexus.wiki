# Reglas de Programación

Las reglas de programación de WorkNexus se definen en buenas prácticas que mantuvieron el código organizado, legible y fácil de mantener.

## Organización del código

El proyecto debe mantener una separación clara entre backend, frontend e infraestructura.

- El backend se ubica en `BACKEND/`.
- El frontend se ubica en `FRONTEND/`.
- La documentación se gestiona en `README.md` y en la Wiki.
- Las imágenes de documentación se almacenan en `images_wiki/`.

## Backend

El backend está desarrollado con Django y Django REST Framework.

Reglas:

- Cada módulo debe estar separado por responsabilidad.
- La lógica de autenticación debe permanecer en `Authentication/`.
- Los servicios freelance deben manejarse en `Services/`.
- Los proyectos y postulaciones deben manejarse en `Projects/`.
- Las órdenes deben manejarse en `order/`.
- Los pagos deben manejarse en `payments/`.
- Las reseñas deben manejarse en `Reviews/`.
- Las facturas deben manejarse en `facturas/`.

## Modelos

Los modelos deben representar entidades reales del sistema.

Buenas prácticas:

- Usar nombres claros en singular.
- Definir relaciones con `ForeignKey`, `OneToOneField` o `ManyToManyField` según corresponda.
- Agregar `related_name` cuando facilite la lectura del código.
- Usar validadores para campos sensibles como precios, presupuestos y calificaciones.
- Mantener los estados mediante listas de opciones.

Ejemplos de estados:

- `abierto`
- `en_revision`
- `en_ejecucion`
- `finalizado`
- `cerrado`
- `pendiente`
- `pagado`
- `fallido`

## Vistas y API

Las vistas deben encargarse de recibir solicitudes, validar datos y devolver respuestas.

Reglas:

- No mezclar lógica pesada de negocio dentro de las vistas.
- Usar serializers para validar y transformar datos.
- Responder en formato JSON.
- Usar códigos HTTP adecuados.
- Mantener rutas claras y consistentes.

Ejemplos:

- `GET /api/projects/`
- `POST /api/projects/`
- `GET /api/services/`
- `POST /api/payments/`

## Servicios internos

La lógica reutilizable debe ubicarse en servicios internos cuando sea necesario.

Ubicación sugerida:

`BACKEND/<app>/services/`

Usos recomendados:

- Consumo de API externa.
- Procesamiento de pagos.
- Generación de facturas.
- Generación de reportes.
- Lógica de negocio reutilizable.

## Frontend

El frontend está desarrollado con React + Vite.

- Separar vistas en `pages/`.
- Separar componentes reutilizables en `components/`.
- Separar llamadas a la API en `services/`.
- Mantener rutas en `routes/`.
- Evitar repetir código visual.
- Mantener componentes pequeños y fáciles de entender.

## Componentes

Los componentes deben tener una responsabilidad clara.

- Usar nombres descriptivos.
- Evitar componentes demasiado largos.
- Reutilizar componentes para botones, tarjetas, formularios y listados.
- Separar lógica de presentación cuando sea necesario.

## Manejo de formularios

Los formularios deben validar la información antes de enviarla al backend.

- Validar campos obligatorios.
- Mostrar errores claros.
- No borrar la información ingresada si ocurre un error.
- Usar tipos de input adecuados.
- Enviar datos en formato JSON.

## Nombres y estilo

- Usar nombres claros y descriptivos.
- Mantener consistencia entre archivos, clases y funciones.
- Evitar abreviaciones innecesarias.
- Escribir código legible antes que código “ingenioso”.
- Comentar solo cuando aporte claridad real.

Convenciones sugeridas:

- Python: `snake_case`
- JavaScript: `camelCase`
- Componentes React: `PascalCase`
- Clases Django: `PascalCase`
- Constantes: `UPPER_CASE`

## Base de datos

- Todo cambio en modelos debe ir acompañado de migraciones.
- No modificar directamente la base de datos.
- Usar el ORM de Django.
- Validar datos antes de guardarlos.
- Mantener relaciones coherentes entre entidades.

Comandos:

`python manage.py makemigrations`

`python manage.py migrate`

## Pruebas

Se deben implementar pruebas unitarias básicas para validar funcionalidades importantes.

Ubicación:

- `BACKEND/Authentication/tests.py`
- `BACKEND/Projects/tests.py`
- `BACKEND/Services/tests.py`

Pruebas sugeridas:

- Creación de usuario.
- Creación de servicio.
- Creación de proyecto.
- Creación de postulación.
- Creación de orden.

Comando:

`python manage.py test`

## Docker

- Mantener actualizado el `Dockerfile`.
- Mantener actualizado el `docker-compose.yml`.
- Documentar variables de entorno necesarias.
- Probar el proyecto antes de entregarlo.

Comando:

`docker-compose up --build`

## Documentación

La documentación debe actualizarse cuando cambie una funcionalidad importante.

Debe mantenerse actualizado:

- `README.md`
- Wiki de GitHub
- Diagramas Mermaid

## Conclusión

Estas reglas buscan que WorkNexus mantenga un código ordenado, entendible y escalable.

El objetivo no es escribir más código, sino escribir código que el equipo pueda mantener sin sufrir en silencio.
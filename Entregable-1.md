
# Entregable 1 – Arquitectura

## Logo del Equipo

![](https://github.com/AnnaSG27/WorkNexus/blob/main/images_wiki/Logo1_WorkNexus.png) 
![](https://github.com/AnnaSG27/WorkNexus/blob/main/images_wiki/Logo2_WorkNexus.png)
---

## Modelo Verbal

Nuestro proyecto consiste en una plataforma web que conecta clientes con profesionales/freelancers para la contratación estructurada de servicios profesionales. El sistema permitirá gestionar todo el ciclo del servicio:
1.  Publicación de Proyectos por parte del cliente
    
2.  Postulación de freelancers
    
3.  Proceso de Selección y Contratación formal
    
4.  Gestión del Trabajo (Seguimiento del Servicio)
    
5.  Procesamiento de pagos
    
6.  Sistema de calificaciones y reseñas
    
WorkNexus funcionará como intermediario seguro entre ambas partes (Cliente y el profesional), garantizando transparencia, trazabilidad y confiabilidad verificable dentro del sistema.

El proyecto abarca el registro y la autenticación de usuarios (clientes y profesionales), la creación y gestión de perfiles, la publicación y búsqueda de proyectos, sistema de postulaciones, contratación formal dentro de la plataforma, registro de pagos, sistema de calificaciones tanto para el cliente como para el profesional y un panel administrativo independiente.

Para las primeras versiones, no se incluirá pasarela de pagos reales (se simularán transacciones), sistema de mensajería en tiempo real e integraciones externas con bancos.
### Actores Involucrados:
-   Cliente: Publica proyectos, revisa postulaciones, contrata freelancers, realiza pagos, califica el servicio recibido.

-   Profesional/Freelancer: crea perfil profesional, se postula a proyectos, ejecuta trabajos, recibe pagos, califica al cliente.
    
-   Administrador: Gestiona usuarios, supervisa proyectos, modera reseñas, controla reportes y actividad del sistema.
 
El problema que trataremos de resolver y lo que identificamos es que en la actualidad muchos freelancers y clientes trabajan de manera informal sin muchas garantías, riesgos y poca confiabilidad careciendo del mismo modo de mecanismos que les faciliten su trabajo. Por lo tanto, nuestra propuesta busca reducir la informalidad, aumentar la confianza, centralizar la digitalización de los procesos y estructurar el proceso de contratación.

Entre los principales beneficios se encuentra la transparencia en las etapas del proceso, historial verificable de trabajos y pagos, un sistema de reputación con incentivos que aseguren y demuestren calidad. Plataforma estructurada bajo arquitectura MVT con separación de responsabilidades y escalabilidad futura hacia integración con pagos reales y mensajería.

---

## Diagrama de Clases

![](https://github.com/AnnaSG27/WorkNexus/blob/main/images_wiki/Class_Diagram_WorkNexus.png)

---

## Diagrama de Arquitectura


![](https://github.com/AnnaSG27/WorkNexus/blob/main/images_wiki/MVT_Architecture_WorkNexus.png)

---

## Implementación en Django

## Arquitectura del Sistema

WorkNexus implementa una arquitectura desacoplada basada en:

- Backend: Django
- Frontend: Vite + JavaScript
- Comunicación: HTTP (API REST)

### Backend (Django)
Ubicación: `/BACKEND`

Responsabilidades:
- Gestión de usuarios (Authentication)
- Lógica de negocio (WorkNexus)
- Manejo de datos
- Seguridad

### Frontend
Ubicación: `/FRONTEND`

Responsabilidades:
- Interfaz de usuario
- Consumo de API
- Experiencia de usuario

### Contenerización

El sistema utiliza Docker y docker-compose para:

- Entornos reproducibles
- Despliegue sencillo
- Escalabilidad

---

### Repositorio
https://github.com/AnnaSG27/WorkNexus

---

## Notas 

- Framework: Django
- Base de datos: PostgreSQL (objetivo final)
- Uso de migrations
- Separación por apps

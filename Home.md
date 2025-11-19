# Arepabuelas
---
## ¿Qué es?
Arepabuelas es la adaptación de un proyecto de ciberseguridad para el presente proyecto. Este software se ve como una oportunidad de digitalizar o meter un poco más en el mercado actual y digital, a los negocios informales o más antigüos de Colombia que se especializan en comida típica y autónoma de la región. Llevando la página un poco por nuestra idea inicial, se considera que teniendo en cuenta que muchos de los dueños de estos negocios no están familiarizados con la tecnología, lo vemos como una oportunidad de implementar esa alfabetización y ayuda a estas personas, justo como buscábamos inicialmente, solo que ya no enfocado a los adultos mayores.

---

## Descripción del software (arquitectura + principios + seguridad)

> El sistema Arepabuelas App está construido como una arquitectura **cliente–servidor monolítica modular**. En el backend se utiliza **Node.js con Express** y una base de datos relacional **PostgreSQL**. Aunque todo el backend se ejecuta como un único servicio desplegable, internamente está organizado en capas claras: rutas, controladores, middlewares y modelos, lo que se aproxima a un estilo **MVC / arquitectura en capas**.
>
> En términos de principios de diseño, el código respeta varias ideas de **SOLID** y **Arquitectura Limpia** a nivel práctico:
>
> * **Responsabilidad única:** las rutas solo definen endpoints, los controladores concentran la lógica de negocio, los modelos encapsulan el acceso a datos y los middlewares se encargan de preocupaciones transversales como autenticación, autorización, logging y sanitización.
> * **Abstracción del acceso a datos:** el uso de modelos (`user.model.js`, `product.model.js`, `order.model.js`, etc.) separa las consultas SQL del resto de la aplicación, facilitando pruebas y mantenimiento.
> * **Separación de preocupaciones:** la configuración de seguridad (Helmet, rate limiting, CORS), validaciones (express-validator) y subida de archivos (multer) se realiza mediante middlewares independientes, sin mezclar lógica de negocio con detalles de infraestructura.
>
> A nivel de patrones arquitectónicos, el backend aplica:
>
> * El **patrón Middleware** (propio de Express) para encadenar funcionalidades como sanitización de entrada, autenticación JWT y control de roles antes de llegar a los controladores.
> * Un patrón **Controller** para organizar la lógica de cada agregado de dominio (`auth.controller`, `users.controller`, `product.controller`, `order.controller`, `comment.controller`).
> * Un patrón tipo **Repository/DAO ligero** en los modelos, donde las funciones encapsulan consultas a la base de datos (`findByEmail`, `getProductById`, `createOrder`, etc.).
>
> En cuanto a seguridad, el proyecto implementa varias medidas básicas pero importantes:
>
> * **Autenticación basada en JWT**, con emisión de tokens firmados mediante `jsonwebtoken` y uso de middlewares como `authMiddleware` y `verifyToken` para proteger rutas sensibles.
> * **Autorización por roles**, utilizando campos como `is_admin` y middlewares como `isAdmin` para restringir operaciones administrativas (gestión de usuarios, productos y órdenes).
> * **Protección de contraseñas**, almacenadas mediante funciones de hash con sal (SHA-256/HMAC) en la base de datos.
> * **Validación y sanitización de entradas**, usando `express-validator` y un middleware de `sanitizeInput` para reducir riesgos como XSS o inyección.
> * **Hardening de cabeceras HTTP** con Helmet, configuración de CORS y limitador de peticiones (`express-rate-limit`) para mitigar ataques de fuerza bruta o abuso de endpoints.
> * Gestión segura de subida de archivos mediante `multer`, con control de tipo MIME y almacenamiento en rutas controladas de `uploads/users` y `uploads/products`.
>
> Es decir que, la aplicación, sigue un enfoque monolítico bien modularizado, con separación clara de responsabilidades, uso extensivo de middlewares y medidas de seguridad coherentes con un entorno web moderno.

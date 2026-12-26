# Juan Camilo Camacho Beltrán

**Desarrollador Fullstack Senior (foco Backend)**

juanccamachob94@gmail.com · +52 55 2128 9258 · https://juanccamachob94.github.io/ · https://github.com/juanccamachob94 · https://www.linkedin.com/in/juanccamachob94/

Desarrollador fullstack con foco backend y 9 años de experiencia en medios digitales y fintech, hoy Gerente de Desarrollo liderando un equipo sin dejar de programar. Diseño arquitecturas de microservicios (NestJS, Docker, AWS) y he construido desde plataformas de contenido de alto tráfico hasta sistemas de inversión regulados en Ruby on Rails.

## Experiencia

### Gerente de Desarrollo — TV Azteca

*jul 2025 – Actualidad · Ciudad de México, MX*

Dirijo un equipo de 3 desarrolladores de la plataforma de contenidos digitales de TV Azteca, combinando gestión (planeación de proyectos, análisis de requerimientos y diseño de soluciones) con desarrollo activo. Lideré la migración del CMS legado a Arc XP y diseñé el nuevo backend orientado a eventos de la plataforma.

- Lideré la migración de la plataforma de contenidos de Brightspot (CMS legado, Java 11) a Arc XP (CMS headless SaaS).
- Diseñé y construí en solitario, en unas 3 semanas, dos servicios middleware que actúan como gateway único hacia 2 proveedores externos (Arc XP y MediaStream), encapsulando credenciales y complejidad de comunicación.
- NestJS, Drizzle, MySQL y Docker, desplegados en AWS Fargate.
- Patrones de idempotencia, outbox transaccional y caché resiliente; webhooks entrantes firmados con HMAC.
- Diseñé la arquitectura orientada a eventos sobre AWS SNS/SQS que sincroniza Arc XP y MediaStream en ambos sentidos: al guardar una nota se actualizan la metadata y el thumbnail del video, y los videos nuevos se importan automáticamente como notas.
- Entrega at-least-once con clave de idempotencia por evento y filtros de suscripción por tipo de evento.
- Diseñé y construí el servicio de guía de programación (EPG) con Spring Boot 4, Java 21, JPA/Hibernate, Flyway y MySQL: fuente única de canales, horarios y programas para el sitio público y su administrador.
- Completé la migración de datos desde el CMS legado y retiré la sincronización anterior (noviembre 2026).
- Auditoría e historial de versiones: revisiones, restauración, concurrencia optimista, registro del editor y retención configurable.
- Diseñé y construí Sintonio, un asistente virtual determinista para el administrador del EPG (Spring Boot, React): búsqueda BM25 propia con normalización de texto en español, preguntas de aclaración, recorridos guiados y un conjunto de evaluación automatizado.
- Diseñé los pipelines de GitLab CI/CD de los 2 middlewares y del servicio EPG (una estructura compartida), de una aplicación de captura de eventos expuesta vía Lambda y del nuevo administrador de contenidos.
- Establecí el gobierno de arquitectura entre repositorios: ADRs, contrato de API compartido, cambios en lockstep entre servicios hermanos y base de datos MySQL compartida con prefijos y ledger de migraciones por aplicación.
- Impulsé la ingeniería asistida por IA en el equipo: code reviews asíncronos entre agentes de IA, flujos compartidos para Claude Code, Codex y Kiro, y un grafo de conocimiento del código.
- Skills de agente reutilizables para Claude Code y Kiro: un flujo de code review con IA en tres pasos (abrir, atender, verificar) y generación de historias de Jira a partir del diff real de cada rama.
- Hice que todo el ecosistema se levante localmente con un solo comando (Docker Compose + LocalStack) y construí un mock de la API de MediaStream, ya que el proveedor no ofrece sandbox.
- Defino la planeación del equipo, descomponiendo requerimientos complejos en tareas simples y accionables, y coordino iniciativas de SEO e integraciones con terceros.
- Garantizo la calidad y seguridad del código mediante code reviews, actualización de dependencias, automatización de tareas y pruebas de concepto.
- Construí herramientas internas por iniciativa propia: seguimiento de métricas de GitHub, recolectores de Lighthouse y CrUX, detección de cambios desplegados en staging, validación automática de AMP, limpieza de recursos no usados en bundles y videos de capacitación narrados por IA generados desde la aplicación real (Puppeteer, TTS, FFmpeg).
- **Stack:** Arc XP, TypeScript, NestJS, Drizzle ORM, Java 21, Spring Boot, JPA/Hibernate, Flyway, MySQL, React, BM25, Docker, AWS SNS, AWS SQS, AWS Fargate, Amazon ECS, Amazon ECR, AWS Lambda, ElastiCache (Redis), AWS Secrets Manager, CloudWatch, GitLab CI/CD, LocalStack, Claude Code, Kiro, Agent Skills

### Líder de Desarrollo · Fullstack — TV Azteca

*jul 2024 – jul 2025 · Ciudad de México, MX*

Liderazgo técnico y definición de soluciones en la plataforma de contenidos digitales, con foco en la calidad del flujo de trabajo y el rendimiento del frontend.

- Reduje el peso de las páginas fragmentando el build de scripts según las dependencias que cada página realmente necesita.
- Transformé el flujo de trabajo del equipo: plantillas de TDD y de formatos de requerimientos, reglas de codificación, ordenamiento del código y cultura de tests.
- Construí módulos reutilizables para la generación de módulos frontend, acelerando el desarrollo de nuevas secciones.
- Automaticé tareas recurrentes con scripts programados (cron) y adopté herramientas de optimización del entorno de desarrollo (OrbStack).
- **Stack:** Java, JavaScript, CSS, OrbStack, TDD

### Líder de Desarrollo · Fullstack — TV Azteca — Fuerza Informativa Azteca (Azteca Noticias)

*sep 2023 – jul 2024 · Ciudad de México, MX*

Análisis y construcción de soluciones sobre la plataforma de contenidos del área de noticias, identificando necesidades técnicas que usuarios y PMs no alcanzaban a reconocer.

- Creé un chat para transmisiones en vivo con salas de chat de AWS y microservicios: cliente en JavaScript, servidor/autenticador en Python y una Lambda de censura automática de lenguaje inapropiado.
- Diseñé y desplegué un servicio de reportería ciudadana: los usuarios envían videos con noticias que se publican tras un flujo de validación, filtrado y reconstrucción.
- Logré una mejora del 25% en la optimización SEO de los contenidos del sitio, y participé en su rediseño con nuevos componentes responsivos y administrables.
- Construí un servicio de personalización de contenido para usuarios móviles.
- Refactoricé numerosos módulos (limpieza y homogeneización visual, reutilización de código) y resolví errores que llevaban tanto tiempo en la plataforma que ya se habían normalizado.
- Definí el flujo de trabajo y las guías de desarrollo del equipo con base en buenas prácticas.
- **Stack:** Java, Kotlin, Python, JavaScript, Node.js, Ruby, Handlebars, Maven, CSS, AWS Lambda, OpenSearch, DynamoDB, Amazon S3, Amazon Personalize, API Gateway

### Desarrollador Backend — TV Azteca — Baz

*jul 2021 – sep 2023 · Ciudad de México, MX*

Soluciones backend para proveer contenidos a la app Baz: artículos, videos, transmisiones en vivo y elementos de entretenimiento.

- Construí la migración de la gestión de contenidos a un administrador externo: sitio en Next.js con backend en Python que unifica contenidos del CMS corporativo y de feeds RSS, identifica metadatos y publica a S3 para mejorar el performance.
- Integré videojuegos a la app en colaboración con una consultora externa.
- Automaticé el procesamiento de podcasts: lectura de episodios por proveedor, compresión e indexación parametrizada a las necesidades de la app móvil.
- Reestructuré el algoritmo de captura de datos consumido por la app móvil, mejorando el performance, aportando nuevos metadatos y corrigiendo problemas de unicidad.
- Construí un servicio de recomendación de noticias con IA (Amazon Personalize) según las categorías preferidas de cada usuario, y recreé módulos nativos de la app en su versión web.
- Orquesté flujos de publicación con AWS Lambda, S3 y Amazon EventBridge.
- **Stack:** Python, Java, Kotlin, Next.js, JavaScript, Node.js, Ruby, Maven, AWS Lambda, Amazon S3, Amazon EventBridge, OpenSearch, DynamoDB, Amazon Personalize, RSS

### Desarrollador Backend — Play Business

*nov 2019 – jul 2021 · Ciudad de México, MX*

Desarrollo de la aplicación web de crowdfunding de la fintech (fondos de inversión colectiva para startups): contabilidad, categorización y regulación de usuarios con firmas digitales, doble autenticación, verificación contra servidores externos, auditoría, cifrado de datos sensibles y pruebas automatizadas.

- Reestructuré el portafolio de inversiones (activas, canceladas, vendidas, recompradas y exitosas), incluyendo sus notificaciones y movimientos.
- Mejoré la gestión de pagos para su correcta visualización y ejecución en procesos de inversión y reinversión.
- Construí módulos de firmas digitales, gestión de datos bancarios, contratos, cuentas financieras y medición NPS.
- **Stack:** Ruby, Ruby on Rails, PostgreSQL, Sidekiq, CircleCI, CoffeeScript, Chart.js, jQuery, FingerprintJS, Haml, JavaScript

### Consultor de Desarrollo y Programación — Play Business

*feb 2019 – oct 2019 · Ciudad de México, MX*

- Desarrollé, integré, migré y probé (pruebas de campo y automatizadas) un nuevo modelo de cálculo para usuarios emprendedores bajo un esquema de múltiples rondas de inversión sobre un mismo vehículo de inversión.
- **Stack:** Ruby, Ruby on Rails, PostgreSQL, Sidekiq, CircleCI, CoffeeScript, jQuery, Haml, JavaScript

### Programador Freelance — Freelance

*may 2018 – ene 2019 · Remote*

Desarrollé ColaborativaEstudio: aplicación web y Android para apoyar la construcción de mapas conceptuales digitales a partir de documentos de lectura.

- **Stack:** Java, Spring Boot, Maven, JSF, PrimeFaces, JavaScript, Materialize, Android

### Analista TI e Ingeniero de Desarrollo — INIF (Instituto Nacional de Investigación y Prevención de Fraude)

*feb 2017 – mar 2018 · Bogotá, CO*

Ejecución de soluciones tecnológicas en cada ciclo de desarrollo, planificadas con una metodología híbrida entre cíclica y Scrum.

- Reconfiguré las aplicaciones de servidor para minimizar costos de soporte y mantener versiones actualizadas.
- Centralicé las fuentes de información de la compañía y publiqué un webservice SOAP con el que 2 nuevas empresas iniciaron intercambio de datos con INIF.
- Automaticé procesos manuales que causaban errores constantes en la plataforma principal y generé la documentación de las aplicaciones.
- **Stack:** Java EE, PHP, PrimeFaces, RichFaces, Hibernate, SQL Server, Maven

## Habilidades

- **Lenguajes:** JavaScript, TypeScript, Ruby, Python, Java, Kotlin
- **Backend:** Ruby on Rails, Node.js, NestJS, Spring Boot, JPA, Hibernate, Flyway, Flask, Sidekiq, Sequelize, Drizzle ORM, JWT, Stripe API
- **Mensajería y APIs:** GraphQL, Apache Kafka, Socket.IO
- **Frontend:** React, Next.js, jQuery, SASS, CSS, Handlebars, Material Design, SEO, Google Lighthouse, Core Web Vitals, AMP
- **CMS y contenido:** Arc XP, Brightspot, Headless CMS, RSS
- **Bases de datos:** PostgreSQL, MySQL, SQL Server, DynamoDB, OpenSearch, Oracle, PL/SQL
- **Cloud y DevOps:** AWS, AWS Lambda, API Gateway, SQS, SNS, EventBridge, ECS, ECR, Fargate, S3, EC2, ElastiCache, Redis, RDS, Secrets Manager, Parameter Store, CloudWatch, CodePipeline, CodeBuild, Elastic Beanstalk, Amazon Personalize, Docker, Docker Compose, LocalStack, GitLab CI/CD, CircleCI, CI/CD, Git, GitHub
- **IA:** Claude Code, Kiro, Agent Skills, AI code review, Prompt engineering, Amazon Bedrock, Whisper
- **Pruebas:** JUnit, Mockito, Jest, Vitest, RSpec, Capybara, pytest
- **Herramientas:** Postman, Hoppscotch

## Educación

- **Ingeniero de Sistemas, Ingeniería de Sistemas** — Universidad Distrital Francisco José de Caldas (2011 – 2017)

## Certificaciones

- **AWS Certified Cloud Practitioner (en curso)** — Amazon Web Services (Actualidad)

## Proyectos

- **Ferretería - Plataforma de microservicios para gestión de pedidos e inventario**: Proyecto de arquitectura de microservicios para el e-commerce de una ferretería, con servicios en Java 21 y Spring Boot 4 para pedidos e inventario sobre Oracle Database 23ai. Implementé el servicio de pedidos con API REST, persistencia JPA/Hibernate, reglas de negocio en PL/SQL y mensajería asíncrona con Apache Kafka usando Transactional Outbox, consumidores idempotentes, reintentos y Dead Letter Topics. Incluye migraciones con Flyway, pruebas unitarias y de integración con JUnit 5, Mockito, AssertJ y Testcontainers (Oracle y Kafka reales), y orquestación local con Docker Compose.
- **Sommos**: Plataforma para la venta y distribución de alimentos sustentables: servicios expuestos vía API con autenticación JWT para la gestión de clientes y de sus tarjetas como método de pago, y CI/CD sobre AWS Elastic Beanstalk.
- **Integración de servicios con IA**: Generación de resúmenes con Amazon Bedrock a partir de una plantilla base: integra contenido transcrito con Whisper y aplica técnicas de prompt engineering para producir un resumen y un análisis derivado.
- **Mejora de video con IA**: Pipeline con FFmpeg y Real-ESRGAN que identifica los FPS de un video, mejora la calidad de cada frame con IA y reconstruye el mismo video en mayor calidad.
- **Servidor multimedia self-hosted**: Servicio de streaming personal ("mi propio Netflix") con Plex y Jellyfin sobre una Raspberry Pi, accesible de forma segura desde cualquier lugar mediante Tailscale. Incluye un pipeline que extrae los subtítulos en inglés de archivos MKV, los traduce al español y los reintegra al archivo original.

## Idiomas

- Español: Nativo
- Inglés: Intermedio-alto (B2)

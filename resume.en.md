# Juan Camilo Camacho Beltrán

**Senior Full Stack Developer (Backend-focused)**

juanccamachob94@gmail.com · +52 55 2128 9258 · https://juanccamachob94.github.io/ · https://github.com/juanccamachob94 · https://www.linkedin.com/in/juanccamachob94/

Full stack developer with a backend focus and 9 years of experience in digital media and fintech, now a Development Manager who still ships code. I design microservices architectures (NestJS, Docker, AWS) and have built everything from high-traffic content platforms to regulated investment systems in Ruby on Rails.

## Experience

### Development Manager — TV Azteca

*Jul 2025 – Present · Ciudad de México, MX*

Lead a team of 3 developers on TV Azteca's digital content platform, combining management (project planning, requirements analysis, solution design) with hands-on development. Led the migration from the legacy CMS to Arc XP and designed the platform's new event-driven backend.

- Led the migration of the content platform from Brightspot (legacy CMS, Java 11) to Arc XP (headless SaaS CMS).
- Designed and built single-handedly, in about 3 weeks, two middleware services that act as the single gateway to 2 external providers (Arc XP and MediaStream), encapsulating credentials and communication complexity.
- NestJS, Drizzle, MySQL, and Docker, deployed on AWS Fargate.
- Idempotency, transactional outbox, and resilient-cache patterns; inbound webhooks signed with HMAC.
- Designed the event-driven architecture on AWS SNS/SQS that syncs Arc XP and MediaStream in both directions: saving a story updates the video's metadata and thumbnail, and new videos are automatically imported as stories.
- At-least-once delivery with a per-event idempotency key and subscription filters by event type.
- Designed and built the electronic program guide (EPG) service with Spring Boot 4, Java 21, JPA/Hibernate, Flyway, and MySQL: a single source of truth for channels, schedules, and programs for the public site and its admin.
- Completed the data migration from the legacy CMS and retired the previous sync (November 2026).
- Auditing and version history: revisions, restore, optimistic concurrency, editor attribution, and configurable retention.
- Designed and built Sintonio, a deterministic virtual assistant for the EPG admin (Spring Boot, React): custom BM25 search with Spanish text normalization, clarifying questions, guided flows, and an automated evaluation set.
- Designed the GitLab CI/CD pipelines for the 2 middleware services and the EPG service (a shared structure), for a Lambda-exposed event-capture application, and for the new content admin.
- Established cross-repository architecture governance: ADRs, a shared API contract, lockstep changes across sibling services, and a shared MySQL database with per-application prefixes and migration ledger.
- Drove AI-assisted engineering across the team: asynchronous code reviews between AI agents, shared workflows for Claude Code, Codex, and Kiro, and a knowledge graph of the codebase.
- Reusable agent skills for Claude Code and Kiro: a three-step AI code review workflow (open, attend, verify) and Jira story generation from real branch diffs.
- Made the whole ecosystem bootable locally with a single command (Docker Compose + LocalStack) and built a mock of the MediaStream API, since the provider offers no sandbox.
- Own the team's project planning, breaking down complex requirements into simple, actionable tasks, and coordinate SEO initiatives and third-party integrations.
- Safeguard code quality and security through code reviews, dependency upgrades, task automation, and proofs of concept.
- Built internal tooling on my own initiative: GitHub metrics tracking, Lighthouse and CrUX collectors, detection of deployed changes on staging, automated AMP validation, cleanup of unused bundle resources, and AI-narrated training videos generated from the real application (Puppeteer, TTS, FFmpeg).
- **Stack:** Arc XP, TypeScript, NestJS, Drizzle ORM, Java 21, Spring Boot, JPA/Hibernate, Flyway, MySQL, React, BM25, Docker, AWS SNS, AWS SQS, AWS Fargate, Amazon ECS, Amazon ECR, AWS Lambda, ElastiCache (Redis), AWS Secrets Manager, CloudWatch, GitLab CI/CD, LocalStack, Claude Code, Kiro, Agent Skills

### Development Lead · Full Stack Developer — TV Azteca

*Jul 2024 – Jul 2025 · Ciudad de México, MX*

Technical leadership and solution design on the digital content platform, focused on workflow quality and frontend performance.

- Reduced page weight by splitting the script build according to the dependencies each page actually needs.
- Overhauled the team's workflow: TDD and requirements-format templates, coding standards, code organization, and a testing culture.
- Built reusable modules for generating frontend modules, speeding up the development of new sections.
- Automated recurring tasks with scheduled scripts (cron) and adopted development-environment optimization tooling (OrbStack).
- **Stack:** Java, JavaScript, CSS, OrbStack, TDD

### Development Lead · Full Stack Developer — TV Azteca — Fuerza Informativa Azteca (Azteca Noticias)

*Sep 2023 – Jul 2024 · Ciudad de México, MX*

Analysis and delivery of solutions on the news division's content platform, surfacing technical needs that users and PMs couldn't identify on their own.

- Built a live-broadcast chat on AWS chat rooms and microservices: a JavaScript client, a Python server/authenticator, and a Lambda for automatic filtering of inappropriate language.
- Designed and deployed a citizen-reporting service: users submit news videos that get published after a validation, filtering, and rebuild pipeline.
- Delivered a 25% improvement in the site's content SEO optimization and contributed to its redesign with new responsive, manageable components.
- Built a content-personalization service for mobile users.
- Refactored numerous modules (visual cleanup and standardization, code reuse) and fixed bugs that had lingered so long on the platform they had become normalized.
- Defined the team's workflow and development guides based on best practices.
- **Stack:** Java, Kotlin, Python, JavaScript, Node.js, Ruby, Handlebars, Maven, CSS, AWS Lambda, OpenSearch, DynamoDB, Amazon S3, Amazon Personalize, API Gateway

### Backend Developer — TV Azteca — Baz

*Jul 2021 – Sep 2023 · Ciudad de México, MX*

Backend solutions serving content to the Baz app: articles, videos, live streams, and entertainment features.

- Built the migration of content management to an external admin: a Next.js site with a Python backend that unifies content from the corporate CMS and RSS feeds, extracts metadata, and publishes to S3 for better performance.
- Integrated video games into the app in collaboration with an external consulting firm.
- Automated podcast processing: per-provider episode ingestion, compression, and indexing parameterized to the mobile app's needs.
- Restructured the data-capture algorithm consumed by the mobile app, improving performance, adding new metadata, and fixing uniqueness issues.
- Built an AI news-recommendation service (Amazon Personalize) based on each user's preferred categories, and recreated the app's native modules on the web version.
- Orchestrated publishing flows with AWS Lambda, S3, and Amazon EventBridge.
- **Stack:** Python, Java, Kotlin, Next.js, JavaScript, Node.js, Ruby, Maven, AWS Lambda, Amazon S3, Amazon EventBridge, OpenSearch, DynamoDB, Amazon Personalize, RSS

### Backend Developer — Play Business

*Nov 2019 – Jul 2021 · Ciudad de México, MX*

Development of the fintech's crowdfunding web application (collective investment funds for startups): accounting, user categorization and regulation with digital signatures, two-factor authentication, verification against external servers, auditing, sensitive-data encryption, and automated tests.

- Restructured the investment portfolio (active, canceled, sold, repurchased, and successful investments), including its notifications and transactions.
- Improved payment management for correct visualization and execution across investment and reinvestment flows.
- Built modules for digital signatures, bank data management, contracts, financial accounts, and NPS measurement.
- **Stack:** Ruby, Ruby on Rails, PostgreSQL, Sidekiq, CircleCI, CoffeeScript, Chart.js, jQuery, FingerprintJS, Haml, JavaScript

### Development & Programming Consultant — Play Business

*Feb 2019 – Oct 2019 · Ciudad de México, MX*

- Developed, integrated, migrated, and tested (field and automated testing) a new calculation model for entrepreneurial users under a multiple-investment-rounds scheme over a single investment vehicle.
- **Stack:** Ruby, Ruby on Rails, PostgreSQL, Sidekiq, CircleCI, CoffeeScript, jQuery, Haml, JavaScript

### Freelance Programmer — Freelance

*May 2018 – Jan 2019 · Remote*

Built ColaborativaEstudio: a web and Android application supporting the construction of digital concept maps from reading documents.

- **Stack:** Java, Spring Boot, Maven, JSF, PrimeFaces, JavaScript, Materialize, Android

### IT Analyst & Development Engineer — INIF (Instituto Nacional de Investigación y Prevención de Fraude)

*Feb 2017 – Mar 2018 · Bogotá, CO*

Delivered technology solutions across development cycles, planned under a hybrid methodology combining cyclical and Scrum.

- Reconfigured server applications to minimize troubleshooting costs and keep versions up to date.
- Centralized the company's information sources and published a SOAP web service that onboarded 2 new partner companies into data exchange with INIF.
- Automated manual processes that caused recurring errors on the main platform and produced application documentation.
- **Stack:** Java EE, PHP, PrimeFaces, RichFaces, Hibernate, SQL Server, Maven

## Skills

- **Languages:** JavaScript, TypeScript, Ruby, Python, Java, Kotlin
- **Backend:** Ruby on Rails, Node.js, NestJS, Spring Boot, JPA, Hibernate, Flyway, Flask, Sidekiq, Sequelize, Drizzle ORM, JWT, Stripe API
- **Messaging & APIs:** GraphQL, Apache Kafka, Socket.IO
- **Frontend:** React, Next.js, jQuery, SASS, CSS, Handlebars, Material Design, SEO, Google Lighthouse, Core Web Vitals, AMP
- **CMS & Content:** Arc XP, Brightspot, Headless CMS, RSS
- **Databases:** PostgreSQL, MySQL, SQL Server, DynamoDB, OpenSearch, Oracle, PL/SQL
- **Cloud & DevOps:** AWS, AWS Lambda, API Gateway, SQS, SNS, EventBridge, ECS, ECR, Fargate, S3, EC2, ElastiCache, Redis, RDS, Secrets Manager, Parameter Store, CloudWatch, CodePipeline, CodeBuild, Elastic Beanstalk, Amazon Personalize, Docker, Docker Compose, LocalStack, GitLab CI/CD, CircleCI, CI/CD, Git, GitHub
- **AI:** Claude Code, Kiro, Agent Skills, AI code review, Prompt engineering, Amazon Bedrock, Whisper
- **Testing:** JUnit, Mockito, Jest, Vitest, RSpec, Capybara, pytest
- **Tools:** Postman, Hoppscotch

## Education

- **Bachelor's Degree, Systems Engineering** — Universidad Distrital Francisco José de Caldas (2011 – 2017)

## Certifications

- **AWS Certified Cloud Practitioner (in progress)** — Amazon Web Services (Present)

## Projects

- **Hardware store - Microservices platform for order and inventory management**: Microservices architecture project for a hardware store's e-commerce, with Java 21 and Spring Boot 4 services for orders and inventory on Oracle Database 23ai. Implemented the order service with a REST API, JPA/Hibernate persistence, business rules in PL/SQL, and asynchronous messaging with Apache Kafka using Transactional Outbox, idempotent consumers, retries, and Dead Letter Topics. Includes Flyway migrations, unit and integration tests with JUnit 5, Mockito, AssertJ, and Testcontainers (real Oracle and Kafka), and local orchestration with Docker Compose.
- **Sommos**: Platform for selling and distributing sustainable food: API services with JWT authentication managing customers and their cards as payment methods, and CI/CD on AWS Elastic Beanstalk.
- **AI service integration**: Summary generation with Amazon Bedrock from a base template: it integrates content transcribed with Whisper and applies prompt engineering techniques to produce a summary and a derived analysis.
- **AI video enhancement**: FFmpeg + Real-ESRGAN pipeline that detects a video's FPS, enhances each frame with AI, and rebuilds the same video at higher quality.
- **Self-hosted media server**: Personal streaming service ("my own Netflix") with Plex and Jellyfin on a Raspberry Pi, securely reachable from anywhere via Tailscale. Includes a pipeline that extracts English subtitles from MKV files, translates them to Spanish, and merges them back into the original file.

## Languages

- Spanish: Native
- English: Upper-intermediate (B2)

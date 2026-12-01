# Mateus Ribeiro de Campos

English · [Português](README.pt-BR.md)

[Portfolio](https://mateusrcampos.com.br) · [LinkedIn](https://www.linkedin.com/in/mateus-ribeiro-de-campos-6a135331) · [Contact](https://mateusrcampos.com.br/contact)

I'm a backend developer based in Ouro Fino, Brazil, looking for junior roles with Java and Spring Boot. I build REST APIs and develop my own products, including CVnoAlvo and Defensivo Certo, both available online.

I graduated in Computer Science from Universidade Anhembi Morumbi in January 2026. My professional backend experience includes an internship at Isaac Kennedy from August to November 2025, working with Node.js and TypeScript on a payments platform.

Before moving into software development, I worked in scientific research, including at INRAE in France, where I used Python and R for data analysis.

## Technologies I use

- Java 21, Spring Boot, Spring Security, JPA/Hibernate and PostgreSQL.
- JUnit, Mockito, MockMvc and Testcontainers for automated tests; GitHub Actions for CI and Docker for deployment.
- Node.js and TypeScript for backend development, with NestJS, Prisma and Jest in my portfolio application. React and Next.js for interfaces.

I completed the Java Spring Expert and Java Spring Professional courses at DevSuperior. I'm currently studying AWS, Kubernetes and system design.

## Selected projects

### DSCommerce

An e-commerce REST API built with Java and Spring Boot. The source code is public, including tests and instructions for running it locally. I started it during the DevSuperior Spring Boot Professional course and continued adding features and fixing problems beyond the coursework.

- OAuth2/JWT authentication, persistent refresh-token rotation and access rules for admins and resource owners.
- Unit, controller and integration tests with JUnit, Mockito and MockMvc. GitHub Actions runs Maven verification and builds the Docker image.
- Flyway database migrations and OpenAPI documentation. I also replaced N+1 queries in the login flow with a single query.

[Backend](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce) · [Frontend](https://github.com/mateusribeirocampos/dscommerce-frontend) · [Demo](https://dscommerce-frontend.vercel.app/catalogo) · [OpenAPI specification](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce/blob/main/docs/openapi.json) · [API](https://project-spring-boot-dscommerce.onrender.com/products)

The API runs on Render's free tier and may take a few minutes to respond after inactivity.

### CVnoAlvo

My resume-tailoring product, built with Java, Spring Boot, PostgreSQL and Next.js. It compares a resume with a job opening and generates PDF and DOCX versions formatted for applicant tracking systems (ATS).

I develop and operate the application. It integrates the OpenAI API for document generation and Stripe for subscription payments. Generation jobs run asynchronously, with usage tracking and monitoring through Prometheus and Grafana.

[Product](https://cvnoalvo.com.br) · [Project details](https://mateusrcampos.com.br/projects#cvnoalvo)

The repository is private because this is a commercial product.

### Defensivo Certo

A web application for searching registered crop protection products using official AGROFIT data obtained through the Embrapa AgroAPI. It brings my background in agronomy into a software project.

The backend is a modular monolith built with Java and Spring Boot, with PostgreSQL and a Next.js frontend. I implemented weekly catalog synchronization with caching and change detection. Integration tests use Testcontainers with a real PostgreSQL database, including concurrent session-limit and rate-limit scenarios.

[Product](https://defensivocerto.com.br) · [Project details](https://mateusrcampos.com.br/projects#defensivo-certo)

The repository is private.

### Personal portfolio

The site has a Next.js frontend in English and Portuguese and a NestJS API with Prisma and PostgreSQL. The backend handles contact messages, resume downloads and page-view analytics, with JWT authentication for administrative access, input validation and rate limiting. Tests use Jest and Supertest.

[Repository](https://github.com/mateusribeirocampos/portfolio) · [Website](https://mateusrcampos.com.br)

## Other projects

| Project | What I built | Links |
| --- | --- | --- |
| SYSMP | Document handoff and deadline management with React, Express, PostgreSQL, JWT and Socket.io updates. | [Code](https://github.com/mateusribeirocampos/sysmp) · [Demo](https://sysmp.vercel.app/login) |
| Dragenda | Medical appointment scheduling with React, a React Native mobile client and a Node.js/Express API using SQLite. | [Code](https://github.com/mateusribeirocampos/dragenda) · [Web demo](https://dragenda.vercel.app/) |
| Santa Rita | Church website and content administration with React, TypeScript, Express, Prisma and PostgreSQL. | [Code](https://github.com/mateusribeirocampos/santarita) · [Website](https://igrejasantaritaourofino.vercel.app/) |
| Spring Boot CRUD API | An earlier e-commerce API covering CRUD operations, JPA relationships and environment configuration. | [Code](https://github.com/mateusribeirocampos/spring-boot-crud-api-template) · [API](https://spring-boot-ecommerce-api.onrender.com/products) |

The CRUD API also uses Render's free tier and may be slow to respond after inactivity.

My scientific publications are listed on [ORCID](https://orcid.org/0000-0001-9317-3215).

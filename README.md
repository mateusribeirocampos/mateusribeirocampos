# Mateus Ribeiro de Campos

English · [Português](README.pt-BR.md)

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=aboutdotme&logoColor=white)](https://mateusrcampos.com.br)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mateus-ribeiro-de-campos-6a135331)
[![Contact](https://img.shields.io/badge/Contact-4285F4?style=for-the-badge&logo=maildotru&logoColor=white)](https://mateusrcampos.com.br/contact)
[![マテウス・カンポス](https://img.shields.io/badge/%E3%83%9E%E3%83%86%E3%82%A6%E3%82%B9%E3%83%BB%E3%82%AB%E3%83%B3%E3%83%9D%E3%82%B9-4285F4?style=for-the-badge&logo=maildotru&logoColor=white)](https://mateusrcampos.com.br)

I'm a backend developer looking for junior roles with Java and Spring Boot. I build REST APIs and run two products of my own in production, CVnoAlvo and Defensivo Certo.

I graduated in Computer Science from Universidade Anhembi Morumbi in January 2026. During my internship at Isaac Kennedy, from August to November 2025, I worked on a payments platform with Node.js and TypeScript.

Before moving into software, I completed a PhD in Entomology and worked as a researcher at INRAE in France. There I automated data extraction and cleaning with Python and R, which cut manual processing time by 50%.

## Technologies I use

![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

## Selected projects

CVnoAlvo and Defensivo Certo keep their production code private for security. Each has a public showcase repository with its architecture, technical decisions and selected code samples.

In both products, I direct the work, review it and make the decisions. Implementation is carried out by specialized AI agents, following written specs and acceptance criteria.

### CVnoAlvo

A product I run in production, built with Java, Spring Boot, PostgreSQL and Next.js. It tailors resumes to job openings, with safeguards against inventing experience or skills, and generates PDF/DOCX documents formatted for applicant tracking systems (ATS). It integrates the OpenAI API and payments through Stripe and Pix, with asynchronous generation jobs and usage monitoring through Prometheus and Grafana.

[Product](https://cvnoalvo.com.br) · [Showcase](https://github.com/mateusribeirocampos/cvnoalvo-showcase#readme) · [Architecture](https://github.com/mateusribeirocampos/cvnoalvo-showcase/blob/main/ARCHITECTURE.md) · [Decisions](https://github.com/mateusribeirocampos/cvnoalvo-showcase/tree/main/docs) · [Code samples](https://github.com/mateusribeirocampos/cvnoalvo-showcase/tree/main/code-samples) · [Technical details](https://mateusrcampos.com.br/projects#cvnoalvo)

### Defensivo Certo

An agricultural product search application that draws on my agronomy background. It uses official AGROFIT data obtained through the Embrapa AgroAPI, with a modular Java/Spring Boot backend, PostgreSQL and Next.js. It has weekly catalog synchronization with change detection, and tests of concurrent session limits and rate limiting against real PostgreSQL using Testcontainers.

[Product](https://defensivocerto.com.br) · [Showcase](https://github.com/mateusribeirocampos/defensivo-certo-showcase#readme) · [Architecture](https://github.com/mateusribeirocampos/defensivo-certo-showcase/blob/main/ARCHITECTURE.md) · [Decisions](https://github.com/mateusribeirocampos/defensivo-certo-showcase/tree/main/docs) · [Code samples](https://github.com/mateusribeirocampos/defensivo-certo-showcase/tree/main/code-samples) · [Technical details](https://mateusrcampos.com.br/projects#defensivo-certo)

### DSCommerce

An e-commerce REST API that started in DevSuperior's Java Spring Professional course with the basics: CRUD, access roles and OAuth2/JWT login. As I learned new technologies, I added features that made sense for the project: Flyway migrations, password recovery by email, persistent refresh-token rotation and order-confirmation emails through a RabbitMQ queue. I also removed N+1 queries from login. Tests use JUnit, Mockito, MockMvc and Testcontainers. GitHub Actions runs Maven verification and builds the Docker image.

[Backend](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce) · [Frontend](https://github.com/mateusribeirocampos/dscommerce-frontend) · [Demo](https://dscommerce-frontend.vercel.app/catalogo) · [OpenAPI](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce/blob/main/docs/openapi.json) · [API](https://project-spring-boot-dscommerce.onrender.com/products)

The API uses Render's free tier and may take a few minutes to respond after inactivity.

### Personal portfolio

A bilingual Next.js site with a NestJS API, Prisma and PostgreSQL. I built contact handling, resume downloads and page-view analytics, with JWT authentication for administrative access and API rate limiting. Tests use Jest and Supertest.

[Code](https://github.com/mateusribeirocampos/portfolio) · [Website](https://mateusrcampos.com.br)

## Other projects

| Project | What it does | Links |
| --- | --- | --- |
| SYSMP | Document handoffs and deadlines, with Express, PostgreSQL and Socket.io. | [Code](https://github.com/mateusribeirocampos/sysmp) · [Demo](https://sysmp.vercel.app/login) |
| Dragenda | Medical scheduling with React, React Native and a Node.js/SQLite API. | [Code](https://github.com/mateusribeirocampos/dragenda) · [Demo](https://dragenda.vercel.app/) |
| Santa Rita | Church website and content administration with TypeScript, Express and Prisma. | [Code](https://github.com/mateusribeirocampos/santarita) · [Website](https://igrejasantaritaourofino.vercel.app/) |
| Spring Boot CRUD API | Earlier e-commerce API with CRUD operations and JPA relationships. | [Code](https://github.com/mateusribeirocampos/spring-boot-crud-api-template) · [API](https://spring-boot-ecommerce-api.onrender.com/products) |

The CRUD API also uses Render's free tier and may be slow after inactivity.

## Background and studies

I completed Java Spring Expert and Java Spring Professional at DevSuperior. I'm studying AWS, Kubernetes and system design.

My scientific publications are listed on ORCID.

[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-9317-3215)

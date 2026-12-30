# Mateus Ribeiro de Campos

Português · [English](README.md)

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-000000?style=for-the-badge&logo=aboutdotme&logoColor=white)](https://mateusrcampos.com.br/pt-BR)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mateus-ribeiro-de-campos-6a135331)
[![Contato](https://img.shields.io/badge/Contato-4285F4?style=for-the-badge&logo=maildotru&logoColor=white)](https://mateusrcampos.com.br/pt-BR/contact)
[![マテウス・カンポス](https://img.shields.io/badge/%E3%83%9E%E3%83%86%E3%82%A6%E3%82%B9%E3%83%BB%E3%82%AB%E3%83%B3%E3%83%9D%E3%82%B9-4285F4?style=for-the-badge&logo=maildotru&logoColor=white)](https://mateusrcampos.com.br/pt-BR)

Sou desenvolvedor backend e busco uma oportunidade júnior com Java e Spring Boot. Desenvolvo APIs REST e mantenho em produção dois produtos próprios, CVnoAlvo e Defensivo Certo.

Concluí Ciência da Computação na Universidade Anhembi Morumbi em janeiro de 2026. No estágio na Isaac Kennedy, de agosto a novembro de 2025, trabalhei em uma plataforma de pagamentos com Node.js e TypeScript.

Antes de migrar para software, fiz doutorado em Entomologia e trabalhei como pesquisador no INRAE, na França. Lá automatizei a extração e a limpeza de dados com Python e R, o que reduziu em 50% o tempo de processamento manual.

## Tecnologias que uso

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

## Projetos selecionados

O código de produção do CVnoAlvo e do Defensivo Certo é privado por segurança. Cada um tem um repositório público de demonstração com a arquitetura, as decisões técnicas e trechos selecionados de código.

Nos dois produtos, eu direciono o trabalho, reviso e tomo as decisões. A implementação é feita por agentes de IA especializados, a partir de especificações e critérios de aceite escritos.

### CVnoAlvo

Produto que mantenho em produção, feito com Java, Spring Boot, PostgreSQL e Next.js. Adapta currículos a vagas, com proteções para não inventar experiências ou competências, e gera documentos PDF/DOCX com formatação voltada aos sistemas de triagem (ATS). Integra a API da OpenAI e pagamentos por Stripe e Pix, com gerações em fila assíncrona e monitoramento de uso por Prometheus e Grafana.

[Produto](https://cvnoalvo.com.br) · [Showcase](https://github.com/mateusribeirocampos/cvnoalvo-showcase/blob/main/README.pt-BR.md) · [Arquitetura](https://github.com/mateusribeirocampos/cvnoalvo-showcase/blob/main/ARCHITECTURE.md) · [Decisões](https://github.com/mateusribeirocampos/cvnoalvo-showcase/tree/main/docs) · [Trechos de código](https://github.com/mateusribeirocampos/cvnoalvo-showcase/tree/main/code-samples) · [Detalhes técnicos](https://mateusrcampos.com.br/pt-BR/projects#cvnoalvo)

### Defensivo Certo

Aplicação para consulta de defensivos agrícolas em que aproveito minha formação em Agronomia. Usa dados oficiais do AGROFIT obtidos pela Embrapa AgroAPI, com backend modular Java/Spring Boot, PostgreSQL e Next.js. Conta com sincronização semanal do catálogo com detecção de alterações e testes de concorrência no limite de sessões e no limitador de requisições com Testcontainers e PostgreSQL real.

[Produto](https://defensivocerto.com.br) · [Showcase](https://github.com/mateusribeirocampos/defensivo-certo-showcase/blob/main/README.pt-BR.md) · [Arquitetura](https://github.com/mateusribeirocampos/defensivo-certo-showcase/blob/main/ARCHITECTURE.md) · [Decisões](https://github.com/mateusribeirocampos/defensivo-certo-showcase/tree/main/docs) · [Trechos de código](https://github.com/mateusribeirocampos/defensivo-certo-showcase/tree/main/code-samples) · [Detalhes técnicos](https://mateusrcampos.com.br/pt-BR/projects#defensivo-certo)

### DSCommerce

API REST de e-commerce que começou no curso Java Spring Professional da DevSuperior com o básico: CRUD, perfis de acesso e login com OAuth2/JWT. À medida que aprendia novas tecnologias, fui acrescentando recursos que faziam sentido para o projeto: migrações Flyway, recuperação de senha por e-mail, rotação de refresh tokens persistidos e envio da confirmação de pedido por uma fila no RabbitMQ. Também eliminei consultas N+1 no login. Os testes usam JUnit, Mockito, MockMvc e Testcontainers. O GitHub Actions executa a verificação Maven e o build da imagem Docker.

[Backend](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce) · [Frontend](https://github.com/mateusribeirocampos/dscommerce-frontend) · [Demo](https://dscommerce-frontend.vercel.app/catalogo) · [OpenAPI](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce/blob/main/docs/openapi.json) · [API](https://project-spring-boot-dscommerce.onrender.com/products)

A API usa o plano gratuito do Render e pode levar alguns minutos para responder após um período sem uso.

### Portfólio pessoal

Site bilíngue Next.js com API NestJS, Prisma e PostgreSQL. Implementei o recebimento de contatos, download de currículo e registro de visualizações, com autenticação JWT no acesso administrativo e limitação de requisições na API. Os testes usam Jest e Supertest.

[Código](https://github.com/mateusribeirocampos/portfolio) · [Site](https://mateusrcampos.com.br/pt-BR)

## Outros projetos

| Projeto | O que faz | Links |
| --- | --- | --- |
| SYSMP | Gestão de entregas de documentos e prazos, com Express, PostgreSQL e Socket.io. | [Código](https://github.com/mateusribeirocampos/sysmp) · [Demo](https://sysmp.vercel.app/login) |
| Dragenda | Agendamento médico com React, React Native e API Node.js/SQLite. | [Código](https://github.com/mateusribeirocampos/dragenda) · [Demo](https://dragenda.vercel.app/) |
| Santa Rita | Site da igreja e administração de conteúdo com TypeScript, Express e Prisma. | [Código](https://github.com/mateusribeirocampos/santarita) · [Site](https://igrejasantaritaourofino.vercel.app/) |
| Spring Boot CRUD API | API de e-commerce anterior ao DSCommerce, com CRUD e relacionamentos JPA. | [Código](https://github.com/mateusribeirocampos/spring-boot-crud-api-template) · [API](https://spring-boot-ecommerce-api.onrender.com/products) |

A API CRUD também usa o plano gratuito do Render e pode demorar após um período sem uso.

## Formação e estudos

Concluí Java Spring Expert e Java Spring Professional na DevSuperior. Atualmente estudo AWS, Kubernetes e projeto de sistemas.

Minhas publicações científicas estão no ORCID.

[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-9317-3215)

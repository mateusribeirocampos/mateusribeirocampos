# Mateus Ribeiro de Campos

Português · [English](README.md)

[Portfólio](https://mateusrcampos.com.br/pt-BR) · [LinkedIn](https://www.linkedin.com/in/mateus-ribeiro-de-campos-6a135331) · [Contato](https://mateusrcampos.com.br/pt-BR/contact)

Sou desenvolvedor backend, moro em Ouro Fino, MG, e busco uma oportunidade júnior com Java e Spring Boot. Desenvolvo APIs REST e produtos próprios, como o CVnoAlvo e o Defensivo Certo, ambos disponíveis online.

Concluí o bacharelado em Ciência da Computação na Universidade Anhembi Morumbi em janeiro de 2026. Minha experiência profissional em backend inclui um estágio na Isaac Kennedy, de agosto a novembro de 2025, com Node.js e TypeScript em uma plataforma de pagamentos.

Antes de migrar para o desenvolvimento de software, trabalhei com pesquisa científica, inclusive no INRAE, na França, onde usei Python e R para análise de dados.

## Tecnologias que uso

- Java 21, Spring Boot, Spring Security, JPA/Hibernate e PostgreSQL.
- JUnit, Mockito, MockMvc e Testcontainers nos testes automatizados; GitHub Actions para integração contínua e Docker para deploy.
- Node.js e TypeScript no backend, com NestJS, Prisma e Jest na aplicação do meu portfólio. React e Next.js nas interfaces.

Concluí os cursos Java Spring Expert e Java Spring Professional da DevSuperior. Atualmente estudo AWS, Kubernetes e projeto de sistemas.

## Projetos selecionados

### DSCommerce

API REST de e-commerce com Java e Spring Boot. O código é público, com testes e instruções para execução local. Comecei o projeto durante o curso Spring Boot Professional da DevSuperior e continuei implementando funcionalidades e corrigindo problemas além dos exercícios do curso.

- Autenticação OAuth2/JWT, rotação de refresh tokens persistidos e regras de acesso para administradores e donos dos recursos.
- Testes unitários, de controllers e de integração com JUnit, Mockito e MockMvc. O GitHub Actions executa a verificação Maven e o build da imagem Docker.
- Migrações de banco com Flyway e documentação OpenAPI. Também substituí consultas N+1 no login por uma única consulta.

[Backend](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce) · [Frontend](https://github.com/mateusribeirocampos/dscommerce-frontend) · [Demo](https://dscommerce-frontend.vercel.app/catalogo) · [Especificação OpenAPI](https://github.com/mateusribeirocampos/project-spring-boot-dscommerce/blob/main/docs/openapi.json) · [API](https://project-spring-boot-dscommerce.onrender.com/products)

A API usa o plano gratuito do Render e pode levar alguns minutos para responder após um período sem uso.

### CVnoAlvo

Meu produto para adequação de currículos a vagas, desenvolvido com Java, Spring Boot, PostgreSQL e Next.js. A aplicação compara o currículo com uma vaga e gera versões em PDF e DOCX com formatação voltada aos sistemas de triagem de currículos (ATS).

Sou responsável pelo desenvolvimento e pela operação da aplicação. Integrei a API da OpenAI para geração dos documentos e o Stripe para pagamentos de assinaturas. As gerações são processadas em uma fila assíncrona, com registro de uso e monitoramento por Prometheus e Grafana.

[Produto](https://cvnoalvo.com.br) · [Detalhes do projeto](https://mateusrcampos.com.br/pt-BR/projects#cvnoalvo)

O repositório é privado por se tratar de um produto comercial.

### Defensivo Certo

Aplicação web para consultar defensivos agrícolas registrados, com dados oficiais do AGROFIT obtidos pela Embrapa AgroAPI. É um projeto em que também aproveito minha formação em Agronomia.

O backend é um monólito modular em Java e Spring Boot, com PostgreSQL e frontend Next.js. Implementei a sincronização semanal do catálogo com cache e detecção de alterações. Os testes de integração usam Testcontainers com PostgreSQL real, incluindo cenários de concorrência no limite de sessões e no limitador de requisições.

[Produto](https://defensivocerto.com.br) · [Detalhes do projeto](https://mateusrcampos.com.br/pt-BR/projects#defensivo-certo)

O repositório é privado.

### Portfólio pessoal

O site tem frontend Next.js em português e inglês e uma API NestJS com Prisma e PostgreSQL. O backend recebe mensagens de contato, registra downloads de currículo e visualizações de páginas. O acesso administrativo usa autenticação JWT, com validação de entradas e limitação de requisições na API. Os testes usam Jest e Supertest.

[Repositório](https://github.com/mateusribeirocampos/portfolio) · [Site](https://mateusrcampos.com.br/pt-BR)

## Outros projetos

| Projeto | O que desenvolvi | Links |
| --- | --- | --- |
| SYSMP | Gestão de entregas de documentos e prazos com React, Express, PostgreSQL, JWT e atualizações por Socket.io. | [Código](https://github.com/mateusribeirocampos/sysmp) · [Demo](https://sysmp.vercel.app/login) |
| Dragenda | Agendamento de consultas médicas com React, aplicativo mobile React Native e API Node.js/Express com SQLite. | [Código](https://github.com/mateusribeirocampos/dragenda) · [Demo web](https://dragenda.vercel.app/) |
| Santa Rita | Site da igreja e administração de conteúdo com React, TypeScript, Express, Prisma e PostgreSQL. | [Código](https://github.com/mateusribeirocampos/santarita) · [Site](https://igrejasantaritaourofino.vercel.app/) |
| Spring Boot CRUD API | API de e-commerce anterior ao DSCommerce, com operações CRUD, relacionamentos JPA e configuração por ambiente. | [Código](https://github.com/mateusribeirocampos/spring-boot-crud-api-template) · [API](https://spring-boot-ecommerce-api.onrender.com/products) |

A API CRUD também usa o plano gratuito do Render e pode demorar para responder após um período sem uso.

Minhas publicações científicas estão no [ORCID](https://orcid.org/0000-0001-9317-3215).

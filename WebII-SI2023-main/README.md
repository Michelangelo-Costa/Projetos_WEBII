# Projetos Web II - SI 2023

Repositorio de projetos desenvolvidos na disciplina de **Desenvolvimento Web II** do curso de Sistemas de Informacao da UNIFESSPA.

Este repositorio contem uma colecao de projetos praticos que abrangem desenvolvimento **Backend**, **Frontend** e fundamentos de **TypeScript**, demonstrando diferentes tecnologias e padroes de desenvolvimento web moderno.

---

## Estrutura do Repositorio

```
WebII-SI2023-main/
├── Backend/
│   ├── api-auth/           # API com autenticacao JWT
│   ├── api-docker/         # API containerizada com Docker
│   ├── api-fastify-knexjs/ # API REST com Fastify e Knex.js
│   ├── api-orm/            # API com Prisma ORM
│   └── support-tickets/    # Sistema de tickets com Node.js puro
├── Frontend/
│   ├── adivinhe/           # Jogo de adivinhacao com React
│   ├── classroom/          # Contador interativo com React Hooks
│   ├── react-forms/        # Formularios com validacao (React Hook Form + Yup)
│   └── react-router/       # Navegacao com React Router
└── TypeScript/
    └── exemplos/           # Fundamentos de TypeScript
```

---

## Backend

### 1. API Auth (api-auth)

API REST com sistema de autenticacao usando **JWT (JSON Web Tokens)**.

**Tecnologias:**
- Express.js
- TypeScript
- JWT (jsonwebtoken)
- express-async-errors

**Funcionalidades:**
- Autenticacao de usuarios com JWT
- Middleware de verificacao de autenticacao
- Controle de autorizacao baseado em roles
- Tratamento de erros personalizado

**Como executar:**
```bash
cd Backend/api-auth
npm install
npm run dev
```

---

### 2. API Docker (api-docker)

Demonstracao de containerizacao de uma API Node.js com **Docker** e **PostgreSQL**.

**Tecnologias:**
- Docker & Docker Compose
- Node.js com TypeScript
- PostgreSQL

**Servicos:**
- `api`: Container da aplicacao Node.js (porta 3333)
- `postgres`: Container do banco de dados PostgreSQL (porta 5432)

**Como executar:**
```bash
cd Backend/api-docker
docker-compose up -d
```

---

### 3. API Fastify + Knex.js (api-fastify-knexjs)

API REST para gerenciamento de **cursos** e **modulos** utilizando Fastify e Knex.js como query builder.

**Tecnologias:**
- Fastify
- Knex.js (Query Builder)
- SQLite
- TypeScript

**Endpoints:**
| Metodo | Rota                    | Descricao                      |
|--------|-------------------------|--------------------------------|
| GET    | `/courses`              | Lista todos os cursos          |
| POST   | `/courses`              | Cria um novo curso             |
| PUT    | `/courses/:id`          | Atualiza um curso              |
| GET    | `/modules`              | Lista todos os modulos         |
| POST   | `/modules`              | Cria um novo modulo            |
| GET    | `/courses/:id/modules`  | Lista modulos de um curso      |

**Como executar:**
```bash
cd Backend/api-fastify-knexjs
npm install
npx knex migrate:latest
npm run dev
```

---

### 4. API ORM (api-orm)

API REST com **Prisma ORM** e PostgreSQL para gerenciamento de usuarios e questoes.

**Tecnologias:**
- Fastify
- Prisma ORM
- PostgreSQL
- TypeScript

**Modelos:**
- **User**: Gerenciamento de usuarios (id, name, email)
- **Question**: Questoes vinculadas a usuarios (title, content, timestamps)

**Como executar:**
```bash
cd Backend/api-orm
npm install
npx prisma migrate dev
npm run dev
```

---

### 5. Support Tickets (support-tickets)

Sistema de tickets de suporte construido com **Node.js puro** (sem frameworks), demonstrando conceitos fundamentais de HTTP.

**Tecnologias:**
- Node.js (http module nativo)
- JavaScript
- JSON como banco de dados

**Funcionalidades:**
- Criacao e atualizacao de tickets
- Middlewares customizados (JSON handler, Route handler)
- Parser de rotas e query params

**Como executar:**
```bash
cd Backend/support-tickets
npm install
npm start
```

---

## Frontend

### 1. Adivinhe (adivinhe)

Jogo de adivinhacao de palavras desenvolvido com **React** e **Vite**.

**Tecnologias:**
- React 18
- TypeScript
- Vite
- CSS Modules

**Como executar:**
```bash
cd Frontend/adivinhe
npm install
npm run dev
```

---

### 2. Classroom (classroom)

Aplicacao de contador interativo demonstrando o uso de **React Hooks** (`useState` e `useEffect`).

**Tecnologias:**
- React 18
- TypeScript
- Vite
- CSS Modules

**Conceitos abordados:**
- Gerenciamento de estado com `useState`
- Efeitos colaterais com `useEffect`
- Componentizacao

**Como executar:**
```bash
cd Frontend/classroom
npm install
npm run dev
```

---

### 3. React Forms (react-forms)

Formulario de cadastro de eventos com **validacao robusta** usando React Hook Form e Yup.

**Tecnologias:**
- React 18
- TypeScript
- React Hook Form
- Yup (validacao de schema)
- Vite

**Campos validados:**
- Nome do evento (obrigatorio)
- Data (obrigatorio)
- Assunto (selecao obrigatoria)
- Descricao (minimo 10 caracteres)

**Como executar:**
```bash
cd Frontend/react-forms
npm install
npm run dev
```

---

### 4. React Router (react-router)

Demonstracao de navegacao SPA com **React Router**.

**Tecnologias:**
- React 18
- React Router
- TypeScript
- Vite

**Rotas:**
| Rota           | Pagina           |
|----------------|------------------|
| `/`            | Home             |
| `/products`    | Lista de Produtos|
| `/details/:id` | Detalhes         |
| `*`            | 404 Not Found    |

**Como executar:**
```bash
cd Frontend/react-router
npm install
npm run dev
```

---

## TypeScript

Colecao de exemplos praticos demonstrando os **fundamentos do TypeScript**:

| Arquivo       | Conteudo                                     |
|---------------|----------------------------------------------|
| `exemplo01.ts`| Variaveis (let, const), funcoes, objetos     |
| `exemplo02.ts`| Tipos basicos e inferencia de tipos          |
| `exemplo03.ts`| Arrays e funcoes tipadas                     |
| `exemplo04.ts`| Parametros opcionais e valores default       |
| `exemplo05.ts`| Interfaces, Types e heranca de tipos         |

**Como executar:**
```bash
cd TypeScript
npx ts-node exemplo01.ts
```

---

## Tecnologias Utilizadas

### Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat&logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)

---

## Pre-requisitos

- [Node.js](https://nodejs.org/) (v18 ou superior)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/)
- [Docker](https://www.docker.com/) (para projetos containerizados)
- [PostgreSQL](https://www.postgresql.org/) (para projetos com banco de dados)

---

## Autor

**Michelangelo Costa**

Projetos desenvolvidos durante a disciplina de Desenvolvimento Web II - UNIFESSPA

---

## Licenca

Este projeto e destinado para fins educacionais.

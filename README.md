<div align="center">

# 📸 Gallery Plus

**Uma aplicação full-stack moderna para visualização e gerenciamento de imagens**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![React Query](https://img.shields.io/badge/React_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)](https://tanstack.com/query/latest)
[![Vite](https://img.shields.io/badge/Vite_6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)](https://fastify.dev/)

</div>

---

## 🌐 Deploy em Produção

A aplicação está no ar! Você pode testar e visualizar o projeto funcionando através do link abaixo:

🔗 **[Acessar Gallery Plus no Render](https://gallery-plus-frontend.onrender.com/)**

---

## Sobre o Projeto

O **Gallery Plus** é uma aplicação web completa (Full-Stack) focada no gerenciamento, organização e visualização de imagens. 

O projeto adota a arquitetura de *Monorepo*, mantendo o código do cliente (Frontend) e do servidor (Backend) no mesmo repositório. O Backend foi construído visando altíssima performance utilizando **Fastify**, com validações rigorosas via **Zod**. O Frontend entrega uma interface rápida, acessível e reativa utilizando **React 19**, estilização com o novíssimo **Tailwind CSS v4**, e gerenciamento de estado/cache de requisições com **TanStack React Query**.

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Arquitetura e Tecnologias](#arquitetura-e-tecnologias)
- [Endpoints da API (Backend)](#endpoints-da-api-backend)
- [Como Executar Localmente](#como-executar-localmente)
- [Estrutura de Pastas](#estrutura-de-pastas)

---

## Funcionalidades

### Frontend (SPA)
- ✅ **Interface Moderna e Acessível:** UI reativa construída com React 19 e componentes acessíveis baseados em Radix UI.
- ✅ **Gerenciamento de Estado de Servidor:** Cache poderoso, revalidação e busca de dados assíncrona com TanStack React Query.
- ✅ **Estilização de Ponta:** Design responsivo implementado com Tailwind CSS v4 e Tailwind Variants.
- ✅ **Formulários Seguros:** Validação de ponta a ponta no cliente utilizando React Hook Form integrado com Zod.
- ✅ **Feedback Visual:** Notificações elegantes de sucesso e erro utilizando a biblioteca Sonner.

### Backend (API REST)
- ✅ **Upload de Mídias:** Suporte a upload de arquivos binários de imagem via `@fastify/multipart`.
- ✅ **Arquivos Estáticos:** Servidor configurado para entregar as imagens via HTTP com `@fastify/static`.
- ✅ **Organização Lógica:** Associação e desassociação N:N de fotos com múltiplos álbuns.
- ✅ **Busca e Filtros:** Endpoint de listagem de fotos com suporte a filtros dinâmicos por álbum e termos de busca.
- ✅ **Validação Estrita:** Proteção de todos os endpoints com Schemas do Zod para garantir a integridade dos dados (`body`, `params` e `query`).

---

## Arquitetura e Tecnologias

A aplicação separa claramente as responsabilidades, unindo tudo com a segurança do **TypeScript** End-to-End.

| Categoria       | Tecnologia                 | Função principal                               |
| --------------- | -------------------------- | ---------------------------------------------- |
| Linguagem       | TypeScript                 | Tipagem estática rigorosa no Front e no Back   |
| Frontend        | React 19 + SWC             | Construção da interface de usuário             |
| Estilização     | Tailwind CSS v4            | Framework CSS utilitário para design ágil      |
| Data Fetching   | TanStack React Query       | Gerenciamento de estado de requisições e cache |
| Componentes     | Radix UI                   | Primitivas de UI sem estilo focadas em acessibilidade |
| Backend         | Node.js + Fastify          | Servidor HTTP de altíssima performance         |
| Validação       | Zod                        | Parsing e validação de dados em ambas as pontas|
| Bundler (API)   | tsup                       | Empacotamento eficiente do código backend      |
| Package Manager | pnpm                       | Gerenciador de dependências rápido             |

---

## Endpoints da API (Backend)

Uma **Collection do Postman** (`Gallery+.postman_collection.json`) está inclusa na raiz do projeto para facilitar os testes.

### Álbuns (`/albums`)

| Método | Rota             | Descrição                      |
| ------ | ---------------- | ------------------------------ |
| GET    | `/albums`        | Lista todos os álbuns criados  |
| GET    | `/albums/:id`    | Busca os detalhes de um álbum  |
| POST   | `/albums`        | Cria um novo álbum             |
| DELETE | `/albums/:id`    | Deleta um álbum existente      |

### Fotos (`/photos`)

| Método | Rota                   | Descrição                                                                 |
| ------ | ---------------------- | ------------------------------------------------------------------------- |
| GET    | `/photos`              | Lista fotos (Suporta Query Params: `?albumId=123` e `?q=termo_de_busca`)|
| GET    | `/photos/:id`          | Busca os detalhes de uma foto específica                                  |
| POST   | `/photos`              | Registra uma nova foto no sistema (Apenas título/dados estruturais)       |
| POST   | `/photos/:id/image`    | **Upload:** Envia o arquivo de imagem via `multipart/form-data`           |
| PATCH  | `/photos/:id`          | Atualiza as informações básicas (título) de uma foto                      |
| PUT    | `/photos/:id/albums`   | Adiciona ou remove a foto de determinados álbuns                          |
| DELETE | `/photos/:id`          | Deleta a foto do sistema                                                  |

---

## Como Executar Localmente

### Pré-requisitos

- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/installation) instalado (`npm install -g pnpm`)

### Passo a passo

**1. Clone o repositório e instale as dependências**

~~~bash
git clone https://github.com/gabriel-smartins/gallery-plus.git
cd gallery-plus
pnpm install
~~~

**2. Inicie o Servidor Backend (API)**

Abra um terminal na raiz do projeto:

~~~bash
pnpm dev-server
~~~

**3. Inicie o Frontend (React/Vite)**

Abra **outro terminal** na raiz do projeto:

~~~bash
pnpm dev
~~~

Acesse no navegador: **http://localhost:5173**

### Build de Produção

Para testar a versão otimizada de produção localmente, utilize os scripts integrados:

~~~bash
# Compila o backend e o frontend simultaneamente
pnpm build

# Roda o servidor backend otimizado
pnpm run-server
~~~

---

## Estrutura de Pastas

A estrutura adota o padrão *Monorepo*, organizando os ambientes em pastas dedicadas.

~~~text
gallery-plus/
│
├── data/                      # Armazenamento local (Imagens/Arquivos físicos)
├── public/                    # Assets estáticos globais
│
├── server/                    # ⚙️ BACKEND (Fastify + Zod)
│   ├── albums/                # Domínio: Rotas, Controllers e Schemas de Álbuns
│   ├── photos/                # Domínio: Rotas, Controllers e Schemas de Fotos
│   ├── services/              # Camada de Serviços (Regras de negócio)
│   ├── main.ts                # Entry-point do Fastify e registro de rotas
│   └── models.ts              # Modelos de dados genéricos
│
├── src/                       # 🎨 FRONTEND (React + Vite)
│   ├── assets/                # Imagens, ícones genéricos
│   ├── components/            # Componentes visuais isolados
│   ├── contexts/              # Context API (Gerenciamento de estado global)
│   ├── helpers/               # Funções utilitárias e formatadores
│   ├── pages/                 # Views completas (Telas da aplicação)
│   ├── App.tsx                # Roteador raiz do Frontend
│   └── main.tsx               # Entry-point do React
│
├── Gallery+.postman_collection.json # 🚀 Coleção do Postman para teste da API
├── package.json               # Dependências unificadas e scripts
└── vite.config.ts             # Configuração do Vite e plugins SWC
~~~

---

<div align="center">

Desenvolvido por Gabriel. Criado com foco em performance e ecossistema TypeScript moderno.

</div>

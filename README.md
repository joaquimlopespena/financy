# Financy

App de finanças pessoais: cadastre categorias, lance receitas e despesas e acompanhe tudo em um painel.

## Telas

Login · Registrar · Dashboard · Transações · Categorias · Perfil

## Stack

| Parte | Tecnologias |
|---|---|
| `frontend/` | React 19, Vite, TypeScript, Tailwind, shadcn/Radix, Apollo Client, Zustand |
| `backend/` | Node, Express, GraphQL (Apollo Server + type-graphql), JWT, bcrypt |
| Banco | SQLite via Prisma 7 (arquivo local, sem servidor de banco) |

Modelos: `User`, `Category`, `Transaction` (tipo receita ou despesa).

## Rodando com Docker (recomendado)

Precisa só de Docker com Compose. Não precisa instalar Node.

```bash
docker compose up -d
```

- Frontend: http://localhost:5173
- API GraphQL: http://localhost:3000/graphql

O primeiro start demora alguns minutos (`npm install` dentro dos containers). Acompanhe com `docker compose logs -f`.

Para parar: `docker compose down`.

Notas:
- O banco SQLite fica em `backend/prisma/db/dev.db` (fora do git). Apagar esse arquivo zera os dados.
- O `JWT_SECRET` do compose é só de desenvolvimento. Troque antes de qualquer uso real.
- Os containers rodam com uid 1000 para que `node_modules` e o banco fiquem com o seu usuário. Se o seu uid for outro, ajuste `user:` no `docker-compose.yml`.

## Rodando sem Docker

Precisa de Node 20.19+ (ou 22+).

**Backend**
```bash
cd backend
cp .env.example .env     # preencha JWT_SECRET e DATABASE_URL (ex.: file:./prisma/db/dev.db)
mkdir -p prisma/db
npm install
npx prisma generate
npx prisma migrate deploy
npm run dev              # http://localhost:3000/graphql
```

**Frontend**
```bash
cd frontend
npm install
npm run dev              # http://localhost:5173
```

O frontend chama a API em `http://localhost:3000/graphql` (definido em `frontend/src/lib/graphql/apollo.ts`).

## Primeiros passos no app

1. Crie uma conta em **Registrar**.
2. Em **Categorias**, crie ao menos uma. Sem categoria o seletor de **Transações** fica vazio.
3. Lance suas transações.

## Estrutura

```
financy/
├── backend/     API GraphQL (src/modules: users, categories, transactions) + prisma/
├── frontend/    App React (src/pages, src/stores, src/lib/graphql)
├── docker-compose.yml
└── README.md
```

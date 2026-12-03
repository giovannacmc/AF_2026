# Gestor Financeiro Pessoal

Projeto desenvolvido como avaliação final da faculdade. É um sistema para controlar as finanças pessoais, onde dá para cadastrar receitas e despesas, separar por categoria e acompanhar o saldo.

O frontend foi feito em Angular e consome uma API REST em Node.js, com os dados salvos no MongoDB.

![Tela principal](prints/tela-principal.png)

## Funcionalidades

- Cadastrar receitas e despesas com descrição, categoria, valor e data
- Listar todas as movimentações, das mais recentes para as mais antigas
- Editar e excluir movimentações
- Filtrar a lista por categoria
- Cada categoria tem uma cor diferente na lista
- Total de receitas, total de despesas e saldo atualizados automaticamente
- Gráfico de pizza com as despesas de cada categoria

## Tecnologias

**Frontend**
- Angular
- Chart.js

**Backend**
- Node.js
- Express
- MongoDB Atlas
- Mongoose
- dotenv

## Prints

Filtro por categoria e edição de uma movimentação:

![Filtro e edição](prints/filtro-e-edicao.png)

## Estrutura do projeto

```
AF_2026/
├── backend/
│   └── src/
│       ├── controllers/   funções do CRUD
│       ├── models/        schema do Mongoose
│       ├── routes/        rotas da API
│       └── server.js      inicia a API e conecta no banco
└── frontend/
    └── src/app/
        ├── components/    formulario, lista e grafico
        ├── models/        formato dos dados e cores das categorias
        └── services/      serviço que consome a API
```

## Rotas da API

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/api/movimentacoes` | Lista as movimentações |
| POST | `/api/movimentacoes` | Cadastra uma movimentação |
| PUT | `/api/movimentacoes/:id` | Edita uma movimentação |
| DELETE | `/api/movimentacoes/:id` | Exclui uma movimentação |

## Como rodar

É preciso ter o Node.js instalado (versão 22.22.3 ou mais nova) e um banco MongoDB, que pode ser local ou no Atlas.

### Backend

Na pasta `backend`, crie um arquivo `.env` seguindo o `.env.example`:

```
PORT=3000
MONGODB_URI=sua_string_de_conexao_do_mongodb
```

Depois rode:

```
cd backend
npm install
npm start
```

### Frontend

Em outro terminal:

```
cd frontend
npm install
npx ng serve
```

Depois é só abrir http://localhost:4200 no navegador.

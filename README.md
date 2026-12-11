# 🅿️ ParkFlow API

API REST para **gerenciamento de estacionamentos**: controle de vagas, veículos, usuários, reservas, planos mensais e registro de entrada e saída com cálculo do valor a pagar.

## ✨ Funcionalidades

- Cadastro de usuários e login com **JWT** (senhas com hash **bcrypt**)
- Rotas protegidas por token
- Cadastro de veículos com validação de placa duplicada
- Controle de vagas por tipo (**Comum, Premium, PCD, Idoso**) e status (**Livre, Ocupada, Reservada**)
- Reservas de vagas
- Registro de entrada e saída (diaristas e mensalistas) com cálculo do valor
- Planos mensais

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| Runtime | Node.js |
| Framework | Express 5 |
| ORM / Banco | Sequelize + MySQL |
| Autenticação | JSON Web Token, bcrypt |
| Desenvolvimento | nodemon, dotenv |

## 🗂️ Estrutura

```text
parkflow/
├── server.js            inicia o banco e o servidor
├── src/
│   ├── app.js           configuração do Express e rotas
│   ├── config/          conexão com o banco (Sequelize)
│   ├── controllers/     regras de cada recurso
│   ├── middlewares/     autenticação JWT
│   ├── models/          tabelas e relacionamentos
│   └── routes/          definição das rotas
└── docs/
    └── testes-insomnia.md   roteiro de testes da API
```

## 🚀 Como rodar

Pré-requisitos: Node.js 18+ e MySQL.

```bash
# 1. Clone o repositório
git clone https://github.com/NathanCastiglio/parkflow.git
cd parkflow

# 2. Instale as dependências
npm install

# 3. Crie o arquivo .env a partir do exemplo e preencha com seus dados
cp .env.example .env

# 4. Crie o banco no MySQL (o nome deve ser o mesmo de DB_NAME)
#    CREATE DATABASE parkflow;

# 5. Inicie em modo de desenvolvimento
npm run dev
```

As tabelas são criadas automaticamente na primeira execução. A API sobe em `http://localhost:3000`.

### Variáveis de ambiente

| Variável | Descrição |
|---|---|
| `DB_NAME` | Nome do banco MySQL |
| `DB_USER` | Usuário do banco |
| `DB_PASSWORD` | Senha do banco |
| `DB_HOST` | Endereço do banco (ex.: `localhost`) |
| `JWT_SECRET` | Chave usada para assinar os tokens (use um texto longo e aleatório) |
| `PORT` | Porta da API (padrão `3000`) |

## 📡 Endpoints

| Recurso | Rotas |
|---|---|
| Autenticação | `POST /login` |
| Usuários | `POST /usuarios` · `GET /usuarios` · `GET/PUT/DELETE /usuarios/:id` |
| Veículos | `GET/POST /veiculos` · `GET/PUT/DELETE /veiculos/:id` |
| Vagas | `GET/POST /vagas` · `GET/PUT/DELETE /vagas/:id` |
| Estacionamentos (entrada/saída) | `GET/POST /estacionamentos` · `GET/PUT/DELETE /estacionamentos/:id` |
| Reservas | `GET/POST /reservas` · `GET/PUT/DELETE /reservas/:id` |
| Planos mensais | `GET/POST /planos-mensais` · `GET/PUT/DELETE /planos-mensais/:id` |

Exemplos de requisições e respostas estão em [`docs/testes-insomnia.md`](docs/testes-insomnia.md).

## 👤 Autor

**Nathan Castiglio** · [GitHub](https://github.com/NathanCastiglio)

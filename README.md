# Webhook Inspector

Uma aplicação moderna para capturar, visualizar e gerenciar requisições de webhooks em tempo real.

## 🚀 Tecnologias

### Backend (API)
- **Fastify** - Framework web rápido e eficiente
- **TypeScript** - Tipagem estática
- **Drizzle ORM** - ORM type-safe para PostgreSQL
- **Zod** - Validação de schemas
- **Scalar** - Documentação interativa da API

### Frontend (Web)
- **React 19** - Biblioteca UI moderna
- **Vite** - Build tool ultrarrápido
- **TypeScript** - Tipagem estática
- **TailwindCSS** - Framework CSS utilitário

### Infraestrutura
- **PostgreSQL 17** - Banco de dados relacional
- **Docker** - Containerização
- **pnpm** - Gerenciador de pacotes

## 📦 Instalação

### Pré-requisitos
- Node.js 18+ 
- pnpm instalado globalmente
- Docker e Docker Compose

```bash
# Instalar pnpm globalmente
npm install -g pnpm
```

### Clonar o repositório
```bash
git clone <repository-url>
cd node-react
```

### Instalar dependências
```bash
# Na raiz do projeto (instala dependências de workspace)
pnpm install
```

## 🐳 Configuração do Banco de Dados

1. Inicie o PostgreSQL com Docker:
```bash
cd api
docker-compose up -d
```

2. Configure as variáveis de ambiente:
```bash
# Na pasta api/, crie um arquivo .env
cat > .env << EOF
DATABASE_URL=postgresql://docker:docker@localhost:5432/webhooks
NODE_ENV=development
PORT=3333
EOF
```

3. Execute as migrações:
```bash
cd api
pnpm db:generate
pnpm db:migrate
```

## ▶️ Executar a Aplicação

### Backend (API)
```bash
cd api
pnpm dev
```
A API estará disponível em `http://localhost:3333`
Documentação interativa em `http://localhost:3333/docs`

### Frontend (Web)
```bash
cd web
pnpm dev
```
A aplicação web estará disponível em `http://localhost:5173`

## 📚 Scripts Disponíveis

### API
- `pnpm dev` - Inicia o servidor em modo desenvolvimento
- `pnpm db:generate` - Gera migrações do Drizzle
- `pnpm db:migrate` - Executa migrações no banco
- `pnpm db:studio` - Abre o Drizzle Studio (GUI do banco)
- `pnpm format` - Formata o código com Biome

### Web
- `pnpm dev` - Inicia o servidor de desenvolvimento
- `pnpm build` - Build para produção
- `pnpm preview` - Preview do build de produção

## 🗂️ Estrutura do Projeto

```
node-react/
├── api/                    # Backend API
│   ├── src/
│   │   ├── db/            # Database (Drizzle ORM)
│   │   ├── routes/        # Rotas da API
│   │   └── server.ts      # Servidor Fastify
│   ├── docker-compose.yml # Configuração PostgreSQL
│   └── package.json
│
└── web/                    # Frontend React
    ├── src/
    │   ├── app.tsx        # Componente principal
    │   └── main.tsx       # Entry point
    └── package.json
```

## 🔌 Funcionalidades da API

- **POST** `/webhooks` - Captura uma requisição de webhook
- **GET** `/webhooks` - Lista todos os webhooks capturados
- **GET** `/webhooks/:id` - Obtém detalhes de um webhook específico
- **DELETE** `/webhooks/:id` - Remove um webhook

## 📝 Licença

ISC

# Projeto Cadastro de Usuário

Projeto full stack para cadastro e listagem de usuários, utilizando **Node.js + Express + Prisma + MongoDB** no backend e **React (Vite)** no frontend.

---

## 🚀 Tecnologias

**Backend:**
- Node.js  
- Express  
- Prisma ORM  
- MongoDB  

**Frontend:**
- React (Vite)  
- Axios  
- CSS  

---

## ⚙️ Como executar

### Backend
```bash
# Acesse a pasta da API
cd API

# Instale as dependências
npm install

# Configure o arquivo .env com sua conexão MongoDB
# Exemplo:
# DATABASE_URL="mongodb+srv://usuario:senha@cluster.mongodb.net/nomeBanco"

# Gere o cliente Prisma
npx prisma generate

# Envie o esquema para o banco de dados
npx prisma db push

# Execute o servidor
npm run dev

A API roda em: http://localhost:3000


Frontend
# Acesse a pasta do frontend
cd cadastro-usuario

# Instale as dependências
npm install

# Execute o projeto
npm run dev


O frontend roda em: http://localhost:5173


PROJETO CADASTRO-USUARIO/
├── API/                  # Backend
│   ├── prisma/
│   ├── server.js
│   ├── .env
│   └── package.json
│
└── cadastro-usuario/     # Frontend
    ├── src/
    │   ├── pages/
    │   ├── services/
    │   └── assets/
    ├── index.html
    └── package.json


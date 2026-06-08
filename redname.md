🏁 API de Corridas — corridas_db
API RESTful para gerenciamento de corredores, registro de voltas e geração de rankings em eventos de corrida. Desenvolvida com Node.js, Express e MySQL.

🛠️ Tecnologias Utilizadas
TecnologiaVersãoFinalidadeNode.js—Ambiente de execução JavaScriptExpress^5.2.1Framework HTTP e roteamentoMySQL2^3.22.5Conexão com banco de dados MySQLbcrypt—Hash e validação de senhasjsonwebtoken (JWT)—Autenticação via tokensdotenv—Gerenciamento de variáveis de ambienteCORS^2.8.6Controle de acesso cross-originHelmet^8.2.0Segurança HTTP (headers)Morgan^1.11.0Logging de requisições HTTP

📁 Estrutura do Sistema
api-produto-final-main/
│
├── server.js              # Ponto de entrada — inicia o servidor na porta configurada
├── app.js                 # Configuração do Express, middlewares e registro de rotas
├── db.js                  # Conexão com o banco de dados MySQL via pool de conexões
│
├── middleware/
│   └── auth.js            # Middleware de autenticação JWT (verificação de token Bearer)
│
├── routes/
│   ├── user.js            # CRUD de usuários administrativos + login com JWT
│   ├── corredores.js      # CRUD de corredores (protegido por token)
│   ├── voltas.js          # Registro e consulta de voltas (protegido por token)
│   └── cliente.js         # Rotas públicas de leitura (sem autenticação)
│
├── sql/
│   └── DDL.sql            # Script de criação do banco de dados `corridas_db`
│
├── .env.example           # Modelo de variáveis de ambiente
└── package.json           # Dependências e metadados do projeto
Banco de Dados (corridas_db)
O banco possui três tabelas principais:

users — Usuários administrativos do sistema (id, nome, email, senha)
corredores — Atletas cadastrados (id, nome, email, senha, turma, equipe)
voltas — Registros de tempo por corredor (id, tempo, data, corredores_id)

A tabela voltas se relaciona com corredores via chave estrangeira (corredores_id → corredores.id).

✅ Funcionalidades Implementadas
🔐 Autenticação (/users)

POST /users — Cadastro de novo usuário com validação de e-mail e hash de senha (bcrypt)
POST /users/login — Login com geração de token JWT (validade de 8h)
GET /users — Listagem de todos os usuários (sem retornar senhas)
PUT /users/:id — Atualização de dados do usuário
DELETE /users/:id — Remoção de usuário

🏃 Corredores (/corredores) — rotas GET/PUT/DELETE protegidas por JWT

POST /corredores — Cadastro de corredor (público, sem token)
GET /corredores — Listagem de todos os corredores
PUT /corredores/:id — Atualização de dados do corredor
DELETE /corredores/:id — Remoção de corredor

⏱️ Voltas (/voltas) — todas protegidas por JWT

POST /voltas — Registro de uma nova volta para um corredor
GET /voltas/contagem — Total geral de voltas registradas
GET /voltas/contagem/:id_corredor — Total de voltas de um corredor específico
GET /voltas/melhor-volta — Melhor volta registrada no sistema
GET /voltas/melhor/:id_corredor — Melhor volta de um corredor específico
GET /voltas/top5-voltas — Top 5 melhores tempos gerais
GET /voltas/ranking — Ranking completo (melhor volta por corredor)

🌐 Rotas Públicas (/api/cliente) — sem autenticação

GET /api/cliente/ranking — Ranking geral público
GET /api/cliente/top5 — Top 5 melhores voltas
GET /api/cliente/melhor-volta — Melhor volta geral
GET /api/cliente/melhor-volta/:id_corredor — Melhor volta de um corredor
GET /api/cliente/contagem — Total de voltas geral
GET /api/cliente/contagem/:id_corredor — Total de voltas por corredor
GET /api/cliente/corredores — Lista pública de corredores com total de voltas
GET /api/cliente/corredores/:id — Perfil público de corredor com histórico de voltas


⚙️ Como Executar o Projeto

Clone o repositório e instale as dependências:

bashnpm install

Configure as variáveis de ambiente:

bashcp .env.example .env
Exemplo de .env:
envDB_HOST=localhost
DB_USER=root
DB_PASSWORD=sua_senha
DB_NAME=corridas_db
DB_PORT=3306
PORT=3000
JWT_SECRET=sua_chave_secreta

Execute o script SQL para criar o banco:

bashmysql -u root -p < sql/DDL.sql

Inicie o servidor:

bashnode server.js

📝 Observações

Rotas protegidas exigem o header Authorization: Bearer <token> obtido no login.
Senhas são armazenadas com hash bcrypt (nunca em texto puro).
O frontend é servido estaticamente a partir da pasta ../Front_api.(que não esta pronto ainda)
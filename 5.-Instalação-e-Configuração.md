Para executar o sistema corretamente, é necessário ter os seguintes softwares e
pacotes instalados:

● Node.js (versão 18 ou superior)
● npm (Node Package Manager)
● PostgreSQL (versão 13 ou superior)
● Git (para clonar o repositório)
● Sistema operacional: Linux Ubuntu 20.04 ou superior
● Editor de texto recomendado: VS Code
● Ferramenta de gerenciamento de variáveis: dotenv (incluída no projeto)

Passo a Passo de Instalação

1. Clonar o repositório:

git clone https://github.com/usuario/nome-do-projeto.git
cd nome-do-projeto

2. Instalar dependências do projeto:
npm install

3. Criar o banco de dados:

● Acesse o PostgreSQL com um usuário com permissões:
sudo -u postgres psql
● Execute os comandos:
CREATE DATABASE sistema_db;
CREATE USER sistema_user WITH PASSWORD 'senha_segura';
GRANT ALL PRIVILEGES ON DATABASE sistema_db TO sistema_user;
Configuração de Ambiente

1. Criar arquivo .env na raiz do projeto com o seguinte conteúdo:

PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=sistema_user
DB_PASSWORD=senha_segura
DB_NAME=sistema_db
JWT_SECRET=uma_chave_segura

2. Rodar as migrações (caso o projeto utilize):
npx prisma migrate dev
# ou
npm run migrate

3. Iniciar o servidor:
npm run dev

Exemplo Prático

As instruções acima permitem instalar o Node.js, configurar o banco de dados
PostgreSQL e rodar o sistema em um servidor Linux local ou remoto. O sistema
estará disponível na porta definida na variável PORT (por padrão, 3000)
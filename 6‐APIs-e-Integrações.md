Lista de Endpoints:

Método
Endpoint Descrição Parâmetros de
Entrada
Resposta Esperada
GET /users Retorna a lista de
usuários
cadastrados.
Nenhum. Lista de usuários em
formato JSON.

POST /users Cria um novo
usuário.
name (string),
email (string),
password
(string)
Objeto JSON com os
dados do usuário
criado e status 201
Created.

GET /users/
{id}
Retorna as
informações de
um usuário
específico.
id (path
parameter)
Objeto JSON com
dados do usuário.

DELETE
/users/
{id}
Remove um
usuário do
sistema.
id (path
parameter)
Código de status
204 No Content.

Autenticação:
A API utiliza autenticação via token JWT (JSON Web Token).
O usuário deve realizar login enviando um POST /auth/login com suas
credenciais.
Em seguida, o token recebido deve ser enviado no cabeçalho das requisições:
Authorization: Bearer <token>
Exemplos de Uso:
Exemplo com cURL:

# Criar um novo usuário
curl -X POST https://api.exemplo.com/users \
 -H "Content-Type: application/json" \
 -d '{"name": "João Silva", "email": "joao@email.com",
"password": "123456"}'
Exemplo de autenticação:
curl -X POST https://api.exemplo.com/auth/login \
 -H "Content-Type: application/json" \
 -d '{"email": "joao@email.com", "password": "123456"}'

Exemplo:
Para criar uma nova tarefa, a chamada seria:
POST /tasks
Corpo da Requisição (JSON):
{
 "title": "Finalizar relatório",
 "description": "Completar o relatório de APIs até
sexta-feira",
 "priority": "alta"
}
Resposta Esperada (200 OK):
{
 "id": 12,
 "title": "Finalizar relatório",
 "description": "Completar o relatório de APIs até
sexta-feira",
 "priority": "alta",
 "status": "pendente"
}
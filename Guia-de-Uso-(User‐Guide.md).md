1. Guia de Uso (User-Guide.md)
Esta página detalha como a plataforma é utilizada por diferentes perfis de usuário (Administradores, Vendedores, Clientes).

Guia de Uso: Plataforma E-commerce de Produtos Naturais
Este guia é um passo a passo para utilizar as funcionalidades essenciais da plataforma.

1. Acesso e Autenticação
1.1. Login (Administradores e Vendedores)
Acesse o Painel de Controle em \[URL_DO_PAINEL]/admin.

Utilize suas credenciais de acesso fornecidas pelo [Seu Sistema de Gestão].

Atenção: Se o login falhar, verifique a página [Manutenção e Suporte](https://www.google.com/search?q=%23manutencao-e-suporte-manutencao-e-suporte-md) para avisos de indisponibilidade ou entre em contato com o suporte.

1.2. Painel do Cliente (Lojista/Revendedor)
Os clientes finais não precisam de login para navegar, mas para gerenciar pedidos e compras recorrentes:

Acesse a área "Minha Conta" no canto superior direito do site.

Use o e-mail cadastrado ou faça login via [Método de Login Social, se houver].

2. Gestão de Produtos (Vendedores/Administradores)

2.1. Criação de Novo Produto
Passos:

No Painel, navegue até "Catálogo" > "Adicionar Novo Produto".

Preencha os campos obrigatórios e adicione a Descrição Completa (incluindo benefícios e modo de uso).

Faça o upload de pelo menos 3 imagens de alta qualidade.

Clique em "Salvar e Publicar".

2.2. Gestão de Variações (Ex: Sabor, Tamanho)
Para produtos com variações (ex: Chá de 100g e 250g):

Na tela de edição do produto, clique na aba "Variações".

Defina o atributo (ex: "Peso").

Adicione os valores (ex: "100g" e "250g").

Para cada variação, defina um Preço e Estoque específicos.

3. Processamento de Pedidos (Administradores)
3.1. Fluxo Padrão de Pedidos
Todos os pedidos seguem o seguinte fluxo de status:

Pendente de Pagamento: Aguardando confirmação (Pix/Boleto).

Aprovado: Pagamento confirmado.

Em Separação: O time está montando o pacote (ação manual).

Enviado: O código de rastreio foi gerado (ação do sistema ou manual).

Concluído: O produto foi entregue (ação do sistema, via notificação da transportadora).

Cancelado: Transação interrompida.

3.2. Ação Manual: Mudança de Status para "Em Separação"
Após a confirmação de pagamento:

Acesse "Vendas" > "Gerenciar Pedidos".

Localize o pedido (filtre por status Aprovado).

Clique em "Detalhes do Pedido" e mude o status para "Em Separação".

4. Integração de Pagamento (Gateway MP)
4.1. Configuração de Credenciais
Certifique-se de que suas chaves de produção do Mercado Pago estão configuradas no painel:

Acesse "Configurações" > "Integrações" > "Mercado Pago".

Insira o Access Token e a Public Key no ambiente de Produção.



2. Testes e Qualidade (Tests-and-Quality.md)
Esta página é crucial para desenvolvedores e equipe de QA (Quality Assurance).

Testes e Qualidade
Este guia define como garantir a qualidade das funcionalidades antes de cada implantação.

1. Ambiente de Testes (Sandbox)
1.1. URL de Teste
Todas as funcionalidades em desenvolvimento devem ser testadas em:

``` https://sandbox.[nome-do-seu-dominio].com.br ```

1.2. Credenciais de Teste
Para simular pagamentos reais sem custos, utilize as credenciais de TEST-USER e os Cartões de Teste do Mercado Pago (ou seu próprio sistema de simulação).

Referência Externa: Para obter uma lista de cartões de teste e usuários de teste, consulte a documentação oficial do Mercado Pago em [Credenciais de Teste MP](https://www.google.com/search?q=https://www.mercadopago.com.br/developers/pt/guides/resources/test-users).

2. Casos de Teste Essenciais (Checklist de QA)
2.1. Testes de Fluxo de Compra
2.2. Testes de Desempenho (Performance)
Tempo de Carregamento: O tempo de carregamento de páginas de produtos (incluindo imagens) deve ser inferior a 3 segundos.

Pico: A plataforma deve suportar X usuários simultâneos no checkout sem falhas (referência para o teste de carga).

3. Processo de Implantação (Deployment)
Todo merge para a branch main deve ser precedido por:

Aprovação em Pull Request (PR) por no mínimo 1 desenvolvedor.

100% dos testes de unidade (Unit Tests) aprovados.

Execução manual do Checklist de QA na sandbox.
# Introdução

***

## Descritivo do problema que o projeto se propõe a resolver
Sistema de controle de pedidos em uma lanchonete de bairro, garantindo que o atendimento aos clientes seja eficiente, com as seguintes funcionalidades:

* O sistema deverá ser de autoatendimento, permitindo ao cliente selecionar itens, finalizar o pedido e realizar pagamento sem precisar interagir com um atendente.
* Pedido
  * Identificação: O cliente pode optar por se identificar via CPF, realizar o cadastro com nome e e-mail ou não se identificar
  * O combo poderá ser escolhido na seguinte sequência: Lanche, acompanhamento e bebida (todos opcionais)
  * Na etapa de seleção deverá ser exibido nome, descrição e preço de cada produto
* Pagamento
  * Opção de pagamento integrada para MVP, QRCode do Mercado Pago.
* Acompanhamento
  * Após pedido finalizado e pagamento confirmado, ele será enviado para preparo na cozinha
  * Monitor para o cliente acompanhar o progresso do pedido com as seguintes etapas: Recebido / Em preparação / Pronto / Finalizado
* Entrega
  * Quando o pedido estiver pronto, o sistema deverá notificar o cliente que ele está pronto para retirada
  * Quando o pedido for retirado, o status deverá ser atualizado para finalizado
* Gerenciar clientes
  * CRUD clientes para campanhas promocionais
* Gerenciar produtos e categorias
  * Categorias necessárias: Lanche, Acompanhamento, Bebida e Sobremesa
* Acompanhamento de pedidos
  * Acompanhar os pedidos em andamento (Estabelecimento) e o tempo de espera

***
## Requisitos técnicos do tech challenge fase 3

1. Implementar um API Gateway e um function serverless para autenticar o cliente com base no CPF:
    * Integrar ao sistema de autenticação para identificar o cliente.

2. Implementar as melhores práticas de CI/CD para a aplicação, segregando os códigos em repositórios, por exemplo:
   * repositório para o Lambda.
   * repositório para sua infra Kubernetes com Terraform.
   * repositório para sua infra banco de dados gerenciaveis com Terraform.
   * repositório para sua aplicação que é executada no Kubernetes.

3. Os repositórios devem fazer deploy automatizado na conta da nuvem utilizando actions. As branchs main/master devem ser protegidas não permitindo commits direto. Sempre utilize pull request.

4. Melhorar a estrutura do banco de dados escolhido, documentar seguindo os padrões de modelagem de dados e justificar a escolha do banco de dados.

5. Você tem a liberdade para escolher qual a infra de nuvem desejar, mas terá de utilizar os serviços ser- verless: functions (AWS Lamba, Azure functions ou Google Functions, por exemplo), banco de dados ge- renciáveis (AWS RDS, Banco de Dados do Azure ou Cloud SQL no GCP, por exemplo), sistema de autenti- cação (AWS Cognito, Microsoft AD ou Google Identity platform no GCP, por exemplo).
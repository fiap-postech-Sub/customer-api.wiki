# Introdução

***

## Descritivo do problema que o projeto se propõe a resolver
Sistema de controle de pedidos em uma lanchonete de bairro, garantindo que o atendimento aos clientes seja eficiente, com as seguintes funcionalidades:

* O sistema deverá ser de autoatendimento, permitindo ao cliente selecionar itens, finalizar o pedido e realizar pagamento sem precisar interagir com um atendente.
* Pedido
> Identificação: O cliente pode optar por se identificar via CPF, realizar o cadastro com nome e e-mail ou não se identificar
> O combo poderá ser escolhido na seguinte sequência: Lanche, acompanhamento e bebida (todos opcionais)
> Na etapa de seleção deverá ser exibido nome, descrição e preço de cada produto
* Pagamento
> Opção de pagamento integrada para MVP, QRCode do Mercado Pago.
* Acompanhamento
> Após pedido finalizado e pagamento confirmado, ele será enviado para preparo na cozinha
> Monitor para o cliente acompanhar o progresso do pedido com as seguintes etapas: Recebido / Em preparação / Pronto / Finalizado
* Entrega
> Quando o pedido estiver pronto, o sistema deverá notificar o cliente que ele está pronto para retirada
> Quando o pedido for retirado, o status deverá ser atualizado para finalizado
* Gerenciar clientes
> CRUD clientes para campanhas promocionais
* Gerenciar produtos e categorias
> Categorias necessárias: Lanche, Acompanhamento, Bebida e Sobremesa
* Acompanhamento de pedidos
> Acompanhar os pedidos em andamento (Estabelecimento) e o tempo de espera
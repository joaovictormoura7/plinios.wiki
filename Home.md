```mermaid
graph TD;
    A[Aluno] --> |Consultar Cardápio| A1[Ver Refeições]
    A --> |Consultar Cardápio| A2[Ver Preços]
    A --> |Consultar Cardápio| A3[Consultar Disponibilidade]
    
    A --> |Fazer Pedido| A4[Selecionar Refeição]
    A --> |Fazer Pedido| A5[Confirmar e Pagar]
    A --> |Fazer Pedido| A6[Gerar QR Code]
    
    A --> |Acompanhar Pedido| A7[Ver Status do Preparo]
    A --> |Acompanhar Pedido| A8[Receber Notificações]
    
    A --> |Retirar Pedido| A9[Apresentar QR Code]
    
    P[Funcionário] --> |Gerenciar Cardápio| P1[Adicionar/Editar Pratos]
    P --> |Gerenciar Cardápio| P2[Atualizar Preços/Disponibilidade]
    
    P --> |Consultar Pedidos| P3[Ver Pedidos Pendentes]
    P --> |Consultar Pedidos| P4[Alterar Status para "Pronto"]
    P --> |Consultar Pedidos| P5[Enviar Notificação para Aluno]
    
    P --> |Entregar Pedido| P6[Confirmar Retirada via QR Code]
    P --> |Entregar Pedido| P7[Marcar Pedido como Entregue]
    
    A9 --> P6
    P5 --> A8

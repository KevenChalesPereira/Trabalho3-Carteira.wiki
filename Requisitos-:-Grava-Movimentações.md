## Requisitos Funcionais
### Autenticação do Usuário

O sistema deve permitir que apenas usuários autenticados registrem movimentações financeiras.
### Formulário de Movimentação

O sistema deve fornecer um formulário onde o usuário pode inserir os detalhes da movimentação financeira.
O formulário deve incluir campos para:
Tipo de movimentação (Entrada ou Saída)
Valor
Data
Descrição ou categoria (opcional)
### Validação dos Dados

O sistema deve validar que todos os campos obrigatórios estão preenchidos.
O sistema deve garantir que o valor inserido seja um número positivo.
### Registro da Movimentação

O sistema deve permitir que o usuário confirme a inserção da movimentação financeira.
O sistema deve registrar a movimentação no banco de dados.
### Atualização do Saldo

O sistema deve atualizar o saldo da carteira do usuário com base na movimentação inserida.
### Confirmação de Sucesso

O sistema deve exibir uma mensagem de confirmação de sucesso após o registro da movimentação.
### Histórico de Movimentações

O sistema deve manter um histórico das movimentações financeiras registradas pelo usuário.
O sistema deve permitir que o usuário visualize e filtre o histórico de movimentações.
## Requisitos Não Funcionais
### Segurança

O sistema deve garantir a segurança dos dados financeiros dos usuários.
O sistema deve utilizar protocolos de segurança para a autenticação e a transferência de dados.
### Usabilidade

O sistema deve ser intuitivo e fácil de usar, permitindo que os usuários registrem movimentações de forma rápida e eficiente.
### Disponibilidade

O sistema deve estar disponível para uso pelos usuários a qualquer momento, com mínimas interrupções.
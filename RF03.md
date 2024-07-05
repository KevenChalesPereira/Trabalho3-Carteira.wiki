| RF03                                               |  Tela Principal                                            |
|----------------------------------------------------|------------------------------------------------------------|
| **Descrição**                                      | Tela que exibe as informações de movimentações, data atual, saldo do dia e saldo total.                             |
| **Entradas**                                       | Data com tipo DateTime, que pode ser fornecida pelo usuário ou sistema.  |
| **Origem**                                         | Após a inserção da senha o programa exibirá esta tela. |
| **Saída**                                          | Um DataGridView com as informações de movimentações, uma String em um label com o Saldo do dia, e um com o Saldo Total.. |
| **Destino**                                        |     |
| **Ação**                                           | O formulário é iniciado após a inserção correta da senha, o programa atualizará o DataGridView (tabela) de acordo com a data atual e sempre que o usuário alterar a data no programa. |
| **Pré-condição**                                   | Senha digitada corretamente.                                |
| **Pós-condição**                                   | Nenhuma |
| **Efeitos colaterais**                             | Nenhum. |
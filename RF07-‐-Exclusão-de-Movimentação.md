| RF03                                               | Exclusão de Movimentação                                   |
|----------------------------------------------------|------------------------------------------------------------|
| **Descrição**                                      |Permite ao usuário excluir uma movimentação financeira existente.                                              |
| **Origem**                                         | Usuário|
| **Entradas**                                       | Identificador da movimentação|
| **Saída**                                          |Confirmação da exclusão da movimentação |
| **Destino**                                        | Banco de Dados    |
| **Ação**                                           |Remover a movimentação do banco de dados|
| **Pré-condição**                                   | O usuário deve estar logado no sistema e deve existir uma movimentação a ser excluída |
| **Pós-condição**                                   | A movimentação está removida do sistema |
| **Efeitos colaterais**                             |O saldo da carteira pode ser recalculado após a remoção da movimentação|




![Excluir Movimentações](https://github.com/user-attachments/assets/7e15835e-4b53-45af-8721-7a06981f67fa)

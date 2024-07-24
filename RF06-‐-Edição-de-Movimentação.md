| RF06                                              | Edição e Movimentações                                   |
|----------------------------------------------------|------------------------------------------------------------|
| **Descrição**                                      |  Permite ao usuário editar uma movimentação financeira existente.                                            |
| **Origem**                                         |  Usuário|
| **Entradas**                                       |Identificador da movimentação, novos detalhes da movimentação (tipo, categoria, valor, data, descrição) |
| **Saída**                                          | Confirmação da atualização da movimentação|
| **Destino**                                        | Banco de Dados   |
| **Ação**                                           |Atualizar os detalhes da movimentação no banco de dados|
| **Pré-condição**                                   |O usuário deve estar logado no sistema e deve existir uma movimentação a ser editada  |
| **Pós-condição**                                   | A movimentação está atualizada no sistema |
| **Efeitos colaterais**                             |O saldo da carteira pode ser recalculado se o valor ou o tipo da movimentação for alterado|



![Editar Movimentações](https://github.com/user-attachments/assets/7da0eb73-23d6-44ad-ad06-016b75828a75)

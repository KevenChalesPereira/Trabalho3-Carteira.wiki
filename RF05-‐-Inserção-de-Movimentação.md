| RF05                                               |  Inserção de Movimentação                                   |
|----------------------------------------------------|------------------------------------------------------------|
| **Descrição**                                      |  Permite ao usuário inserir uma nova movimentação financeira como saque ou depósito.                                            |
| **Origem**                                         | Usuário |
| **Entradas**                                       | Tipo de movimentação (saque ou depósito), categoria, valor, data, descrição|
| **Saída**                                          | Confirmação da inserção da movimentação|
| **Destino**                                        | Banco de Dados    |
| **Ação**                                           |Inserir a nova movimentação no banco de dados|
| **Pré-condição**                                   | O usuário deve estar logado no sistema e deve existir pelo menos uma categoria cadastrada |
| **Pós-condição**                                   | A nova movimentação está registrada no sistema |
| **Efeitos colaterais**                             |O saldo da carteira pode ser atualizado dependendo do tipo de movimentação|


![Inserir Movimento](https://github.com/user-attachments/assets/43af16a2-96ab-4a6d-b7d4-6b91d3adca6b)

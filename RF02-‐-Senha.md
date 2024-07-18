| RF03                                               | Senha                                     |
|----------------------------------------------------|------------------------------------------------------------|
| **Descrição**                                      | Para que o usuário utiliza o sistema é necessário que ele acesse com uma senha definida por ele mesmo, a senha possui criptografia em SHA256 e fica armazenada no banco de dados em forma de string.                                               |
| **Origem**                                         | Na primeira vez que o usuário entrar no sistema ele fara a verificação se possui um usuário cadastro no banco de dados, caso não tenha aparecerá uma tela solicitando que o usuário informe seu nome, senha e a confirmação da senha. Após isso nas próximas vezes que ele acessar o sistema, será recebido por uma tela que pedirá apenas sua senha. |
| **Entradas**                                       | O usuário ira informar seu nome sua senha e a confirmação dela, nos acessos futuros será necessário apenas a senha.  |
| **Saída**                                          | Após o usuário criar o registro aparecerá uma messagebox informando que o registro foi concluído com sucesso, nos acessos futuros ele receberá uma messagebox informando que sua senha está correta. |
| **Destino**                                        | No primeiro acesso o usuário será levado até a tela de senha para realizar o acesso, nos acessos posteriores ele será levado até a tela principal do programa.    |
| **Ação**                                           | A senha confirma a autenticação do usuário ao acessar o sistema.|
| **Pré-condição**                                   | Nenhum.   |
| **Pós-condição**                                   | Nenhuma. |
| **Efeitos colaterais**                             | Nenhum. |
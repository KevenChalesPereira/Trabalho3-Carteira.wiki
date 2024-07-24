# Banco de dados 'DBCarteira'
 Os dados que o usuário informa são armazenados em um banco de dados, denominado como 'DBCarteira', que possui três tabelas, 'Carteira', 'Categorias' e 'Movimentacoes'.

## Tabela 'Carteira' 
 A tabela 'Carteira' é responsável por armazenar os dados do usuário como nome e senha,possuindo os campos 'Nome' e 'Senha' os dois campos são do tipo nvarchar.

## Tabela 'Categorias' 
 A tabela 'Categorias' é reponsável por armazenar as categorias criadas pelo usuário para utilizar nas movimentações, a tabela possui os campos 'ID' do tipo int, e 'Nome' do tipo nvarchar.

## Tabela 'Movimentacoes'
A tabela 'Movimentacoes' é responsável por armazenar as movimentações registradas pelo usuário, essa tabela possui os campos 'ID' do tipo int, 'Data' do tipo datetime, 'Tipo' do tipo smallint, 'Valor' do tipo float, 'Categoria' do tipo int e 'Descricao' do tipo nvarchar.  
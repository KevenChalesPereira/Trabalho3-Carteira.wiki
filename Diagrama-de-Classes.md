```mermaid
classDiagram
note for Trabalho3-carteira "Os atributos presentes nas classes são propriedades do C#"
namespace Trabalho3-carteira{
    class Program{
        +Main() : void
    }
    class DataContext{
        +Carteira : DbSet <Carteira>
        +Categorias : DbSet <Categorias>
        +Movimentacoes : DbSet <Movimentacoes>
        #OnConfiguring(DbContextOptionsBuilder optionsBuilder) : void
    }
    class Carteira{
        +Nome : String
        +Senha : String
    }
    class Categorias{
        +Id : int
        +Nome : String
    }
       class Movimentacoes {
        +Id : int
        +Data : DateTime
        + Tipo : short
        + Valor : double
        + Categoria : short
        + Descricao : string
        + Nome_Tipo : string
        + Nome_Categoria : string
        +Editar(int id, DateTime data, short tipo, short cat, double v, string desc) : void
    }
    class CarteiraController{
        +versenha() : List<Carteira>
        +salvar(Carteira carteirauser) : void
    }
    class CategoriaController{
        +buscaCat() : List<Categorias>
    }

    class MovimentacoesController{
        +Mostra_Movimentacoes(DateTime data) : List<Movimentacoes>
        +Mostra_Saldo_Dia(DateTime data ) : double
        +Mostra_Saldo_Total() : double
    }

       class TelaCadastraCategoria{
        +TelaCadastraCategoria() 
        -TelaCadastraCategoria_Load(object sender, EventArgs e) : void
        -lblCadastro_Click(object sender, EventArgs e) : void
    }
     class TelaEditar{
        -edicao : Movimentacoes
        +TelaEditar(mov: Movimentacoes)
        -TelaEditar_Load(object sender, EventArgs e) : void
        -btnSalvar_Click(object sender, EventArgs e) : void
    }

      class TelaEditaSenha{
        +TelaEditaSenha()
        -button1_Click(object sender, EventArgs e) : void
        -button2_Click(object sender, EventArgs e) : void
        -button3_Click(object sender, EventArgs e) : void
        -button4_Click(object sender, EventArgs e) : void
        -button5_Click(object sender, EventArgs e) : void
        -ComputeSha256Hash(rawData: string?) : string
        -conf(sen: string?, con: string?) : int
    }
      class TelaInicial{
        +TelaInicial()
        -TelaInicial_Load(object sender, EventArgs e) : void
        -button3_Click(object sender, EventArgs e) : void
        -button2_Click(object sender, EventArgs e) : void
        -button1_Click(object sender, EventArgs e) : void
    }
      class TelaMovimentacao{
        +TelaMovimentacao()
        -TelaMovimentacao_Load(object sender, EventArgs e) : void
        -bntDeposito_Click(object sender, EventArgs e) : void
        -bntCadastraCategoria_Click(object sender, EventArgs e) : void
        -bntRetirada_Click(object sender, EventArgs e) : void
    }
    class TelaPrincipal{
        +TelaPrincipal()
        -TelaPrincipal_Load(object sender, EventArgs e) : void
        -dataGridView1_CellContentClick(object sender, DataGridViewCellEventArgs e) : void
        -dtpData_ValueChanged(object sender, EventArgs e) : void
        -datagMovimentacoes_CellClick(object sender, DataGridViewCellEventArgs e) : void
        -btnEditar_Click(object sender, EventArgs e) : void
        -button1_Click(object sender, EventArgs e) : void
        +atualiza_dtg() : void
        -alterarSenhaToolStripMenuItem_Click(object sender, EventArgs e) : void
        -button2_Click(object sender, EventArgs e) : void
        -TelaPrincipal_FormClosing(object sender, FormClosingEventArgs e) : void
    }
  
    class TelaSenha{
        +TelaSenha()
        -button2_Click(object sender, EventArgs e) : void
        -button1_Click(object sender, EventArgs e) : void
        -ComputeSha256Hash(rawData: string) : string
        -conf(sen: string, con: string) : int
    }
}
Program --> TelaInicial
Program --> TelaSenha
    DataContext --> Carteira
    DataContext --> Categorias
    DataContext --> Movimentacoes

    CarteiraController --> Carteira
    CarteiraController <--> DataContext
    CategoriaController --> Categorias
    CategoriaController <-- DataContext
    MovimentacoesController --> Movimentacoes
    MovimentacoesController <-- DataContext

    TelaCadastraCategoria --> CategoriaController
    TelaEditar --> MovimentacoesController
    TelaEditaSenha --> CarteiraController
    TelaInicial --> CarteiraController
    TelaMovimentacao --> MovimentacoesController
    TelaPrincipal --> MovimentacoesController
    TelaPrincipal --> CarteiraController
    TelaSenha --> CarteiraController
```

# Pacotes
 Trabalho3-carteira : namespace do projeto, agrupa todas classes existentes.
# Classes 

## Program 
Classe padrão e principal, a classe responsável por iniciar a aplicação.

### Métodos 
- `main() :: void`
  - **Descrição**: método que inicializa o sistema.

## DataContext
Classe que interpreta os dados para a base de dados através do Entity FrameWork.

### Atributos
- `Carteira : DbSet<Carteira>`: atributo referente a tabela Carteira.
- `Categorias : DbSet<Categorias>`: atributo referente a tabela Categorias.
- `Movimentacoes : DbSet<Movimentacoes>`: atributo referente a tabela Movimentacoes.

### Métodos
- `OnConfiguring(DbContextOptionsBuilder optionsBuilder) :: void`
  - **Descrição**: Método responsável pela conexão com a base de dados.
  - **Entradas**: `optionsBuilder` do tipo `DbContextOptionsBuilder`.

## Carteira
Classe modelo da carteira.

### Atributos
- `Nome :: string`: atributo que nomeia uma carteira.
- `Senha :: string`: senha da carteira.

## Categorias 
Classe modelo das categorias.

### Atributos
- `Id :: int`: Id da categoria.
- `Nome :: string`: nome da categoria.

## Movimentacoes
Classe modelo das movimentações.

### Atributos
- `Id :: int`: Id da movimentação.
- `Data :: DateTime`: Data da movimentação.
- `Tipo :: short`: Código do tipo de movimentação.
- `Valor :: double`: valor da movimentação.
- `Categoria :: short`: Código da categoria da movimentação.
- `Descrição :: string`: Texto de descrição da movimentação.
- `Nome_Tipo :: string`: atributo que relaciona o código do tipo de movimentação com seu nome.
- `Nome_Categoria :: string`: atributo que relaciona o código da categoria com seu nome, através de uma busca na tabela de categorias.

### Métodos
- Esta classe não possui métodos.

## CarteiraController
Classe que interpola as modelos e interfaces, ela quem se comunica com o banco de dados utilizando a DataContext.

### Atributos
- Esta classe não possui atributos.

### Métodos
- `versenha() :: List<Carteira>`
  - **Descrição**: método que retorna uma lista da tabela com todas as carteiras do banco.
- `salvar(Carteira carteirauser) :: void`
  - **Descrição**: método que adiciona uma carteira na base de dados.
  - **Entradas**: `carteirauser` do tipo `Carteira`.
  - **Saídas**: nenhuma saída.

## CategoriaController
Classe que interpola as modelos e interfaces, ela quem se comunica com o banco de dados utilizando a DataContext.

### Atributos
- Esta classe não possui atributos.

### Métodos
- `buscaCat() :: List<Categorias>`
  - **Descrição**: método que retorna as categorias cadastradas no banco de dados.
  - **Entradas**: nenhuma.
  - **Saídas**: retorna uma lista do tipo `Categorias` com todas as categorias.

## MovimentacoesController
Classe que interpola as modelos e interfaces, ela quem se comunica com o banco de dados utilizando a DataContext.

### Atributos
- Esta classe não possui atributos.

### Métodos
- `Mostra_Movimentacoes(DateTime data) :: List<Movimentacoes>`
  - **Descrição**: método que retorna as movimentações de um dia específico.
  - **Entradas**: `data` com o tipo `DateTime`.
  - **Saídas**: lista do tipo `Movimentacoes` com movimentações que possuem a mesma data da entrada.
  
- `Mostra_Saldo_Dia(DateTime data) :: double`
  - **Descrição**: método que busca todas movimentações feitas no dia selecionado e exibe na tela.
  - **Entradas**: `data` com o tipo `DateTime`.
  - **Saídas**: `double`, com a soma do valor de todas movimentações feitas na data da entrada.
  
- `Mostra_Saldo_Total() :: double`
  - **Descrição**: método que calcula o valor de todas as movimentações feitas pelo usuário.
  - **Entradas**: nenhuma.
  - **Saídas**: retorna uma variável `double` com os valores somados e subtraídos de todas as movimentações do usuário.

## TelaCadastraCategoria
Classe responsável pela interface de usuário para cadastrar novas categorias.

### Atributos
- Esta classe não possui atributos.

### Métodos
- `TelaCadastraCategoria()`
  - **Descrição**: Construtor da classe. Inicializa a interface de usuário.

- `TelaCadastraCategoria_Load(object sender, EventArgs e) : void`
  - **Descrição**: Evento que é acionado quando a tela é carregada.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`
  - **Saídas**: Nenhuma

- `lblCadastro_Click(object sender, EventArgs e) : void`
  - **Descrição**: Evento que é acionado quando o usuário clica no botão de cadastro.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`
  - **Saídas**: Nenhuma


## TelaCadastraCategoria
Classe responsável pela interface de usuário para cadastrar novas categorias.

### Atributos
- Esta classe não possui atributos.

### Métodos
- `TelaCadastraCategoria()`
  - **Descrição**: Construtor da classe. Inicializa a interface de usuário.

- `TelaCadastraCategoria_Load(object sender, EventArgs e) : void`
  - **Descrição**: Evento que é acionado quando a tela é carregada.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`
  - **Saídas**: Nenhuma

- `lblCadastro_Click(object sender, EventArgs e) : void`
  - **Descrição**: Evento que é acionado quando o usuário clica no botão de cadastro.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`
  - **Saídas**: Nenhuma

## TelaEditar
Classe responsável pela interface de edição de movimentações.

### Atributos
- `edicao : Movimentacoes`: instância da classe `Movimentacoes` para edição.

### Métodos
- `TelaEditar(mov: Movimentacoes)`
  - **Descrição**: Construtor da classe que recebe uma movimentação para edição.
  - **Entradas**: `mov` do tipo `Movimentacoes`.
  - **Saídas**: Nenhuma.

- `TelaEditar_Load(object sender, EventArgs e) : void`
  - **Descrição**: Evento acionado quando a tela de edição é carregada.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

- `btnSalvar_Click(object sender, EventArgs e) : void`
  - **Descrição**: Evento acionado quando o botão de salvar é clicado.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

## TelaEditaSenha
Classe responsável pela interface de edição de senha.

### Métodos
- `TelaEditaSenha()`
  - **Descrição**: Construtor da classe. Inicializa a interface de usuário.

- `button1_Click(object sender, EventArgs e) : void`
- `button2_Click(object sender, EventArgs e) : void`
- `button3_Click(object sender, EventArgs e) : void`
- `button4_Click(object sender, EventArgs e) : void`
- `button5_Click(object sender, EventArgs e) : void`
  - **Descrição**: Eventos acionados pelos respectivos botões.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

- `ComputeSha256Hash(rawData: string?) : string`
  - **Descrição**: Método que calcula o hash SHA-256 de uma string.
  - **Entradas**: `rawData` do tipo `string?`.
  - **Saídas**: `string`.

- `conf(sen: string?, con: string?) : int`
  - **Descrição**: Método que valida a confirmação de senha.
  - **Entradas**: `sen` do tipo `string?`, `con` do tipo `string?`.
  - **Saídas**: `int`.

## TelaInicial
Classe responsável pela interface inicial da aplicação.

### Métodos
- `TelaInicial()`
  - **Descrição**: Construtor da classe. Inicializa a interface de usuário.

- `TelaInicial_Load(object sender, EventArgs e) : void`
  - **Descrição**: Evento acionado quando a tela inicial é carregada.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

- `button1_Click(object sender, EventArgs e) : void`
- `button2_Click(object sender, EventArgs e) : void`
- `button3_Click(object sender, EventArgs e) : void`
  - **Descrição**: Eventos acionados pelos respectivos botões.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

## TelaMovimentacao
Classe responsável pela interface de movimentações financeiras.

### Métodos
- `TelaMovimentacao()`
  - **Descrição**: Construtor da classe. Inicializa a interface de usuário.

- `TelaMovimentacao_Load(object sender, EventArgs e) : void`
  - **Descrição**: Evento acionado quando a tela de movimentação é carregada.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

- `bntDeposito_Click(object sender, EventArgs e) : void`
- `bntCadastraCategoria_Click(object sender, EventArgs e) : void`
- `bntRetirada_Click(object sender, EventArgs e) : void`
  - **Descrição**: Eventos acionados pelos respectivos botões.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

## TelaPrincipal
Classe responsável pela interface principal da aplicação.

### Métodos
- `TelaPrincipal()`
  - **Descrição**: Construtor da classe. Inicializa a interface de usuário.

- `TelaPrincipal_Load(object sender, EventArgs e) : void`
  - **Descrição**: Evento acionado quando a tela principal é carregada.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

- `dataGridView1_CellContentClick(object sender, DataGridViewCellEventArgs e) : void`
- `dtpData_ValueChanged(object sender, EventArgs e) : void`
- `datagMovimentacoes_CellClick(object sender, DataGridViewCellEventArgs e) : void`
- `btnEditar_Click(object sender, EventArgs e) : void`
- `button1_Click(object sender, EventArgs e) : void`
- `alterarSenhaToolStripMenuItem_Click(object sender, EventArgs e) : void`
- `button2_Click(object sender, EventArgs e) : void`
  - **Descrição**: Eventos acionados pelos respectivos componentes.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `EventArgs`.
  - **Saídas**: Nenhuma.

- `atualiza_dtg() : void`
  - **Descrição**: Método que atualiza o DataGridView.
  - **Entradas**: Nenhuma.
  - **Saídas**: Nenhuma.

- `TelaPrincipal_FormClosing(object sender, FormClosingEventArgs e) : void`
  - **Descrição**: Evento acionado quando a tela principal está sendo fechada.
  - **Entradas**: `sender` do tipo `object`, `e` do tipo `FormClosingEventArgs`.
  - **Saídas**: Nenhuma.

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
 - main() :: void<br>
método que inicializa o sistema.
````mermaid
classDiagram

    class DataContext{
        +Carteira : DbSet <Carteira>
        +Categorias : DbSet <Categorias>
        +Movimentacoes : DbSet <Movimentacoes>
        #OnConfiguring(DbContextOptionsBuilder optionsBuilder)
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
````
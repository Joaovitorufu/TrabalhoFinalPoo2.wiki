# Relatório Trabalho Final POO2
## Introdução
Nosso sistema é baseado na simulação de um estacionamento e mostra as vagas ocupadas com seus respectivos veículos e vagas onde não estão estacionados nenhum veículo.

Ao adentrar no estacionamento será gerado para o cliente um cupom onde consta os dados do veículo e data e hora que ele entrou no local.

Para os carros que iram passar um período indeterminado no estacionamento, o pagamento será no seguinte formato:
* Carro que está estacionado com menos de 1h (uma hora) ou até 1h (uma hora) pagarão uma taxa fixa estabelecida pelo estacionamento;
* Carros que estão estacionados além de 1h (uma hora), pagará um adicional para cada hora a mais que ficar estacionado.

Optamos por realizar este sistema para nós aprofundarmos no funcionamento de um estacionamento e nós desafiarmos a pôr em pratica algumas das funcionalidades básicas do estacionamento.


## Padrões de Projeto
Ao executar o trabalho resolvemos implementar os padrões Criacionais e Comportamentais, que estão listados a seguir.

### Singleton
Ao utilizar o Singleton fazemos com que a classe estacionamento possua no máximo uma instância, com isso solucionamos o problema foco do Singleton que no caso é utilizar a mesma instância para que estacionamento seja registrado no mesmo arquivo.

`public class EstacionamentoSingleton {
    private static Estacionamento estacionamento;
    public static Estacionamento getInstance(){
            if(estacionamento == null){
                estacionamento = new Estacionamento();
            }
            return estacionamento;
    }`

### Strategy
Seguindo o padrão Strategy ao parametrizar os algoritmos usados pela classe Pagamentos, tornamos uma classe "aberta" a novos algoritmos, logo tornamos o algoritmo fácil para quando houver a necessidade de alterar a forma de pagamento e possibilitando que todas as formas de pagamento estejam disponível para ele.

`public interface PagamentoStrategy {
    public void pagar(double total);
}`

### Observer
O padrão Observer defende que o estado de um sujeito pode mudar, logo seus observadores têm que ser notificados. Ele é implementado com a interface Observer atravez do método update, na aplicação as classes EmpresaCaminhao e Gerente são observadores.

Ao estacionar um veículo no estacionamento, o método update é chamado fazendo validações para notificá-los. A empresaCaminhão é notificada se ainda há vagas para veículos de grande porte ou se não há mais nenhuma vaga disponível. O Gerente é notificado quando não há mais nenhuma vaga disponível no estacionamento, independentemente de seu Id. 

A classe Estacionamento implementa a interface Sujeito, que contém os respectivos métodos para notificar os observadores: addObserver, removeObserver, notifyObserver.

`@Override
    public void notifyObserver() {
        for(Observer o : observers){
            o.update(vagasDisponiveis);
        }
    }`

### Template
O padrão de projeto Template visa criar uma estrutura básica de um algoritmo de forma que suas subclasses possas implementar novas funcionalidades customizadas com suas necessidades. 
No nosso projeto, criamos a classe PessoaTemplate que possui as subclasses PessoaFisica e PessoaJuridica que utilizam a estrutura básica comum, mas implementam novas funcionalidades.

`public class PessoaFisica extends PessoaTemplate{
    private String dataNasc;
    private String sexo;
    private String cpf;

    public PessoaFisica(String nome, String dataNasc, String sexo, String cpf) {
        super(nome);
        this.dataNasc = dataNasc;
        this.sexo = sexo;
        this.cpf = cpf;
    }
}` 

### Visitor
Pelo padrão Visitor vimos que realizar operações com uma classe é possível através da seguinte forma, mantemos a sua classe Veículo e suas subclasses fechados para alterações, entretanto aberto para extensões que serão as operações que queremos realizar com veículos como o print que reproduzimos.

`public interface Visitor {
    void visit (Carro c);
    void visit (GrandePorte g);
    void visit (Motocicleta m);
}`


## Princípios de Projeto

São as propriedades de "bons projetos" de software.
Resolvemos destacar aqui 3 deles, o da Responsabilidade Única, Inversão de Dependências e Aberto/Fechado.

### Responsabilidade Única
O princípio da Responsabilidade Única defende que que uma classe deve possuir uma, e apenas uma, responsabilidade. No sistema temos os metodos de Estacionamento.

`public class PagamentoDinheiro implements PagamentoStrategy{
    @Override
    public void pagar(double total) {
        System.out.println("Lógica para pagar com dinheiro");
    }
}`

Observação: Ele segue a propriedade de Coesão.

### Inversão de Dependências
O Princípio Inversão de Dependência é também chamado de Prefira Interfaces a Classes, defende a criação de dependências à uma abstração e não a classes concretas. No nosso sistema, a classe abstrata PessoaTemplate é uma abstração geral das classes PessoaFisica e PessoaJuridica, que são classes concretas

`public abstract class PessoaTemplate {
    private String nome;
    public PessoaTemplate(String nome) {
        this.nome = nome;
    }
    public String getNome() {
        return nome;
    }
    public void setNome(String nome) {
        this.nome = nome;
    }
}`

Observação: Ele segue a propriedade de Acoplamento.

### Aberto/Fechado
O Princípio Aberto/Fechado defende que uma classe deve estar fechada para modificações, mas aberta para extensões. Ao pegarmos o exemplo do Padrão de projeto Visitor já notamos que o princípio se destaca com uma extensão que é a classe Print.

`public class PrintVIsitor implements Visitor{
    @Override
    public void visit(Carro c) {
        System.out.println(("Dados do carro"));
        //coloca aqui os dados que quer printar
    }
    @Override
    public void visit(GrandePorte g) {
        System.out.println("Dados do Veiculo de grande porte");
        //coloca aqui os dados que quer printar
        g.getQtdLugares();
    }
    @Override
    public void visit(Motocicleta m) {
        System.out.println("Dados da motocicleta");
        //coloca aqui os dados que quer printar
    }
}`

Observação: Ele segue a propriedade de Extensibilidade.


## Conclusão
Concluímos que através dos princípios de projeto e padrões de projeto na organização do código, torna-o mais legível e mais fácil de ser compartilhado com outras pessoas. Isso é fundamental para o desenvolvimento de software eficaz e colaborativo. Além disso, ao unir todas as aplicações e funcionalidades, é possível proporcionar soluções excelentes e maximizar o aproveitamento do código. Isso demonstra um compromisso com a eficiência e a qualidade no desenvolvimento de software, o que é essencial para o sucesso de projetos de programação. Portanto, a aplicação desses princípios e padrões é uma prática valiosa que pode levar a resultados mais eficazes e colaborativos no mundo do desenvolvimento de software.

Dentre as dificuldades encontradas ao longo do processo de desenvolvimento foi a combinação de todos os padrões ao longo do processo e ajustar todos eles respeitando os principios de projetos.


## Autores
1. Matheus de Camargo Martins - 11911BSI233
2. João Pedro Silva Mendes - 11911BSI230
3. João Vitor Ferreira Eugênio - 11821BSI209
4. Izabela Pereira Maestri - 12021BSI239
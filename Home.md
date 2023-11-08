# Relatório Trabalho Final POO2
## Introdução
Nosso sistema é baseado na simulação de um estacionamento e mostra as vagas ocupadas com seus respectivos veículos e vagas onde não estão estacionados nenhum veículo.

Ao adentrar no estacionamento será gerado para o cliente um cupom onde consta os dados do veículo e data e hora que ele entrou no local.

Para os carros que iram passar um periodo indeterminado no estacionamento, o pagamento será no seguinte formato:
* Carro que esta estacionado com menos de 1h (uma hora) ou até 1h (uma hora) pagarão uma taxa fixa estabelecida pelo estacionamento;
* Carros que estão estacionados alem de 1h (uma hora), pagara um adicional para cada hora a mais que ficar estacionado.

Optamos por realizar este sistema para nós aprofundarmos no funcionamento de um estacionamento e nós desafiarmos a por em pratica algumas das funcionalidades basicas do estacionamento.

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
Seguindo o padrão Strategy ao parametrizar os algoritmos usados pela classe Pagamentos, tornamos uma classe "aberta" a novos algoritmos, logo tornamos o algoritmo facil para quando houver a necessidade de alterar a forma de pagamento e também possibilitanndo que todas as formas de pagamento estejam disponivel para ele.

`public interface PagamentoStrategy {
    public void pagar(double total);
}`


### Observer
-Tornar a classe de dados(modelo) independente de classes de visão (ou de interface com usuario)
-tornar flexivel a adição de um novo tipo de "termometro no sistema
-implementa uma relação do tipo um-para- muitos entre o sujeito e os observadores
- quando o estado de um sujeito muda, seus observadores são notificados
- mas o sujeito não conhece o tipo concfreto de seus observadores

   
### Template
- passos de calculos são semelhates para duas classes
-mas ainda existe detalhes diferentes
- na classe pai definimos o template para calculo de salarios por exemplo 
- e deixamos abertos para a subclasses os refinamentos dos outros passos 


### Visitor
Pelo padrão Visitor vimos que realizar operações com uma classe é possivel atraves da seguinte forma, mantemos a sua classe Veiculo e suas subclasses fechados para alterações, entretanto aberto para extensões que serão as operações que queremos realizar com veículos como o print que reproduzimos.

`public interface Visitor {
    void visit (Carro c);
    void visit (GrandePorte g);
    void visit (Motocicleta m);
}`


## Princípios de Projeto
### Aberto/Fechado
O Principio Aberto/Fechado defende que uma classe deve estar fechadas para modificações, mas aberta para extensões. Ao pergarmos o exemplo do Padrão de projeto Visitor já notamos que o principio se destaca com uma extensão que é a classe Print.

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


## Conclusão
## Autores
1. Matheus de Camargo Martins - 11911BSI233
2. João Pedro Silva Mendes - 11911BSI230
3. João Vitor Ferreira Eugênio - 11821BSI209
4. Izabela Pereira Maestri - 12021BSI239

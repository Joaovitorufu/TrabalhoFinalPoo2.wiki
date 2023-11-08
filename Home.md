# Relatório Trabalho Final POO2
## Introdução
Nosso sistema é baseado na simulação de um estacionamento e mostra as vagas ocupadas com seus respectivos veículos e vagas onde não estão estacionados nenhum veículo.

Ao adentrar no estacionamento será gerado para o cliente um cupom onde consta os dados do veículo e data e hora que ele entrou no local.

Para os carros que iram passar um periodo indeterminado no estacionamento, o pagamento será no seguinte formato:
* Carro que esta estacionado com menos de 1h (uma hora) ou até 1h (uma hora) pagarão uma taxa fixa estabelecida pelo estacionamento;
* Carros que estão estacionados alem de 1h (uma hora), pagara um adicional para cada hora a mais que ficar estacionado.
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
   
### Visitor

### Observer

### Template

## Princípios de Projeto
## Conclusão
## Autores
1. Matheus de Camargo Martins - 11911BSI233
2. João Pedro Silva Mendes - 11911BSI230
3. João Vitor Ferreira Eugênio - 11821BSI209
4. Izabela Pereira Maestri - 12021BSI239

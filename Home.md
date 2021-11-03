# Grupo 5: Planejamento

## Sprint 1

### Alunos

- **Desenvolvedor**: Lucas de Almeida Bandeira Macedo - 190047089
- **Scrum Master**: João Pedro Felix de Almeida - 190015292
- **Product Owner**: João Víctor Siqueira de Araujo - 190031026
- **Desenvolvedor**: Alexsander Correa de Oliveira - 190023562

### Issues

O grupo ficou responsável pelas issues "#130 Redirecionar usuários diretamente para o BackOffice" e "#133 Refatorar Show e Index das salas".

A issue #130 é relativamente fácil, basta que o usuário recém logado seja direcionado ao backoffice, portanto, consideramos sua dificuldade como 1 ponto. A issue 133, por outro lado, recebeu 3 pontos de dificuldade, pois ela requer a implementação do histórico de todos os agendamentos feitos, e uma lista de todos os agendamentos em vigor.

A fim de melhorar a experiência geral do usuário, também serão adicionados ícones nos campos "aluguel", "editar", "deletar", bem como uma refatoração no HMTL/CSS da página, para que as informações sejam exibidas de maneira mais otimizada.

### Regras de negócio

- Todos os ícones devem ser gratuitos, quer seja necessário creditar o autor ou não
- Na medida do possível, utilizar os mesmos estilos CSS já presentes na versão atual de modo a manter a identidade visual do produto.
- Todas as datas e horários levarão em conta o horário oficial de Brasília.
- Todo usuário não logado não deve ir para o backoffice, mas sim para a index.

### Política de branching adotada

Fork no repositório original com a utilização de branches per feature, ou seja, uma branch para cada uma das funcionalidades.

Todas elas serão mescladas na branch develop.

### Pair Programming

Para o desenvolvimento, utilizaremos a metodologia de programação em pares, que consiste basicamente na divisão da equipe de desenvolvimento em pares compostos por um observador e um motorista. Um grupo, composto por João Victor e Alexsander, ficará responsável pela issue 130, enquanto o grupo composto por Lucas e João Pedro, ficará responsável pela issue 133. Caso grupo um termine mais rápido que o outro, existe a possibilidade (indicada no .feature) de paralelizar a solução da issue 133, dividindo-a ainda mais.

## Sprint 2

- **Desenvolvedor**: João Pedro Felix de Almeida - 190015292
- **Scrum Master**: Lucas de Almeida Bandeira Macedo - 190047089
- **Product Owner**: Alexsander Correa de Oliveira - 190023562
- **Desenvolvedor**: João Víctor Siqueira de Araujo - 190031026

A organização em duplas continuou durante esta sprint, e cada dupla implementou as funcionalidades os testes (cucumber e rspec) referentes aos cenários e as histórias de usuários que ficaram responsáveis, na sprint passada.

Porém, em momentos, tivemos que modificar as organização das duplas, para explorar os pontos fortes de cada integrante do grupo.

## Sprint 3

- **Product Owner**: João Pedro Felix de Almeida - 190015292
- **Scrum Master**: Lucas de Almeida Bandeira Macedo - 190047089
- **Desenvolvedor**: Alexsander Correa de Oliveira - 190023562
- **Desenvolvedor**: João Víctor Siqueira de Araujo - 190031026

A organização, nessa sprint, não foi mais em duplas. Achamos mais prudente revisar o código em equipe (todos os 4), para analisarmos os códigos uns dos outros de maneira menos enviesada possível. Isso realmente se mostrou eficiente, pois os comentários feitos para as gems foram muito mais claros se tivessem sido feitos individualmente pelos autores do código.

### Saikuro

A gem Saikuro foi utilizada tanto no arquivo home_controller.rb quanto no arquivo rooms_controller.rb para medir a complexidade ciclomática dos métodos implementados index e show nesses dois arquivos. O método index ficou com complexidade 2 enquanto o método show ficou em 4. Após a refatoração do método do show, a complexidade ciclomática desse método decaiu para 2. Isso se deve pelo fato de que o método show foi separado em dois, o show e o método privado select_appointments com complexidade ciclomática 2 também.

![Saikuro para home controller](https://i.imgur.com/gTw96sW.png)

![Saikuro para rooms controller](https://i.imgur.com/9KpUeKJ.png)

### RDoc

Foram feitos comentários no padrão RDoc para os arquivos do controle da landing page e do controle das salas, no caso foram adicionados comentários sobre a classe HomeController e o método index, e também para a classe RoomsController e os métodos show e select_appointments, esse último sendo um método privado. O RDoc é uma ferramenta que lê esses comentários e gera uma documentação em HTML. 

![Rdoc para home controller](https://i.imgur.com/sqYjGBv.png)

![Rdoc para rooms controller](https://i.imgur.com/k5IShs7.png)

### RubyCritic

O programa em questão analisou os métodos criados. No caso da feature de redirecionamento para o Backoffice, o ABC Score já estava bom. Porém no caso da feature dos agendamentos das salas, foi necessário um pouco de refatoração para diminuir a complexidade dentro do método show. Desta forma, a parte que lidava com inicializar os agendamentos foi retirada da função em questão, e foi colocada em um método privado.

Aqui seguem as imagens demonstrando que para os métodos criados para as features, o rubycritic não tem nenhum tipo de comentário de erro.

![Análise completa para o controle da home](https://i.imgur.com/3o2x6I0.png)

Vale ressaltar que o único método no escopo do grupo era o "show", o resto da controller tem algumas falhas apontadas para o resto do código (vide Nota B), mas optamos por não refatorar o resto do arquivo para evitar conflitos com outros grupos que podem já estar fazendo isso.

![Não há warnings para o método privado "select appointments"](https://i.imgur.com/CPzFh27.png)

### Simplecov

Com o objetivo de medir o quanto do código desenvolvido ao longo do projeto está coberto por testes, foi utilizada a gema SimpleCov, que faz uso da biblioteca de cobertura já presente no Ruby, mas facilita a análise gerando relatórios em HTML bastante intuitivos.

No escopo da nossa issue, foram necessárias a implementação de dois métodos: index da classe HomeController e show da classe RoomsController e desde o início não tivemos problemas quanto a cobertura de testes. Contudo, após utilizarmos a ferramenta RubyCritic, a complexidade do método show foi acusada como alta, sendo indicada portanto a refatoração.

A análise antes e depois da refatoração dos métodos podem ser vistas abaixo. Note que o if que determinava o valor da variável @appointments no método show se transformou em um método privado.

![simplecov controle da rooms](https://i.imgur.com/Bovnohb.png)

![simplecov controle da home](https://i.imgur.com/6rrUVr9.png)

Vale notar que, uma vez que nossa implementação se limitava ao método show na classe RoomsController, o arquivo por si só foi acusado com uma cobertura bem inferior a recomendada. Isso se deve ao fato de esses outros métodos serem responsabilidade dos outros grupos envolvidos no trabalho, de modo que uma vez que todas as issues sejam unidas espera-se obter uma cobertura consideravelmente maior. Entretanto, no que tange ao desenvolvido pelo grupo, perceba que todas as linhas dos métodos estão realçadas em verde, cor que indica que a linha está coberta por casos de teste.

### Cucumber - Happy Path e Sad Path

O nosso grupo ficou responsável por implementar 2 features diferentes, cada uma com happy path e sad path. A seguir, será explicado o porquê de cada path ser o que é. Para a segunda feature (Agendamentos), existem 2 happy paths e 1 sad path.

#### Redirecionamento
                
* Happy path: "Ter acesso aos recursos do backoffice".
                   
Para demonstrar que a antiga página base (/index) não está sendo mais utilizada uma vez que o usuário (ou administrador) esteja logado e não pode ser acessada (pois o usuário deve ser redirecionado para o backoffice), fazemos uma simulação via cucumber/capybara em que a pessoa realiza o login e é redirecionada para o backoffice.
                
* Sad path: "Ter acesso aos recursos do backoffice".
                    
Para demonstar uma falha na hora de utilizar os recursos do backoffice, utilizamos a situação em que o usuário em questão não consiga entrar no site, por ter digitado credenciais de forma errada. Desta maneira, ele não consegue utilizar os recursos do backoffice.
             
#### Agendamentos:
                
* Happy path: "Ver agendamentos atuais de uma sala".
                    
Este é o caminho feliz da funcionalidade que serve para mostrar todos os agendamentos que ainda não chegaram. Para isso, testamos um caso em que existe uma sala já com um agendamento feito para daqui a 7 dias às 10:00 horas e um agendamento para daqui a 15 dias às 12:00 horas.
                
* Happy path: "Ver histórico de agendamentos de uma sala".
                    
Este é o caminho feliz da funcionalidade que serve para expor todos os agendamentos que já passaram. No mesmo molde do caminho feliz acima, testamos um caso em que uma sala tem dois agendamentos feito, porém, desta vez os agendamentos em questão foi realizado há 7 dias às 10:00 e há 6 dias às 12:00.
                
* Sad path: "Acessar as informações de uma sala".
                    
Este caminho triste funciona para as duas funcionalidades. Ele descreve uma situação em que o usuário tenta acessar os agendamentos da sala diretamente pela URL, porém, ele coloca a ID de uma sala que não existe.

### RSpec - Happy Path e Sad Path

#### HomeController - Redirecionamento

* Happy Path.

Foram realizados dois testes bem semelhantes: um em que o usuário está logado como administrador e outro como usuário comum.
Em ambos os casos, uma vez que o usuário tenha efetuado ao login, ele deve ser redirecionado para o backoffice e não mais para index, como aconteceria caso ele não estivesse logado.

* Sad Path.

O caminho feliz consiste basicamente em uma situação em que o usuário não esteja logado no sistema, nesse caso, ao tentar acessar a página index ele deve ser bem sucedido.

#### RoomsController - Agendamentos

* Happy Path.

Foram feitos testes para ver o conteúdo da tabela de agendamentos, para saber se o que foi retornado foi uma lista de históricos, ou uma lista de agendamentos futuros. Assim, foi feito um teste para testar o retorno dos agendamentos futuros, e outro para testar o retorno do histórico

* Sad Path.

Já para o Sad Path, o teste foi realizado para o caso de um usuário tentar acessar uma sala inexistente diretamente pela URL. Então, o comportamento esperado é um redirecionamento à index da Rooms.

### Antes e Depois

| Rooms_Controller (:show)           | Antes | Depois |
|------------------------------------|-------|--------|
| Nº de Warnings (RubyCritic)        | 8     | 0      |
| Nota (RubyCritic)                  | C     | B      |
| Abrangência dos Testes (simplecov) | 100%  | 100%   |
| Complexidade Ciclomática (saikuro) | 4, 0  | 2, 2   |
| Documentação Gerada (RDoc)         | 0     | 1      |

| Home_Controller (:show)            | Antes | Depois |
|------------------------------------|-------|--------|
| Nº de Warnings (RubyCritic)        | 1     | 0      |
| Nota (RubyCritic)                  | A     | A      |
| Abrangência dos Testes (simplecov) | 100%  | 100%   |
| Complexidade Ciclomática (saikuro) | 2     | 2      |
| Documentação Gerada (RDoc)         | 0     | 1      |
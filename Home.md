# Grupo 5: Planejamento

## O Grupo e seu escopo

### Alunos

- **Desenvolvedor**: Lucas de Almeida Bandeira Macedo - 190047089
- **Scrum Master**: João Pedro Feliz de Almeida - 190015292
- **Desenvolvedor**: João Víctor Siqueira de Araujo - 190031026
- **Product Owner**: Alexsander Correa de Oliveira - 190023562

### Issues

O grupo ficou responsável pelas issues "#130 Redirecionar usuários diretamente para o BackOffice" e "#133 Refatorar Show e Index das salas"


### Política de branching adotada

Fork no repositório original com a utilização de branchs per feature, ou seja, uma branch para cada uma das 4 funcionalidades.

Todas elas serão mescladas na branch develop.

# O Problema

Separamos as issues listadas acima em 4 problemas. Os três primeiros são referentes para a issue 133, enquanto o último se refere a issue 130:

## 1

### Histórias de usuário 

- Eu como usuário gostaria de poder clicar no nome da sala para conseguir ver seus detalhes como capacidade.
- Eu como proprietário do site gostaria de transformar os campos "editar", "aluguel" e "deletar" em ícones para tornar a plataforma mais amigável para os usuários.

Em outras palavras, os objetivos são: colocar o nome de cada sala como link e transformar os campos aluguel, editar e deletar em ícones

### Regras de negócio

Todos os ícones devem ser gratuitos, quer seja necessário creditar o autor ou não

### Caso tristes e felizes

- Caso Feliz: O link para o qual o usuário é redirecionado é de fato o link correto.
- Caso Triste: O link para o qual o usuário é redirecionado está quebrado, não existe ou é incorreto.

* Caso Feliz:  O ícone é intuitivo.
* Caso Triste: O ícone é ambíguo, não intuitivo, ou induz o usuário ao erro.

## 1

### Histórias de usuário 

- Eu como usuário gostaria de poder clicar no nome da sala para conseguir ver seus detalhes como capacidade.
- Eu como proprietário do site gostaria de transformar os campos "editar", "aluguel" e "deletar" em ícones para tornar a plataforma mais amigável para os usuários.

Em outras palavras, os objetivos são: colocar o nome de cada sala como link e transformar os campos aluguel, editar e deletar em ícones

### Regras de negócio

Todos os ícones devem ser gratuitos, quer seja necessário creditar o autor ou não

### Caso tristes e felizes

- Caso Feliz: O link para o qual o usuário é redirecionado é de fato o link correto.
- Caso Triste: O link para o qual o usuário é redirecionado está quebrado, não existe ou é incorreto.

* Caso Feliz:  O ícone é intuitivo.
* Caso Triste: O ícone é ambíguo, não intuitivo, ou induz o usuário ao erro.

## 2

### Histórias de usuário 

- Eu como usuário gostaria que as informações dispostas na página show (a que mostra os detalhes da sala) fossem dispostas de maneira mais otimizada para melhorar a minha experiência de navegação.

Em outras palavras, os objetivos é: mexer no front-end para deixá-lo mais bonito.

### Regras de negócio

Na medida do possível, utilizar os mesmos estilos CSS já presentes na versão atual de modo a manter a identidade visual do produto.

### Caso tristes e felizes

- Caso Feliz: as informações são dispostas de maneira clara e agradável.
- Caso Triste: é difícil encontrar aquilo que eu quero.

## 3

### Histórias de usuário 

- Eu como usuário gostaria de ver todos os agendamentos atuais para que eu possa reservar uma sala em um horário disponível.
- Eu como administrador gostaria de ter um histórico de todos os agendamentos efetuados na plataforma para que eu possa saber quais salas costumam ser as mais reservadas de modo a descobrir quais características mais interessam aos usuários.

Em outras palavras, os objetivos são: ter um campo com os agendamentos atuais, isto é, os dias/hora onde estão acontecendo reuniões e acontecerão reuniões no futuro, e ter um campo com todos os agendamentos que já aconteceram (e terminaram). O histórico não deve mostrar as reuniões que estão acontecendo no presente.

### Regras de negócio

Todas as datas e horários levarão em conta o horário oficial de Brasília.

### Caso tristes e felizes

- Caso Feliz: os campos de fato mostram apenas as salas agendadas.
- Caso Triste: existem salas com agendamento marcado que não estão sendo mostradas e/ou salas disponíveis sendo mostradas como reservadas.

* Caso Feliz: o histórico de fato corresponde a realidade, mostrando exatamente as salas que foram reservadas e suas respectivas ocasiões.
* Caso Triste: é mostrada uma sala no histórico que não foi reservada ou a data/hora informada não é válida ou diferente da qual a reserva de fato ocorreu.

## 4

### Histórias de usuário 

- Eu como usuário gostaria de, ao efetuar o login, ser redirecionado a página de back-office para que eu de fato possa utilizar os recursos do site ao invés de simplesmente uma tela de boas vindas.

Em outras palavras, os objetivos são: o usuário comum, isto é, não logado, entra no index. O index dá acesso a tela de login, e uma vez que o login seja efetuado, o usuário não irá para o index, mas sim para a view backoffice

### Regras de negócio

Todo usuário não logado não deve ir para o backoffice, mas sim para a index.

### Caso tristes e felizes

- Caso Feliz: O usuário é de fato redirecionado para o back-office. 
- Caso Triste: O usuário é redirecionado para uma página que não existe, é redirecionado para uma página diferente do back-office ou não é redirecionado para página alguma.
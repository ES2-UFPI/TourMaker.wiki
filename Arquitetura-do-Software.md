## Visão Geral
![Visão de 3 camadas](https://imgur.com/KdNL8jC.png)

Adotada a arquitetura em camadas, mais especificamente em três camadas

#### Camada do Cliente
 Interface do Usuário onde permite que acessar as funções do aplicativo. Nessa camada será desenvolvido uma aplicação mobile usando JavaScript, React Native e Expo

#### Camada de Negócio
 Camada que implementa o tratamento de dados que serão salvos na camada de dados ou que serão exibidos na tabela de interface. É implementada em JavaScript e com integração ao framework Node.js

#### Camada de Dados
  Nessa camada serão armazenadas as informações dos usuários e dos pontos de interesse, essas informações serão utilizada pela Camada de Negócios para o tratamento desse dados. O Banco de dados utilizado será o Firebase, além do armazenamento local utilizando a tecnologia AsyncStorage. Além disso, será usada a API do google Maps para alimentar a camada de negocios com dados de geolocalização.

## Detalhamento dos módulos

### Interface
  O programa deve exibir um mapa no qual deve ser possivel escolher pontos de interesse turistico a serem adicionados a uma rota. Além disso, deve ser possivel exibir no mapa rotas criadas pela camada de negócios. Para melhor gestão desses dados, será usado o padrão de projeto Factory Method já que quando o usuario aciona um ponto de interesse o tipo de ponto que é gerado independe do acionamento daquele ponto.

### Criação de Roteiro Manual
  O programa deve permitir ao usuario escolher dois ou mais pontos de interesse para gerar entre eles uma rota. Essa rota deve ser a mais curta possivel, passivel de edição e reencaminhamento alem de contemplar os pontos escolhidos nao necessariamente na ordem em que foram adicionados na rota.

### Criação de Roteiro Automático
  O programa deve, a pedido do usuario, gerar um roteiro automatico de acordo com as preferencias do mesmo. Esse roteiro deve contemplar os tipos e quantidades de pontos pedidos pelo usuario alem de gerar uma rota entre eles com o mesmo padrão do roteiro manual. 

O gerenciamento dos pontos para a geração das rotas, assim como todo o gerenciamento de dados entre a camada de dados e a camada de negocios sera feita por meio do padrao de projeto Singleton para melhor organização dos dados.

## Padrões de Projeto

### Facade Pattern
  O Padrão de projeto Facade (ou Fachada) é um padrão de design de software usado comumente com programação orientada a objetos. Este nome é uma analogia para uma fachada arquitetural. Um Facade é um objeto que provê uma interface simplificada para um corpo de código maior, como por exemplo, uma biblioteca de classes.
  Um exemplo de componente que usa o Facade é o CustomTable, que é forma uma tabela dependente dos dados que serão exibidos nela.
![Código de exemplo do uso do Facade](https://media.discordapp.net/attachments/775719843931881513/804066872072208434/unknown.png)

  Abaixo temos um uso dela em código e em execução.

![Exemplo de aplicação do componente CustomTable](https://media.discordapp.net/attachments/775719843931881513/804065825484963911/unknown.png)

![Exemplo 1](https://media.discordapp.net/attachments/775719843931881513/804066207707299850/unknown.png)
![Exemplo 2](https://media.discordapp.net/attachments/775719843931881513/804066156478070804/unknown.png)

  Links para componentes que usam o Facade:
* [CustomButton](https://github.com/ES2-UFPI/TourMaker/blob/dev/Screens/ScreensModules/CustomButton.js)
* [CustomTable](https://github.com/ES2-UFPI/TourMaker/blob/dev/Screens/ScreensModules/CustomTable.js)
* [TableButton](https://github.com/ES2-UFPI/TourMaker/blob/dev/Screens/ScreensModules/TableButton.js)

### Singleton 
  O Singleton especifica que apenas uma instância da classe pode existir, e esta será utilizada por toda a aplicação. Dessa forma temos apenas um ponto de acesso central a esta instância da classe. No caso desse programa existira apenas uma classe para gerenciar as conexões entre a camada de negocios e a camada de dados.

  A criação das [APIs do projeto](https://github.com/ES2-UFPI/TourMaker/tree/dev/APIs) foram feitas com base no Singleton. Exemplo: Existe apenas uma função para cada funcionalidade especifica (salvar dados; carregar dados; fazer login; fazer logout; ...), de forma que elas estão agrupadas em tipo de API (Banco de dados remoto; Banco de dados local; Pesquisas à API do Google Maps).

## Diagrama de Classe
![Diagrama de Classe](https://imgur.com/0vJHUWc.png)
## Diagrama de implantação
![Diagrama de implantação](https://imgur.com/AR7uZqS.png)
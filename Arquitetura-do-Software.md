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

#### Diagrama de Classe

## Diagrama de implantação
![Diagrama de implantação](https://imgur.com/AR7uZqS.png)
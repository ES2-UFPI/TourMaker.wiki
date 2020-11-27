# Requisitos
Para começar o desenvolvimento com Expo, é necessário você ter em 'mãos':

* -> Um editor de texto de sua preferência;
* -> A ultima versão disponível do [Node.js](https://nodejs.org/en/).

Para os usuários de dispositivos Mac, também será necessário instalar o [Watchman](https://facebook.github.io/watchman/docs/install#buildinstall)

# Expo

O Expo é uma ferramenta para auxilio de desenvolvimento em Raect-Native

O Expo funciona em forma de plataforma dupla: uma para desenvolvimento; outra para simulação.

* -> O Explo-Cli é usado na maquina onde se encontra o ambiente de desenvolvimento.
* -> O aplicativo Expo, disponível tanto para Android como para IOS, usado na construção e simulação do aplicativo enquanto o mesmo está sendo desenvolvido. (O aplicativo pode ser encontrado na [PlayStore](https://play.google.com/store/apps/details?id=host.exp.exponent) ou na [App Store](https://itunes.com/apps/exponent))

OBS.: O uso do aplicativo Expo não é obrigatório, mas é recomendado, porque apesar de pode-se ver a simulação via navegador web, a exibição não é tão fiel quanto da própria fonte: um celular.

Para mais informações sobre a plataforma, consulte a [documentação do sistema](https://docs.expo.io/).

# Expo-Cli

Para instalar o sistema expo no seu computador use o seguinte comando:

* `npm install --global expo-cli`

Para conferir se o sistema foi instalado corretamente, pode-se usar o comando `expo -v`, que deve retornar a versão do Expo-cli instalada.

Para criar um novo projeto Expo, use o comando abaixo, selecionando o template Blank quando questionado. O my-app se refere ao nome do aplicativo.

`expo init my-app`

Para iniciar o servidor de desenvolvimento, abra o prompt de comando na pasta do projeto, e execute o seguinte comando:

`expo start`

Para ver o tutorial de como iniciar um projeto expo e fazer uma aplicação básica, [clique aqui](https://github.com/ES2-UFPI/TourMaker/wiki/Aplica%C3%A7%C3%A3o-B%C3%A1sica-com-Expo).

# Async Storage

O Async Storage é uma ferramenta para React-Native que permite fazer gerenciamento local de dados a longo prazo. Ele permite:
* Salvar dados de forma rápida e prática;
* Recuperar os dados salvos previamente;
* Manter esses dados entre seções de execução do aplicativo.

Para instalar o Async Storage no seu projeto react-native, use um dos seguintes comandos dentro da pasta do seu projeto:
* `npm install @react-native-async-storage/async-storage`.
* `yarn add @react-native-async-storage/async-storage`.
* `expo install @react-native-async-storage/async-storage`, para caso use Expo.

Para mais informações sobre a plataforma, consulte a [documentação do sistema](https://react-native-async-storage.github.io/async-storage/).

Para ver um exemplo da aplicação pratica das funcionalidades do Async Storage em um projeto expo, [clique aqui](https://github.com/ES2-UFPI/TourMaker/wiki/Aplica%C3%A7%C3%A3o-B%C3%A1sica-Expo-com-Async-Storage).

# Firebase

O Firebase é um banco de dados em nuvem que fornece inúmeras ferramentas para auxiliar no desenvolvimento de aplicações que requerem um banco de dados. Ele fornece serviços para:
* A rápida e segura manipulação de contas (Firebase Authentication)
* Um serviço padrão de armazenamento de dados (Cloud Firestore)
* Um banco de dados que fornece funções de atualização em tempo real (Realtime Database) 
* Um serviço de armazenamento de arquivos complexos como imagens, vídeos e audios (Storage)
* Serviços de hosting de aplicações web (Hosting)
* Serviços de gerenciamento de funções back-end em nuvem (Functions)
* Um serviço de resolução de problemas com aprendizado de maquinas (Machine Learning)

Para mais informações sobre o Firebase, consulte a [documentação do sistema](https://firebase.google.com/docs/).

Para o projeto, serão usados o Firebase Authentication e o Realtime Database.

Para incluir o Firebase no seu projeto expo, execute a seguinte linha de comando dentro da pasta do seu projeto:

`expo install firebase`

Para ver um exemplo da aplicação pratica das funcionalidades do Firebase em um projeto expo, [clique aqui](https://github.com/ES2-UFPI/TourMaker/wiki/Aplica%C3%A7%C3%A3o-Expo-com-Firebase).

# React-native-maps

O [react-native-maps](https://github.com/react-community/react-native-maps) fornece um componente de Mapa que utiliza Apple Maps ou Google Maps em iOS e Google Maps em Android.

Para adicionar o react-native-maps no seu projeto expo, execute a seguinte linha de comando dentro da pasta do seu projeto:

`expo install react-native-maps`

Para ver um exemplo da aplicação pratica do react-native-maps em um projeto expo, [clique aqui](https://github.com/ES2-UFPI/TourMaker/wiki/Aplica%C3%A7%C3%A3o-Expo-com-React-Native-Maps).
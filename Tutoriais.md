# Conteúdo
* [Preparando o ambiente de desenvolvimento](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#preparando-o-ambiente-de-desenvolvimento)
  - [Windows](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#windows)
  - [Linux](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#linux)
  - [Mac](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#mac)
* [Next: suas vantagens e como iniciar um projeto](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#next-suas-vantagens-e-como-iniciar-um-projeto)
  - [Vídeo](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#v%C3%ADdeo)
  - [Vantagens](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#vantagens)
  - [Configuração](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#configura%C3%A7%C3%A3o)
* [Axios: uma boa forma de HTTP Request](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#axios-uma-boa-forma-de-http-request)
  - [Vídeo](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#v%C3%ADdeo-1)
  - [Instalação](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#instala%C3%A7%C3%A3o)
  - [Exemplo de código](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#exemplo-de-c%C3%B3digo)
* [API REST com NODE.js](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#api-rest-com-nodejs)
  - [Vídeo](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#v%C3%ADdeo-2)
  - [API](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#api)
  - [REST](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#rest---representational-state-transfer)
  - [Express](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#express)
  - [Vantagens](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#vantagens-1)
  - [Exemplo de código](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#exemplo-de-código-1)
* [MongoDB](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#mongodb)
  - [Vídeo](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#v%C3%ADdeo-3)
  - [O que é?](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#o-que-%C3%A9)
  - [Vantagens](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#vantagens-2)
  - [Download](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#download)
  - [Criando um documento](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#criando-um-documento)



# Preparando o ambiente de desenvolvimento
Para preparar o ambiente, precisaremos de algumas ferramentas instaladas no computador, são elas:
## Windows
* [Node.js/npm](https://nodejs.org/pt-br/)
  - Para instalar o Node, clique no link e baixe a versão LTS (versão recomendada).
    [[https://user-images.githubusercontent.com/57199643/159168081-3943bc0b-7e00-404a-a830-65989e3dd19e.png|width=600px]]
  - Para verificar se foi instalado corretamente, abra o terminal e escreva `node -v` ou `node --version`.
  - Alternativamente ao npm, pode-se utilizar o gerenciador de pacotes yarn. Para isso, digite o seguinte comando no terminal: `npm install --global yarn` 
* [Git](https://git-scm.com/download/windows)
  - Para verificar se o git foi instalado corretamente, abra o terminal e escreva `git --version`.
* [Visual Studio Code](https://code.visualstudio.com/download)
## Linux
* [Node.js/npm](https://nodejs.org/pt-br/)
  - Para instalar o Node, abra o terminal e digite `sudo apt install nodejs`.
  - Para conferir se o download ocorreu corretamente, digite `node -v` ou `node --version`.
  - Alternativamente ao npm, pode-se utilizar o gerenciador de pacotes yarn. Para isso, digite o seguinte comando no terminal: `npm install --global yarn`
* [Git](https://git-scm.com/download/linux)
  - Para instalar o git, abra o terminal e digite `sudo apt install git-all`.
  - Para conferir se o download ocorreu corretamente, digite `git --version`.
* [Visual Studio Code](https://code.visualstudio.com/download)
  - Entre no link e baixe a versão de Linux.
## Mac
* [Homebrew](https://brew.sh/index_pt-br)
  - Recomendado para o controle de pacotes no Mac.
  - Clique no link e siga os comandos descritos para download.
* [Node.js/npm](https://nodejs.org/en/download/)
  - Para instalar o Node na sua máquina, clique no link e baixe a versão LTS (versão recomendada).
  - Para verificar se foi instalado corretamente, abra o terminal e escreva `node -v` ou `node --version`.
  - Alternativamente ao npm, pode-se utilizar o gerenciador de pacotes yarn. Para isso, digite o seguinte comando no terminal: `npm install --global yarn` 
* [Git](https://git-scm.com/download/mac)
  - Para instalar o git, abra o terminal e digite `brew install git`.
  - Para verificar se o git foi instalado corretamente, abra o terminal e escreva `git --version`.
* [Visual Studio Code](https://code.visualstudio.com/download)
  - Entre no link e baixe a versão de Mac.

# Next: suas vantagens e como iniciar um projeto
## Vídeo
[Vídeo explicativo](https://youtu.be/BL65lQgpLns), por Kauan Vaz
## Vantagens
No que diz respeito à arquitetura client-side (CSR), uma vez que carregamos o conteúdo temos que esperar o pacote que contém todo o JavaScript carregar antes de determinar o que mostrar na página. Isso torna o tempo de carregamento mais alto o que acaba virando problema para pessoas com dispositivos móveis antigos e conexões fracas.

Quando as pessoas perceberam que colocar muito código JavaScript no lado do cliente era um problema, pensaram em uma alternativa para renderizar esse código no lado do servidor. Assim surgiu o NextJS, um framework criado em cima do ReactJS que usa a renderização do lado do servidor ou Server Side Rendering, popularmente conhecido como SSR.

Além disso, NextJS é bem focado em experiência de quem desenvolve então, no que diz respeito a estilo, ele dá suporte para css, Saas e algumas das bibliotecas de CSS in JS mais famosas como o Tailwind CSS e Styled Components, dentre inúmeras outras vantagens.

## Configuração
Recomenda-se criar uma nova aplicação Next.js usando `create-next-app [nome-do-projeto]`, que configura tudo automaticamente para você. Para criar um projeto, execute:
```
npx create-next-app@latest
# or
yarn create next-app
```

Estrutura do projeto criada com tudo necessário para iniciar o desenvolvimento da aplicação:  
![Captura de tela 2022-03-21 181424](https://user-images.githubusercontent.com/57199643/159365204-1a17041c-08be-4abe-acd7-9ee321408f8e.jpg)

Páginas são associadas com uma rota baseada nos nomes dos seus arquivos. Por exemplo, pages/about.js é mapeado para /about. Para criar a página inicial de sua aplicação, crie/edite o arquivo index.js na pasta pages com o seguinte conteúdo:
``` javascript
export default function HomePage() {
  return( 
         <div>Welcome to Next.js!</div>
  )
}
```

Com tudo pronto:
* Execute `npm run dev` ou `yarn dev` para iniciar o servidor de desenvolvimento em http://localhost:3000.
* Visite http://localhost:3000 para ver sua aplicação.
* Edite pages/index.js e veja o resultado atualizado no seu navegador.

Além disso, transações do lado do cliente entre rotas podem sem ativadas através do componente Link exportado com next/link.

Por exemplo, considere um diretório de páginas com os seguintes arquivos:  
pages/index.js  
pages/about.js  
pages/blog/[slug].js

Podemos ter um link para cada uma dessas páginas da seguinte forma:
``` javascript
function Home() {
  return (
    <ul>
      <li>
        <Link href="/">
          <a>Home</a>
        </Link>
      </li>
      <li>
        <Link href="/about">
          <a>About Us</a>
        </Link>
      </li>
      <li>
        <Link href="/blog/hello-world">
          <a>Blog Post</a>
        </Link>
      </li>
    </ul>
  )
}

export default Home
```
# Axios: uma boa forma de HTTP Request
O Axios é uma biblioteca de client HTTP que permite a você fazer solicitações para determinado endpoint (No caso, uma API)
## Vídeo
[Vídeo explicativo](https://youtu.be/dH9gAei_zg4), por Isaac Ramos
## Instalação
Usando o npm:

```bash
$ npm install axios
```

Usando o bower:

```bash
$ bower install axios
```

Usando o yarn:

```bash
$ yarn add axios
```

Usando o jsDelivr CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

Usando o unpkg CDN:

```html
<script src="https://unpkg.com/axios/dist/axios.min.js"></script>
```
## Exemplo de código
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="https://unpkg.com/axios/dist/axios.min.js"></script> <!-- Garantir o Axios direto no código -->
</head>

<body>
    <button onclick="executar_get()">Executar GET</button>
    <button onclick="executar_post()">Executar POST</button>
    <div id="dados"></div>

    <script>
        function executar_get() {
            // Make a request for a user with a given ID
            axios.get('https://reqres.in/api/users?page=1')       // Implementação de solicitação GET                          
                .then(function (response) {           // Estado de recebimento dos dados                                      
                    console.log(response);
                })
                .catch(function (error) {
                                                // Estado de Erro ao receber os dados
                    console.log(error);
                })
                .then(function () {
                firstName: 'Fred',          //  Dados para seres enviados para a API 
                lastName: 'Flintstone'
            })
                                                // Estado de Término da Solicitação
                    console.log('terminado')
                });
        }

        function executar_post() {              // Implementação de solicitação POST    
            axios.post('/user', {
                firstName: 'Fred',          //  Dados para seres enviados para a API 
                lastName: 'Flintstone'
            })
                .then(function (response) {     // Estado de Sucesso da Solicitação
                    console.log('Postado');
                })
                .catch(function (error) {       // Estado de Erro da Solicitação
                    console.log(error);
                });
        }

    </script>

</body>

</html>
```
* Salve as alterações e abra pelo navegador. Assim que carregar, aperte F12 para Inspecionar a página e assim abrir a aba CONSOLE. Após isso, aperte o botão Executar GET e assim no console aparecerá os devidos dados apresentados na [https://reqres.in/api/users?page=1](https://reqres.in/api/users?page=1). Não obstante, pressione o botão Executar POST para receber um erro. Este erro implica na não existencia de uma URL apresentada, fazendo com que a solicitação entre no estado Erro.

# API REST com NODE.js
## Vídeo
[Vídeo explicativo](https://drive.google.com/drive/folders/1etcVpn-9mSQlVzmtXT9GYDZa4bw9UqUl?usp=sharing), por Tiago Rocha 

## API
 Significa interface de programação de aplicações.
É onde vai ficar a parte lógica do nosso sistema, responsável pelo controle de requisições da nossa aplicação, as logicas de autenticação, e de manipulação dos nossos dados.

## REST - (Representational State Transfer)
 Significa Transferência Representacional de Estado, e é um modelo de arquitetura que fornece diretrizes para que sistemas distribuídos se comuniquem diretamente usando os princípios e protocolos existentes da Web.

## Express
 Express é um Framework para o desenvolvimento de aplicações JavaScript com o Node.js, ou também APIs.
Tornou-se um dos Frameworks mais populares da internet.

## Vantagens
* Alta escalabilidade 
* Flexibilidade
* Baixo custo


## Exemplo de código
``` javascript
const { response } = require('express');
const express = require('express');
const app = express();
const port = 3333;

app.use(express.json());

const produtos = [
                {
                    nome: 'banana',
                    preco: '5,00'
                },
                {
                    nome: 'maca',
                    preco: '5,50'
                },
                {
                    nome: 'uva',
                    preco: '4,20'
                },
            ];

//Rota padrão
app.get('/', (req, res) => {
    res.send('<h1>Iae galera!</h1>');
});

//Requisição get na rota de produtos, listando todos os produtos
app.get('/produtos', (req, res) => {
    res.json(produtos);
});

//Adicionando um produto a partir do método Post
app.post('/produtos', (req, res) => {
    var recebido = req.body;
    res.json(recebido);
    produtos.push(recebido);
});

//Requisição get na rota de produtos, listando UM produto
app.get('/produtos/:index', (req, res) => {
    const { index } = req.params;
    res.json(produtos[index]);
});

//Alterando um dado a partir da rota de produtos, exibindo o resultado
app.put('/produtos/:index', (req, res) => {
    const { index } = req.params;
    const { preco } = req.body; 

    produtos[index].preco = preco;
    res.json(produtos);
});

//Deletando um dado a partir da rota de produtos, exibindo o resultado
app.delete('/produtos/:index', (req, res) => {
    const { index } = req.params;

    produtos.splice(index, 1);
    res.json(produtos);
});

//Resposta no terminal quando A execução funciona
app.listen(port, () => {
    console.log('100% - API rodando');
    console.log(`Acesse em http://localhost:${port}`); 
});


```
# MongoDB
## Vídeo
[Vídeo explicativo](https://drive.google.com/file/d/14O7yMPwJ5h5UU08omIJy6PYhOwsnQdrE/view?usp=sharing), por Samuel Silvestre

## O que é?
  É um Bancos de Dados orientado a Documentos. Esses documentos utilizam o conceito de dados e documentos autocontidos e auto descritivos. Além disso contém todas as informações importantes em um único documento, é livre de esquemas, possue identificadores únicos universais (UUID), possibilita a consulta de documentos através de métodos avançados de agrupamento e filtragem (MapReduce) e também permite redundância e inconsistência.
  É NoSQL, ou seja, não é necessário SQL.
## Vantagens
* Custo baixo
* Performance
* Fácil manutenção
* Cache de memória para pesquisar dados armazenados
* Fornece grande flexibilidade para os campos nos documentos
* Não requer nenhuma adição ou injeção de SQL

## Download
Faça o download do **MongoDB Community Server** clicando
[aqui](https://www.mongodb.com/try/download/community)

## Criando um documento
Vá até a pasta **bin** e abra o mongod.exe:
```bash
"C:\Program Files\MongoDB\Server\5.0\bin\mongod.exe"
```
Execute o shell do mongoDB: 
```bash
"C:\Program Files\MongoDB\Server\5.0\bin\mongo.exe"
```
Use um banco de dados(Se não tiver criado ele cria):
```bash
use teste
```
Para criar um documento e armazená-lo em uma nova coleção chamada "colors":
```bash
db.colors.save({name:"red",value:"FF0000"});
```
Para verificar se o documento foi armazenado no banco de dados:
```bash
db.colors.save({name:"red",value:"FF0000"});
```


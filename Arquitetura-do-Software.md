# Visão Geral
O projeto será implementado em cima de uma arquitetura em camadas, sendo elas: Camada de Apresentação, Camada Lógica e Camada de Dados. Elas são organizadas de tal forma que a Camada de Apresentação (a que o usuário final interage com o aplicativo) interage com a Camada Lógica (onde as informações coletadas da Camada de Apresentação são processadas) e esta, por usa vez, se comunica com a Camada de Dados (onde as informações processadas pelo aplicativo são armazenadas e gerenciadas). Além disso, será utilizado o Next (uma estrutura da web de desenvolvimento front-end React), o Express (framework que fornece recursos mínimos para construção de servidores) e o MongoDB (banco de dados não relacional).

# Detalhamento dos módulos
## Camada de Apresentação
![Apresentcao-prin](https://user-images.githubusercontent.com/57199643/158671621-03ab63f8-078a-4da1-85e9-5db66e9a5596.jpg)

A camada de Apresentação é divida em três partes: Navegação, Contas e Propriedades.

O módulo de Navegação é subdividido nas partes: Home Page, Filtragem e busca, Map Page e Chat. Na Home Page, além de iniciar seu processo de filtragem de uma propriedade de interesse, poderá visualizar recomendações de locais feitas pelo próprio sistema. Filtragem e busca compreende todo o processo de definição de filtros que irão retornar os melhores resultados para o usuário. Map Page inclui um mapa que permite a visualização de propriedades através de suas localizações geográficas demarcadas. O Chat constitui uma página com o histórico de conversas abertas entre usuários comuns e hosts. 

O módulo Conta é subdivido nas partes Perfil, Login e Cadastro. As três englobam um contexto geral de gerenciamento das informações de um usuário, em que poderemos visualizá-las (tela de perfil), acessá-las (login) e armazená-las (cadastro).

O módulo Propriedades é subdivido em Cadastro de venda, Produto e Carrinho. O Cadastro de venda é responsável pelas visualizações do produto do ponto de vista do vendedor, enquanto que a parte de Produto é responsável pelas visualizações partindo do ponto de vista do comprador. A parte do Carrinho embarca as visualizações do carrinho de compras de um usuário, até a finalização da compra.

## Camada Lógica
![logica_1](https://user-images.githubusercontent.com/57199643/158671632-e34b9e3e-b0d6-4238-abbb-636469a8a638.jpg)

Os módulos da camada lógica desse projeto são: Usuários, Propriedades e Mensagens, esses módulos representam as principais classes do produto. Cada um deles vai se ater a lógica relacionada àquela classe correspondente. Fazem parte de uma estrutura lógica mais complexa que define suas operações, comunicação e visualização.

## Camada de Dados
Local responsável por armazenar todos os dados da aplicação. Armazenará os dados dos usuários, e das propriedades, além dos dados de autenticação.

# Diagrama de implantação
![diagrama_de_implantacao](https://user-images.githubusercontent.com/57199643/158693942-02611c24-8729-4410-b4c3-2d912c6235e3.jpg)

A aplicação web que funciona do lado do cliente é responsável por fazer requisições a API, a REST API é responsável por receber essas requisições do cliente, além de fazer requisições ao banco de dados, o banco de dados recebe essas requisições, e retorna os dados solicitados, a API processa o que foi retornado do banco e envia uma resposta com os dados para o cliente, porém esses dados antes são enviados a um server NEXT JS que é responsável por montar a página web com os dados e só então enviar a página ao cliente, onde esta será executada no browser desse cliente.

# Definição Tecnológica
|                | Tecnologia |  Linguagem |
|  ------------  | ---------- |  --------- |
|     Cliente    |   NEXT JS  | JavaScript |
|       API      |   Express  | JavaScript |
| Banco de Dados |   MongoDB  |    NoSQL   |

Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:

* Editor de código: Visual Studio Code;
* Servidor para implantação da API: ;
* Servidor para implantação do website: .

## Padrões de projeto
* **Facade**: com o padrão Facade podemos simplificar a utilização de um subsistema complexo apenas implementando uma classe que fornece uma interface única e mais razoável, porém se desejássemos acessar as funcionalidades de baixo nível do sistema isso seria perfeitamente possível.

* **State**: um padrão que é utilizado em praticamente todos os componentes da camada de visualização é o padrão comportamental State, que serve para alterar o comportamento da interface conforme as mudanças iniciadas pelo usuário ou por outras camadas. Esse padrão é implementado nativamente pelo framework React.

# Visão Geral
O projeto será implementado em cima de uma arquitetura em camadas, sendo elas: Camada de Apresentação, Camada Lógica e Camada de Dados. Elas são organizadas de tal forma que a Camada de Apresentação (a que o usuário final interage com o aplicativo) interage com a Camada Lógica (onde as informações coletadas da Camada de Apresentação são processadas) e esta, por usa vez, se comunica com a Camada de Dados (onde as informações processadas pelo aplicativo são armazenadas e gerenciadas). Além disso, será utilizado o Next (uma estrutura da web de desenvolvimento front-end React), o Express (framework que fornece recursos mínimos para construção de servidores) e o MongoDB (banco de dados não relacional).

# Detalhamento dos módulos
## Camada de Apresentação
![Apresentcao-prin](https://user-images.githubusercontent.com/57199643/158671621-03ab63f8-078a-4da1-85e9-5db66e9a5596.jpg)

A camada de Apresentação é divida em três partes: Navegação, Contas e Propriedades.

O módulo de Navegação é subdividido nas partes: Home Page, Filtragem e busca, Map Page e Chat. Na Home Page, além de iniciar seu processo de filtragem de uma propriedade de interesse, poderá visualizar recomendações de locais feitas pelo próprio sistema. Filtragem e busca compreende todo o processo de definição de filtros que irão retornar os melhores resultados para o usuário. Map Page inclui um mapa que permite a visualização de propriedades através de suas localizações geográficas demarcadas. O Chat constitui uma página com o histórico de conversas abertas entre usuários comuns e hosts. 

O módulo Conta é subdivido nas partes Transações e Perfil. A parte de Transações é responsável pelas visualizações centradas no histórico de transações do usuário enquanto que a parte de Perfil abarca a exibição de informações de conta do usuário e de suas configurações.

O módulo Propriedades é subdivido em Cadastro de venda, Produto e Carrinho. O Cadastro de venda é responsável pelas visualizações do produto do ponto de vista do vendedor, enquanto que a parte de Produto é responsável pelas visualizações partindo do ponto de vista do comprador. A parte do Carrinho embarca as visualizações do carrinho de compras de um usuário, até a finalização da compra.

## Camada Lógica
![logica_1](https://user-images.githubusercontent.com/57199643/158671632-e34b9e3e-b0d6-4238-abbb-636469a8a638.jpg)


## Camada de Dados
Local responsável por armazenar todos os dados da aplicação. Armazenará os dados dos usuários, e das propriedades, além dos dados de autenticação.

# Diagrama de implantação
![Frame_2](https://user-images.githubusercontent.com/57199643/158675352-e0a90ed7-905d-4fee-a3b2-50905992b151.jpg)


# Definição Tecnológica
|                | Tecnologia |  Linguagem |
|  ------------  | ---------- |  --------- |
|     Cliente    |    React   | JavaScript |
|       API      |   Express  | JavaScript |
| Banco de Dados |   MongoDB  |    NoSQL   |

Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:

* Editor de código: Visual Studio Code;
* Servidor para implantação da API: ;
* Servidor para implantação do website: .

## Padrões de projeto
* **Facade**: com o padrão Facade podemos simplificar a utilização de um subsistema complexo apenas implementando uma classe que fornece uma interface única e mais razoável, porém se desejássemos acessar as funcionalidades de baixo nível do sistema isso seria perfeitamente possível.

* **State**: um padrão que é utilizado em praticamente todos os componentes da camada de visualização é o padrão comportamental State, que serve para alterar o comportamento da interface conforme as mudanças iniciadas pelo usuário ou por outras camadas. Esse padrão é implementado nativamente pelo framework React.

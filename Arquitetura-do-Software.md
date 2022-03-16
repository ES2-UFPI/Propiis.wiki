# Visão Geral
O projeto será implementado em cima de uma arquitetura em camadas, sendo elas: Camada de Apresentação, Camada Lógica e Camada de Dados. Elas são organizadas de tal forma que a Camada de Apresentação (a que o usuário final interage com o aplicativo) interage com a Camada Lógica (onde as informações coletadas da Camada de Apresentação são processadas) e esta, por usa vez, se comunica com a Camada de Dados (onde as informações processadas pelo aplicativo são armazenadas e gerenciadas). Além disso, será utilizado o Next (uma estrutura da web de desenvolvimento front-end React), o Express (framework que fornece recursos mínimos para construção de servidores) e o MongoDB (banco de dados não relacional).

# Detalhamento dos módulos
## Camada de Apresentação
![Apresentcao-prin](https://user-images.githubusercontent.com/57199643/158671621-03ab63f8-078a-4da1-85e9-5db66e9a5596.jpg)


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
* Servidor para implantação da website: .

## Padrões de projeto
* **Facade**: com o padrão Facade podemos simplificar a utilização de um subsistema complexo apenas implementando uma classe que fornece uma interface única e mais razoável, porém se desejássemos acessar as funcionalidades de baixo nível do sistema isso seria perfeitamente possível.

* **State**: um padrão que é utilizado em praticamente todos os componentes da camada de visualização é o padrão comportamental State, que serve para alterar o comportamento da interface conforme as mudanças iniciadas pelo usuário ou por outras camadas. Esse padrão é implementado nativamente pelo framework React.

# Visão Geral

# Detalhamento dos módulos
## Camada de Apresentação

## Camada Lógica

## Camada de Dados
# Diagrama de implantação

# Definição Tecnológica
|                | Tecnologia | Linguagem  |
|  ------------  | ---------- | ---------  |
|     Cliente    |    React   | JavaScript |
|       API      |   Express  | JavaScript |
| Banco de Dados |   MongoDB  |    NoSQL   |

Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:

Editor de código: Visual Studio Code;
Servidor para implantação da API: ;
Servidor para implantação da website: .
Padrões de projeto
Com o padrão Facade podemos simplificar a utilização de um subsistema complexo apenas implementando uma classe que fornece uma interface única e mais razoável, porém se desejássemos acessar as funcionalidades de baixo nível do sistema isso seria perfeitamente possível.
Um padrão que é utilizado em praticamente todos os componentes da camada de visualização é o padrão comportamental State, que serve para alterar o comportamento da interface conforme as mudanças iniciadas pelo usuário ou por outras camadas. Esse padrão é implementado nativamente pelo framework React.

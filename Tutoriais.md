# Conteúdo
* [Preparando o ambiente de desenvolvimento](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#preparando-o-ambiente-de-desenvolvimento)
  - [Windows](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#windows)
  - [Linux](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#linux)
  - [Mac](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#mac)
* [Next: suas vantagens e como iniciar um projeto](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#next-suas-vantagens-e-como-iniciar-um-projeto)
  - [Vídeo](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#v%C3%ADdeo)
  - [Descrição](https://github.com/ES2-UFPI/Propiis/wiki/Tutoriais#descri%C3%A7%C3%A3o)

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
##  Vídeo
* [Vídeo explicativo, por Kauan Vaz](https://youtu.be/BL65lQgpLns)
##  Descrição
### Vantagens
Descrição das vantagens
### Configuração
Recomenda-se criar uma nova aplicação Next.js usando `create-next-app [nome-do-projeto]`, que configura tudo automaticamente para você. Para criar um projeto, execute:
```
npx create-next-app@latest
# or
yarn create next-app
```

Descrição projeto no VSCode

[Imagem do projeto no VSCode]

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


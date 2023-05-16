# Arquitetura de Pastas e Arquivos

**Quando falamos de pastas em react, o mais importante não é ter a melhor estrutura de pastas, mas sim ter padrão.**

**Assim como todo bom projeto, é preciso ter uma boa organização para o projeto escalar cada vez mais e da melhor forma, dessa forma ele está dividido nas seguintes camadas/pastas**

## Organização das pastas

_**Obs:** Isso é um padrão de mercado então não foi algo meramente criado sem uma boa pesquisa antes_

***

* **assets** - _Todos os arquivos estáticos. Ex: Alguns arquivos .js, imagens, ícones e etc._<br><br>

* **components** - _Todos nossos componentes que podem ser reutilizaveis._
  * **structured** - _Componentes que compõem mais de um componente para sua construção, eles tem seus próprios estados e tem uma complexibilidade maior._
  * **ui** - _Componentes mais simples que geralmente são usados em todo o sistema, tanto em página quanto na construção de componentes mais complexos._<br><br>

* **data** - _Aqui podemos armazenar algumas constantes que vamos usar pelo sistema, é parecido com o `assets` porém mais focado em código em si._<br><br>

* **hooks** - _Todos os Hooks que podemos reutilizar no projeto é armazenado nessa pasta._<br><br>

* **layouts** - _Layouts que usamos no sistema, ou seja, as padronizações de processos feitas para facilitar o desenvolvimento no dia a dia_
  * **body** - _Layouts que abrangem todo o sistema, ou seja, independente do conteúdo que esteja sendo mostrado, esse layout irá aparecer na tela._
  * **content** - _Layouts para padronizar os conteúdos que vão estar dentro do body._
  * **panel** - _Layouts de processos padrões, registros, visualizações e etc._<br><br>

* **routes** - _Arquivos de configuração sobre as rotas do sistema._<br><br>
* **services** - _Aqui devem ser armazenadas todo o padrão de comunicação com api's externas._<br><br>
* **themes** - _Tudo envolvendo cores do sistema devem estar armazenadas aqui, cores padrões do sistema, cores de fundo e afins._<br><br>
* **utils** - _Pasta de utilidades que armazena funções e serviços que podem ser usadas por todo o sistema._<br><br>

***

## Pasta pages

A pasta pages deve ter um cuidado a mais para seguir um padrão que combine com a url da rota, ou seja, a estrutura de pasta deve seguir o padrão de url, este é um padrão de mercado e uma boa prática em react, segue exemplo:

Implementação da tela de cadastro de produto encontrada no caminho `pages > products > registration`

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/86944525-7d71-476d-bfbb-322b2c709231" width="200" />

URL da rota:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/1ec7f89a-aa1f-43db-af21-b58676dd62d7" width="400" />

## Arquivos App.jsx e index.js

### index.jsx

O arquivo index.js é o primeiro arquivo a ser renderizado pelo react, ou seja, quando o sistema inicia, é o primeiro arquivo a ser olhado.

Neste arquivo é aonde acontece o render das páginas com o DOM

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/e0218715-bb54-4d2d-a3e4-1bef1d25e6b3" width="300" />

O DOM basicamente é o que diferencia o React do Html, javascript e css padrão, sem ele não é possível fazer uma aplicação React pois não vai dar de colocar Html, javascript e css em um mesmo contexto de arquivo assim como fazemos no React.

<a href="https://www.youtube.com/watch?v=Y4eLtNOuKak&ab_channel=LucasNhimi">Diferença entre aplicação com o DOM e sem ele</a>

O `StrictMode` é um modo para deixar a aplicação mais segura

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/24ddeaa0-1f8b-4999-8e87-3e5ca39e1dd9" width="300" />

<a href="https://legacy.reactjs.org/docs/strict-mode.html#:~:text=StrictMode%20is%20a%20tool%20for,not%20impact%20the%20production%20build.">Mais sobre o StrictMode</a>

### App.jsx

O arquivo App.jsx é um arquivo que configuramos os scripts/componentes que queremos que rode a todo momento na aplicação, devemos tomar muito cuidado ao chamar/criar algo nele pois vai ser carregado independentemente da rota

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/73a62337-bb35-4d61-a8c9-0d7edf914300" width="600" />

### index.css

Aqui ficam armazenados os estilos que vão ser usados em todo o sistema, só podem ser subistituidos por algum css mais específico

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/26574a0a-1183-4a32-ac92-299a0357d1b5" width="500" />

_**Exemplo:** Caso uma página não tenha seu css próprio, o css que ela vai buscar vai ser esse arquivo padrão_

## Arquivos de Css

Assim como tudo no sistema, os arquivos `css` também devem ter um padrão.

* **O nome padrão de qualquer arquivo css deve ser `styles.css`**
* **Os arquivos css devem respeitar as pastas da onde estiverem, segue exemplo abaixo:**

### Cenário 1:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/bfa0bcf9-1217-47a5-99f6-24fadcfbe8fd" width="200" />

Nesse cenário temos um arquivo styles.css que está dentro da pasta `notification`, além dele temos o arquivo `Notification.jsx` que é a implementação do componente. Neste caso o arquivo styles.css deve ser chamado apenas no `Notification.jsx`, ou seja, ele é uma estilização que **pertence** ao componente `Notification`

### Cenário 2:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/8edc651d-0a2b-4f7a-a416-cd0639806422" width="200" />

Neste outro cenário temos o arquivo styles.css dentro da pasta `alert` que está 1 nível acima da pasta `notification`, dessa forma podemos usar o css tanto no nos componentes dentro da pasta `notification` quanto na pasta `panel` já que é um css mais abstrato.

# Rotas

Basicamente hoje as rotas públicas e privadas são separadas da seguinte forma:

**Caso tenha `/login` na rota, é uma rota pública, caso não tenha, é privada.**

### Rotas públicas - Sem token após login

As rotas públicas são rotas que **não precisam** de um token salvo no navegador para serem acessadas.

### Rotas privadas  - Com token após login

As rotas privadas por sua vez são rotas que **precisam** de um token salvo no navegador para serem acessadas.

## Criando uma nova rota

**RouteController** é o componente responsável por validar para ver se a rota é pública ou privada e também por validar se deve mostrar todo o `layout body` ou não

Abra uma nova tag `Route`, passe a url que vai pertencer a ela e passe os elementos que ela deve carregar que sempre deve conter a tag `RouteController` para a rota ser controlada e a pagina que vai pertencer a essa rota, neste caso estamos fazendo com a página `TestPage`

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/e8cba29c-846d-49ba-8868-ac21aefb2739" width="400"/>

E pronto, basta testar a rota para ver ela funcionando, lembrando que se for uma rota privada deve haver login antes.

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/c0fc94cd-a9eb-4f4d-8648-872fa79fa6d9" width="600"/>

# Importando e Exportando

## Padrão de importação

As importações devem seguir a seguinte ordem:

1. Dependências externas - função default
2. Dependências externas - funções de 1 só arquivo
3. Dependências internas - função default
4. Dependências internas - funções de 1 só arquivo

**Exemplo:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/fa5ec9fa-e68e-452d-8c34-d0bc38583134" width="800" />

## Função única e várias funções em um só arquivo

### Importando

**Importando função default do arquivo**

Quando o arquivo tem apenas uma função exportada e está marcada com a palavra chave `default`, podemos importar apenas chamando o nome da função exportada.

**Exemplo: `import ContentPage from "../../../layouts/content/ContentPage"`**

**Importando várias funções de um mesmo arquivo**

Quando um arquivo tem várias funções exportadas, podemos importar 1 ou mais funções de uma vez apenas adicionando `{}` e colocando a função dentro.

**Exemplo: `import { SaveButton, CollapseButton } from "../../../components/ui/buttons/icons/IconButton"`**

### Exportando

**Exportando função default do arquivo**

Para exportar a unica função do arquivo podemos usar o `export default`.

**Exemplo: `export default ContentPage`**

**Exportando várias funções de um mesmo arquivo**

Para exportar várias funções do arquivo, devemos adicionar `{}` e separar as funções por `,`.

**Exemplo: `export { CollapseButton, SaveButton, QueryDataButton, EditButton, MoreButton }`**

# Páginas

## Criando uma nova página

**Como já vimos antes, as páginas devem ser criadas na pasta pages**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/1d906b4b-945a-4c2b-b1a0-59b8e47e04ba" width="300"/>

**Implementando uma div comum**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/e8ac0d67-6435-461a-b949-7354b884b611" width="300"/>

## Nomenclatura das páginas

Todas as páginas devem ter o sufixo **`Card`** no final do nome, é uma boa convenção para conseguirmos distinguir com facilidade o que são páginas ou não.

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/4ee22323-bb16-40f3-88de-f0ba29b55447" width="200" />

Arquivo `DashboardCard.jsx`

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/60596a99-3641-459d-b550-e108173355d2" width="200" />

## Exportando uma página

Todos os arquivos de páginas devem ter apenas uma função retornando a página, dessa forma deve-se exportar usando a palavra chave `default`

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/9c4d95fd-856d-4472-ab38-2a43b7940cf5" width="400" />

# Cores

Sempre que precisar utilizar cores para um botão, ou background ou qualquer outra coisa, use as cores default do sistema, elas estão na pasta `themes`

**Exemplo:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/6233f79e-8472-4342-a3ee-5d1fed3a8cac" width="400" />

# Hooks

_building..._

# Chamando API's

_building..._
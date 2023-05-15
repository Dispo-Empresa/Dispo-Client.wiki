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

# Rotas

Basicamente hoje as rotas públicas e privadas são separadas da seguinte forma:

**Caso tenha `/login` na rota, é uma rota pública, caso não tenha, é privada.**

## Rotas públicas - Sem token após login

As rotas públicas são rotas que **não precisam** de um token salvo no navegador para serem acessadas.

## Rotas privadas  - Com token após login

As rotas privadas por sua vez são rotas que **precisam** de um token salvo no navegador para serem acessadas.

## Criação de uma nova rota

Criando uma nova página: 

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/1d906b4b-945a-4c2b-b1a0-59b8e47e04ba" width="300"/>
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/e8ac0d67-6435-461a-b949-7354b884b611" width="300"/>
<br>

Chamando a nova página no arquivo `Route.jsx`:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/9cdcd778-52c2-4ec1-8c01-a3fb881d5b2e" width="400"/>
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/e8cba29c-846d-49ba-8868-ac21aefb2739" width="400"/>
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/c0fc94cd-a9eb-4f4d-8648-872fa79fa6d9" width="600"/>
<br>

**Criando um conteúdo:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/6efd5a1d-8a01-4580-80aa-31b5d719d11e" width="600"/>
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/915eede0-b215-491c-8e61-cdab07f9751d" width="600"/>
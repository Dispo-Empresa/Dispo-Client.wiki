# Body

O layout de Body é o layout que compoe todo o sistema após o login, ele é dividido em 3 partes.

## Navbar

A navbar é a barra que fica no topo da página, ela serve para colocarmos algumas informações sobre o usuário, empresa ou filial.

## Sidebar

A sidebar é aonde vamos armazenar os módulos e submódulos do sistema.

### Como adicionar um novo módulo ou submódulo

Vá no caminho `layouts\body\sidebar\content\Itens`

**Ícones:** Para os ícones, podemos usar da biblioteca **React-icons**: https://react-icons.github.io/react-icons/

**Módulo padrão:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/c68260ff-abf2-499b-bc2a-016ae93194f1" width="350" />

**Módulo com Submódulo:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/74d6e2d1-8902-406f-a772-13fd31602375" width="350" />

## Footer

O footer serve para padronizar a página e dar um "fim" a ela, pode conter informações úteis com contato da empresa, links importantes e etc.

# Conteúdo

## ContentPage

**Esse é o layout usado para construir um conteúdo padrão**

Existe um padrão de conteúdo para ser criado, não quer dizer que sua tela não irá funcionar sem ele, mas para o sistema sempre seguir em uma mesma linha, foi criado um fomulário padrão para para armazenar os conteúdos dentro, pode armazenar desde fomulários de cadastros até onde sua imaginação puder chegar

O ideal é armazenar um conteúdo por ContentPage, para assim ficar mais organizado e padronizado

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/915eede0-b215-491c-8e61-cdab07f9751d" width="600"/>

**Segue implementação:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/6efd5a1d-8a01-4580-80aa-31b5d719d11e" width="500"/>

No `ContentPage` é possível criarmos um objeto para passarmos todos os parâmetros

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/8ffc58ff-a4af-43b8-97e2-c839195dfdfd" width="500" />

Neste cenário estamos passando um título para o conteúdo e os botões que queremos que apareçam, neste caso só tem o save, os outros botões são default do  `ContentPage`

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/eeb232d7-3af3-48f2-8471-86c26bebf649" width="700" />

# Formulários

## Registros

_buiding..._

## Visualizações

_buiding..._
# O que é o NPM?

O Node package Manager nada mais é que que um repositório que controla as bibliotecas de JavaScript, existem outros como yarn, porém neste caso vamos usar o npm.

# Principais comandos do npm

_**Obs:** Todos os comandos npm devem começar com o comando `npm`, exemplo `npm ls`_

* **install ou i** - _Instala alguma dependencia no projeto_
* **uninstall** - _Desinstala uma dependencia dno projeto_
* **list ou ls** - _Lista as dependecias do projeto_
* **start** - _Inicia uma instancia do projeto no navegador que estiver configurado_

## Flags ao instalar uma dependência

**--save** - Salva a dependências no arquivo `package.json` (Importante pois uma vez baixado não precisa ser instalado por outro dev)

**--force** - NPM bloqueia algumas dependências pois podem conflitar com outras, usando o force ele irá forçar a instalação.

# Rodando o projeto

## Instalando as dependências do projeto

Após o clone e abrir o projeto no vscode, abra um novo terminal:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/557005bd-1e74-405e-baed-f1a594f86523" width="500" />

Instale todas as dependências do projeto com `npm install` (poderá dar erro, se for o caso use o comando `npm install --force`):

_**Obs:** Na primeira vez instalando as dependências do projeto poderá demorar um pouco, pois são bastante bibliotecas._

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/43f82f3b-2799-4386-825e-a9e938fe416c" width="500# " />

## Iniciando o projeto

Você consegue configurar o navegador que quer usar no arquivo `launch.json` que está dentro da pasta `.vscode`

_**Obs:** Pode alterar sem medo, esse arquivo não é enviado ao git pois está configurado no `.gitignore`_

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/06c9fefe-1698-4b42-aeb1-d6d2990ab915" width="700" />

Após isso, basta rodar o comando `npm start` quer irá começar a começar o servidor de desenvolvimento

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/13c13be4-9667-4a59-a95d-214618bfcead" width="700" />

Caso não abra automaticamente no navegador, basta acessar pelo ip que aparecer no terminal, o padrão é o `3000 `e o `8080`

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/b457b89e-e471-4bdb-b9c6-a8242c5cb75b" width="400" />

# Instalando uma biblioteca

Caso você ache alguma biblioteca legal para usar no projeto, baixe ele com o seguinte comando:

`npm install {biblioteca} --force`

Por exemplo:

`npm install primereact --force`

_**Obs 1:** No site da biblioteca vai ter o comando para instalar, basta copiar e colar no terminal_

_**Obs 2:** Caso baixe a biblioteca e por algum motivo não irá usar, desinstale a biblioteca do projeto com o _`npm uninstall primereact --force` para não deixar o projeto cada vez mais pesado com bibliotecas instaladas que não estão sendo utilizadas__

# Parando o servidor de desenvolvimento

Para encerrar o servidor, basta ir no terminal e dar um `CTRL + C` e responder com `Y` na confirmação:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/65e35bba-a07f-49f6-bd32-28db0f818501" width="500" />

# Nomenclatura de branches

## Branches remotas

* Branch master: É a principal por enquanto e é a branch que deve ser apontada ao criar um pull request

* Branch Desenv: _Em breve_.

* Branch Release: _Em breve_.

## Branches epic's

**As branches epic devem ser criadas no seguinte padrão:**

_epic/PRXX-DescricaoDoDesenvolvimento_

Segue exemplo:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/9fb58ad9-b3d7-422e-adf8-f89298baf5b4" width="200" />

## Branches locais

É importante também termos padrões em nossas branches locais para conseguir manter a organização quando haver muitos pull requests em aberto

Padrões de branches locais:

* develop - _Um desenvolvimento grande, o primeiro pull request da nova funcionalidade_
* feature - _Uma melhoria feita em cima de uma develop_
* bugfix - _Uma correção ou pequena melhoria feita em cima de alguma feature ou develop_

**Segue o exemplo de uma branch de correção:**

bugfix/PRXX-CorrecaoAoClicarNoBotao

# Criando uma nova branch

Quando clonamos a main para nossos computadores, o projeto vai estar com o checkout na branch remota master, porém como trabalhamos com Pull Request, será necessário criar uma branch para cada desenvolvimento seu.

_**Obs**: Neste caso vamos usar o Git Tortoise por conta da praticidade, mas se preferir, faça por linha de comando que vai funcionar da mesma forma_

<br><br>
* **No caminho do projeto (se colocou na pasta padrão vai estar em _C:\Workbench\Visual studio code\Dispo-Web_) > Botão direito em um lugar vazio > Tortoise Git > Create Branch**<br><br>

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/b31f011c-c63e-46f5-bd57-9331313dda77" width="1000" />

<br><br>
* **Após a a tela do Tortoise abrir, preencha o nome da branch seguindo o padrão de nomenclatura de branches e no segundo quadrando é aonde vamos apontar da onde que a nossa nova branch deve se basear, opte sempre por escolher a branch remota do servidor pois vai ser a mais atualizada** <br><br>

_**Obs:** O terceiro e quarto quadrante não nos importa muito, talvez você irá querer alterar a opção **Switch to new branch** pois caso ela seja marcada, vai fazer o checkout automático para a nova branch assim que finalizar a criação da mesma_

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/ea709f80-6ff9-46e2-acdf-8608c8e64b98" width="400" /><br><br>

Caso a **Flag Track** esteja marcada, **não ira criar um pull request quando der o push** pois vai subir direto na branch na qual foi baseada.

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/02b14714-1ea2-4330-b8b2-661a238008e2" width="400" />

* **Após isso a branch será criada localmente com sucesso e você já pode dar o checkout nela ou se caso a opção Switch to new branch já estivesse marcada como é o caso da print você já pode começar a codar**

## Checkout

**Para dar checkout em uma branch basta ir no mesmo caminho e clicar em Switch/Checkout**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/b8e9e668-eb06-4e32-8292-b3f66f2c5e49" width="400" /><br><br>

Basta escolher a branch que deseja dar checkout e clicar em Ok

_**Obs:** Caso queira visualizar de uma melhor forma todas as branches, clique no botão com 3 pontos, irá abrir uma tela mostrando todas as branches remotas e locais separadas por nomenclatura_

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/48af0263-e72c-4dc0-af05-d725e89393c4" width="400" /><br><br>
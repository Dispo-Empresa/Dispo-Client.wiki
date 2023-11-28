# Como configurar o modo edição

**Documento para download:** [Documentação modo edição.odt](https://github.com/Dispo-Empresa/Dispo-Client/files/13492534/Documentacao.modo.edicao.odt)

1 - Todas as telas de cadsastro precisam seguir um padrão: Card, QueryCard e RegisterCard. Exemplo abaixo.

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/518b1e52-5c2f-497e-b37e-b8bb2e5f5635)
 
2 - Todas as telas vão ter que implementar seus contextos e todas vão herdas do contexto abstrato. Se precisar ver melhor de ZOOM na imagem.

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/8cf9b967-8f53-441f-b960-9205d595172e)
 
Nessa imagem acima eu criei um contexto de produto contextProduct a linha 11 vai ser um ctrl + c + ctrl + V pra qualquer contexto. Então se for criar um contexto para ordem de compra a linha 11 seria exatamente igual na ordem de compra.
 
![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/22a504cd-3b73-4acd-b3b1-0a93d2a18973)

O mesmo vale para o value na linha 56 vai ser padrão para qualquer contexto.
A única coisa que vai ser diferente é o formik que cada contexto terá o seu já que são campos diferentes.

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/3a058d93-1b04-4bd1-9053-567fa0853785)

OBS: Não pode esquecer de fazer essa condição acima, é assim que o contexto determina qual API chamar se vai ser edição ou cadastro.
3 - Como usar
3.1 - Primeiro na tela Card ex: ProductCard, PurchaseOrderCard, MovimentationCard.

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/366295c4-2af1-44ba-bd86-fee751f6ec51)

É de EXTREMA importância que o RegisterCard esteja dentro dos dois contextos como na imagem, pelo contexto abstrato e pelo contexto específico de cada tela. 
OBS: Apartir dessa mudança vai ser necessário passar como parâmetro para os RegisterCard o isEdit = False para cadastro.
OBS2: O QueryCard NÃO PODE SER ENVOLVIDO PELOS CONTEXTOS. Pois isso causa loop infinito.

3.2 - QueryCard
Agora vamos ver como configurar seu QueryCard, todos eles vão precisar ter a configuração como na imagem abaixo: 

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/0a3c292a-3e39-4d34-91a1-85f9c5178fcc)

No seu dataTable coloque essas propriedades:
 
![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/a01a17bd-c098-4015-99ff-088b057074a7)

Abaixo do seu DataTable é onde vamos chamar o Modal dessa forma:

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/f29d1937-b957-4491-95a5-1344ba8a6c96)
 
4 - Configurando o RegisterCard
Primeiro todo registerCard vai ter que possuir essas constantes e essas props na função:

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/415c5669-cf37-4371-b61f-b4360c56457c)

Segundo conforme a imagem abaixo o quadrado vermelho serve para dizer para tela de registro se ela está editando ou cadastrando e o quadrado laranja serve para preencher o MODAL com as informações da linha que o usuário clicou.

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/ec3c9030-51bc-46ba-94f0-13e715894854)

Apatir de agora todo register panel de cadastro vai ter que possuir um hideSaveButton recebendo o readOnly e todo fomrik vai possuir ? na frente para evitar erros de objeto nulo, pois os contextos tem delay de poucos segundos.

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/0c393d5e-1a35-466c-9679-936f2193d76c)

E apartir de agora TODOS OS CAMPOS vão possuir essa nova propriedade: 
 
![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/656b5a91-d8df-4dda-93af-cd5b37a7eee7)

Pronto feito isso está tudo pronto para usar o modo edição






































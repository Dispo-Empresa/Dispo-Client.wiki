# O que é o DAP?

O DAP é uma convenção feita para padronizar as API's do Dispo, tanto as chamadas quanto para as implementações.

<a href="https://axios-http.com/ptbr/docs/intro">Documentação AXIOS para o react</a>

**Wiki do DAP para fazer uma API**

<a href="https://github.com/Dispo-Empresa/Dispo-Service/wiki/DAP-%E2%80%90-Dispo-Api-Patter">DAP no .NET</a>

# Chamando uma API

**Imports:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/744318fa-8d35-4bd8-bf97-2e03ccad764f" width="500px" />

Fazendo a chamadada de um GET e usando os retornos do API_RESPONSE

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/dae62055-2bcf-4cfb-b55c-9a0be7b15db2" width="800px" />

## Requisição GET através de Hook useFetch

Podemos usar o useFetch no começo do componente para obter várias coisas, como por exemplo opções para um input de Select, registros para uma datatable e várias outras coisas.

**Imports**

![image](https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/5c627a1a-f461-4fc2-8922-c09b7ca8370e)

**Fazendo uma chamada através do useFetch**

O useFetch retorna os seguintes estados:

****data:** Conteúdo retornado na resposta da API através do objeto API_RESPONSE**

****loading:** Booleano que indica true quando a API ainda está em processamento**

****error:** Objeto de erro em caso de falha na requisição**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/eacc90b8-d6c7-40db-b13d-70004ff3472c" width="500px" />

Os parâmetros do useFetch são os mesmos do método get convencional.

Parâmetro 1: Endpoint

Parâmetro 2: Parâmetros do endpoint, caso tenha apenas 1 passa direto, caso tenha mais faça da seguinte forma:

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/032567bb-22c6-47e7-851c-068e084eb553" width="400px" />

## Adicionando um novo endpoint

Em um contexto de desenvolvimento de API, um endpoint é um URL específico em que as solicitações podem ser feitas para interagir com o serviço ou aplicativo subjacente. Os endpoints são usados para executar operações específicas, como recuperar dados, enviar dados, atualizar informações ou excluir recursos.

`src/data/constants/endpoints.js`

O padrão para os endpoints seguem o padrão de controllers no c#

Exemplo:

* **teste**: Nome do Controller
* **getAll**: Nome da Action/Método
* **"teste/getAll"**: Rota configurada

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/c3dfdf98-48b6-4a7f-af5b-9e7467c6bf67" width="400px" />

## Chamadas de métodos HTTP

Para as chamadas de API temos os métodos get, post, put e remove que estão localizados no seguinte caminho:

`src/services/methods.js`

_**Obs:** Tem que ser remove pois a palavra "delete" é uma palavra restrita do javascript e não pode ser usada como nome de varíavel/constante ou qualquer coisa do tipo._

No caso de parametros passados por body a variável deve ser da seguinte forma:

`var data = {
  campo: valor
  ...
}`

Os endpoints devem ser passados através das constantes definidas no arquivo endpoints.js.

Quando for passar algum id como parametro para um get, put ou remove, pode ser passado diretamente, porém quando existir mais de um parâmetro deve ser passado no seguinte padrão:

`[
  { key: "campo1", value: valorCampo1 },
  { key: "campo2", value: valorCampo2 },
]`

### Exemplos usados na imagem:

* **responseGetAll**: Get sem parâmetros deve ser chamado apenas com o endpoint
* **responseGetId**: Get com apenas um parâmetro sendo ele o Id
* **responseGetParameters**: Get com mais de um parâmetro
* **responsePost**: Post com um objeto sendo enviado no body
* **responsePut**: Put com o id sendo passado como parâmetro e um objeto no body
* **responseRemove**: Delete com o id sendo enviado como parâmetro

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/cde56174-bc98-46a5-8c41-58ecff5c3f14" width="400px" />

## Métodos HTTP

### POST

**Objeto a ser passado como parâmetro para o body**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/2ee389cf-8e97-4b30-94fd-732e294d3b14" width="300px" /> <br>

**Parâmetros: (endpoint, data)**
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/cb8b4b3c-0022-4dfa-b5d1-dbeb8140d26d" width="400px" />

### GET

**Exemplos de Get's**

1. Sem parâmetros

2. Por Id

3. Com dois ou mais parâmetros

**Parâmetros: (endpoint, parameters)**
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/7b841391-5268-4167-80a3-6481930d14ec" width="300px" />

### PUT

**Parâmetros: (endpoint, id, data)**
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/bcf22dda-5f80-4179-80c8-e71370b8ed22" width="500px" />

### DELETE

**Parâmetros: (endpoint, id)**
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/c4bb6e72-84f4-478f-adf3-ab36da4955bb" width="500px" />

## Configurações e chamada de API

* A **base da URL** por enquanto é o localhost
* O **timeout** configurado é de 10 segundos
* **Content-Type** é configurado como json, ou seja, a informação enviada/recebida é tratada como json
* **Authorization** é configurado pelo token obtido no login do usuário, a cada requisição esse token é obtido novamente, ou seja, caso ele expire, não vai ser possível fazer a requisição.

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/ed7aebf6-e86f-4375-8095-3dcbc1202069" width="400px" />

## Retornos de API

Esse é o seguinte objeto de resposta para as **API's**, ele segue o padrão de resposta do c# com o **ResponseModelBuilder**

O padrão para respostas das API's seguem o padrão do axios.

<a href="https://axios-http.com/ptbr/docs/res_schema">Documentação AXIOS sobre esquema de respostas</a> <br>
<a href="https://axios-http.com/ptbr/docs/handling_errors">Documentação AXIOS sobre manipulação dos erros</a>

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/0701f6f0-326c-4401-8c12-e466412b2fa7" width="800px" />

**Em caso de sucesso na requisição:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/484dd08b-101b-4a18-b34f-ec3e695e19f7" width="300px" />

**Em caso de erro na requisição:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/b4044798-d764-420d-9073-7c57b20f9d5a" width="400px" />

**Usando os retornos:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/dae62055-2bcf-4cfb-b55c-9a0be7b15db2" width="800px" />

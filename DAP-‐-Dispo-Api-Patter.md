# Como aplicar o Dispo Api Pattern no react?

O DAP é uma convenção feita para padronizar as API's do Dispo, tanto as chamadas quanto para as implementações.

<a href="https://developers.google.com/search/docs/crawling-indexing/url-structure?hl=en&visit_id=638247219391604556-2913092254&rd=1">Padrão de URL usado</a>

<a href="https://axios-http.com/ptbr/docs/intro">Documentação AXIOS para o react</a>

## Annotations usados

### Métodos HTTP

`[HttpGet]` <br>
`[HttpPost]` <br>
`[HttpPut]` <br>
`[HttpDelete]`

### Rota

`[Route("")]`

### Necessita token para fazer a requisição

`[Authorize]`

### Não necessita token para fazer a requisição

`[AllowAnonymous]`

### Necessita ser a role especificada para fazer a requisição

`[Authorize(Roles = "")]`

## Adicionando um novo endpoint

`src/data/constants/endpoints.js`

O padrão para os endpoints seguem o padrão de controllers no c#

Exemplo:

* **teste**: Nome do Controller
* **getAll**: Nome da Action/Método
* **"teste/getAll"**: Rota configurada

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/c3dfdf98-48b6-4a7f-af5b-9e7467c6bf67" width="400px" />

A rota do controller deve ter o final com o nome do controller em minúsculo

**Exemplo:** O nome do controller é **TesteController**, a rota fica **[Route("/api/v1/teste")]**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/8924dad9-8372-4705-8e88-232f0da63060" width="400px" />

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

**Exemplos usados na imagem:**

* **responseGetAll**: Get sem parâmetros deve ser chamado apenas com o endpoint
* **responseGetId**: Get com apenas um parâmetro sendo ele o Id
* **responseGetParameters**: Get com mais de um parâmetro
* **responsePost**: Post com um objeto sendo enviado no body
* **responsePut**: Put com o id sendo passado como parâmetro e um objeto no body
* **responseRemove**: Delete com o id sendo enviado como parâmetro

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/cde56174-bc98-46a5-8c41-58ecff5c3f14" width="400px" />

### POST

**Objeto a ser passado como parâmetro para o body**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/2ee389cf-8e97-4b30-94fd-732e294d3b14" width="300px" />

**Exemplo de método POST no c#, o parâmetro deve ter o [FromBody] para a api identificar que ele vai vir do body e não de outro lugar, como na rota ou algo do tipo**

**Chamada:**

**Parâmetros: (endpoint, data)**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/e495ba52-63d4-4f1b-ae0c-bcd6111de463" width="500px" />

**Chamada:**

**Parâmetros: (endpoint, data)**
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/cb8b4b3c-0022-4dfa-b5d1-dbeb8140d26d" width="300px" />

**Dto de exemplo:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/1b6ad31f-fc9d-462b-bbcd-5c5d6a10efe5" width="300px" />

### GET

**Exemplos de Get's**

1. Sem parâmetros

2. Por Id

3. Com dois ou mais parâmetros

**Chamada:**

**Parâmetros: (endpoint, parameters)**
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/7b841391-5268-4167-80a3-6481930d14ec" width="300px" />

### PUT

**Chamada:**

**Parâmetros: (endpoint, id, data)**
<br>
<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/bcf22dda-5f80-4179-80c8-e71370b8ed22" width="500px" />

### DELETE

**Chamada:**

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

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/0701f6f0-326c-4401-8c12-e466412b2fa7" width="800px" />

**Em caso de sucesso na requisição:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/484dd08b-101b-4a18-b34f-ec3e695e19f7" width="300px" />

**Em caso de erro na requisição:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/b4044798-d764-420d-9073-7c57b20f9d5a" width="400px" />

**ResponseModelBuilder:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/96d984b3-a104-4732-8cc2-74124c78fa57" width="400px" />

**Exemplo de resposta:**

<img src="https://github.com/Dispo-Empresa/Dispo-Client/assets/70355394/04ac18c7-aac9-4b2d-acfd-ef934df4d955" width="700px" />

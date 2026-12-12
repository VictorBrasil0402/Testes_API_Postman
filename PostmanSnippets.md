# Postman Snippets

Coleção de padrões, exemplos e boas práticas para automação de testes de APIs utilizando Postman.

---

# 1. Autenticação

## 1.1 Autenticação Baseada em Token

### Objetivo

Realizar autenticação em APIs que retornam um token simples após o login.

### Quando utilizar

* APIs que retornam um token de autenticação.
* APIs que utilizam Cookie ou Header para autenticação.

### Enviar credenciais

**Body**

```json
{
    "username": "admin",
    "password": "password123"
}
```

### Salvar o token

**Post-response**

```javascript
const responseJSON = pm.response.json();

pm.environment.set("authToken", responseJSON.token);
```

### Utilizar o token

Dependendo da API, o token pode ser enviado em locais diferentes.

Exemplo utilizando Cookie:

| Campo  | Valor               |
| ------ | ------------------- |
| Cookie | token={{authToken}} |

Algumas APIs utilizam o header **Authorization** em vez de **Cookie**. Consulte sempre a documentação da API.

---

## 1.2 Autenticação Baseada em JWT (JSON Web Token)

### Objetivo

Realizar login utilizando JWT e armazenar o token em uma variável de ambiente.

### Quando utilizar

* APIs protegidas por JWT.
* APIs que utilizam Authorization Bearer Token.

### Observação

A API ServeRest retorna o token já com o prefixo **Bearer**.

Em muitas APIs reais esse prefixo não faz parte da resposta e deve ser acrescentado apenas durante a autenticação.

### Realizar login

**Body**

```json
{
    "email": "usuarioadm@test.com",
    "password": "12345678s$"
}
```

### Salvar o token

**Post-response**

```javascript
const responseJSON = pm.response.json();

const token = responseJSON.authorization
    .replace("Bearer ", "")
    .trim();

pm.environment.set("token", token);
```

### Utilizar o token

Na aba **Authorization**:

| Campo     | Valor        |
| --------- | ------------ |
| Auth Type | Bearer Token |
| Token     | {{token}}    |

O Postman adicionará automaticamente:

```
Authorization: Bearer {{token}}
```

---

# 2. Testes Positivos

## 2.1 Pesquisar Recursos

### Verificar Existência (some())

### Objetivo

Verificar se existe pelo menos um recurso que satisfaça uma condição.

### Quando utilizar

* Validar que um recurso criado foi localizado.
* Confirmar que um registro está presente em uma lista retornada pela API.
* Validar consultas filtradas.

### Exemplo de endpoint

```
GET {{baseUrl}}/booking?firstname={{firstName}}&lastname={{lastName}}
```

### Exemplo de resposta

```json
[
    {
        "bookingid": 1542
    },
    {
        "bookingid": 1876
    }
]
```

### Teste

```javascript
pm.test("Reserva com ID Correto", function () {

    const bookingId = Number(pm.environment.get("bookingId"));

    const bookingResult = responseJSON.some(
        booking => booking.bookingid === bookingId
    );

    pm.expect(bookingResult).to.be.true;

});
```

### Método utilizado

* `some()` → verifica se pelo menos um elemento atende à condição.

---

## 2.2 Validar Coleções

### Response Body do Tipo Array com Campo Simples

### Quando utilizar

Quando a resposta da API é um array de objetos e deseja validar que todos possuem o mesmo valor para um campo específico.

### Exemplo de resposta

```json
[
    {
        "id": 12,
        "name": "Dog",
        "status": "available"
    },
    {
        "id": 35,
        "name": "Cat",
        "status": "available"
    }
]
```

### Massa de dados

```json
[
    {
        "petStatus": "available"
    },
    {
        "petStatus": "pending"
    },
    {
        "petStatus": "sold"
    }
]
```

### Teste

```javascript
pm.test("Todos os Pets Possuem o Status Correto", function () {

    const petStatusResult = responseJSON.every(
        pet => pet.status === pm.iterationData.get("petStatus")
    );

    pm.expect(petStatusResult).to.be.true;

});
```

### Método utilizado

* `every()` → verifica se todos os elementos atendem à condição.

---

### Response Body do Tipo Array com Campo Inserido em Outro Array

### Quando utilizar

Quando cada objeto da resposta possui outro array interno e é necessário validar algum elemento desse array.

### Exemplo de resposta

```json
[
    {
        "name": "Dog",
        "tags": [
            {
                "id": 1,
                "name": "vaccinated"
            },
            {
                "id": 2,
                "name": "bathed"
            }
        ]
    }
]
```

### Massa de dados

```json
[
    {
        "petTag": "vaccinated"
    },
    {
        "petTag": "bathed"
    }
]
```

### Teste

```javascript
pm.test("Todos os Pets Possuem Tag Correta", function () {

    const expectedTag = pm.iterationData.get("petTag");

    responseJSON.forEach(pet => {

        const petTags = pet.tags.map(tag => tag.name);

        pm.expect(petTags).to.include(expectedTag);

    });

});
```

### Métodos utilizados

* `forEach()` → percorre todos os objetos retornados.
* `map()` → extrai apenas o atributo desejado.
* `include()` → verifica se o valor esperado está presente no array.

---

## 2.3 Recuperar Dados da Requisição

### Objetivo

Ler o corpo da requisição enviada pelo Postman para reutilizar valores em testes posteriores.

### Quando utilizar

* Comparar dados enviados com dados retornados pela API.
* Salvar identificadores para validações futuras.
* Evitar duplicação de valores.
* Reutilizar valores gerados dinamicamente (Faker, DDT ou variáveis).

### Converter o Body para Objeto JavaScript

```javascript
const requestBody = JSON.parse(pm.request.body.raw);
```

Após a conversão, os campos podem ser acessados normalmente.

---

### Exemplo 1 — Body Simples

**Body enviado**

```json
{
    "nome": "Notebook",
    "preco": 3500
}
```

```javascript
const requestBody = JSON.parse(pm.request.body.raw);

pm.environment.set("productName", requestBody.nome);

pm.environment.set("productPrice", requestBody.preco);
```

---

### Exemplo 2 — Body com Array

**Body enviado**

```json
{
    "produtos": [
        {
            "idProduto": "WlYkQqj5UHKxavp4",
            "quantidade": 2
        },
        {
            "idProduto": "a8W3xpwLXe1sM7Tp",
            "quantidade": 5
        }
    ]
}
```

```javascript
const requestBody = JSON.parse(pm.request.body.raw);

pm.environment.set(
    "cartQuantity1",
    requestBody.produtos[0].quantidade
);

pm.environment.set(
    "cartQuantity2",
    requestBody.produtos[1].quantidade
);
```

### Observações

* `pm.request.body.raw` retorna o body como texto (String).
* `JSON.parse()` converte o texto em um objeto JavaScript.
* Após a conversão, os campos podem ser acessados normalmente (`objeto.campo` ou `objeto.array[0].campo`).

---

# 3. Testes Negativos

Os testes negativos frequentemente utilizam **Data Driven Testing (DDT)** para executar diversos cenários variando apenas alguns valores da requisição.

Os exemplos abaixo apresentam três padrões de implementação, do mais simples ao mais completo.

---

## 3.1 Data Driven (DDT)

### DDT Simples

### Objetivo

Executar vários cenários alterando apenas o conteúdo enviado na requisição.

### Quando utilizar

* Login inválido.
* Filtros de pesquisa.
* Campos obrigatórios.
* Qualquer cenário em que o body muda completamente entre as iterações.

### Estrutura da massa

```javascript
var data = [

    {
        email: "usuario@email.com",
        password: "123456"
    },

    {
        email: "admin@email.com",
        password: "senhaErrada"
    }

];
```

### Configuração da iteração (Pre-request)

```javascript
if (pm.environment.get("ddt_index") === undefined ||
    pm.environment.get("ddt_index") === null) {

    pm.environment.set("ddt_index", 0);

}

const index = parseInt(pm.environment.get("ddt_index"));

pm.environment.set("requestBody", JSON.stringify(data[index]));

pm.environment.set("ddt_total", data.length);
```

### Body

```json
{{requestBody}}
```

### Controle das iterações (Post-response)

```javascript
const index = parseInt(pm.environment.get("ddt_index"));

const total = parseInt(pm.environment.get("ddt_total"));

if (index + 1 < total) {

    pm.environment.set("ddt_index", index + 1);

    pm.execution.setNextRequest(pm.info.requestName);

} else {

    pm.environment.unset("ddt_index");

    pm.environment.unset("ddt_total");

}
```

---

### DDT com Validação de Campos

### Objetivo

Executar vários cenários validando mensagens específicas retornadas pela API.

### Quando utilizar

* Validação de tipos.
* Campos obrigatórios.
* Regras de negócio.
* Mensagens específicas de erro.

### Estrutura da massa

```javascript
var data = [

{

    body: {

        nome: 123,
        email: "mauricio.aguiar319@live.com",
        password: "YD_jaWlj",
        administrador: "true"

    },

    expectedField: "nome",

    expectedMessage: "nome deve ser uma string"

},

{

    body: {

        nome: "Joel de Souza Macedo",
        email: "email@",
        password: "g58Dgcj+",
        administrador: "true"

    },

    expectedField: "email",

    expectedMessage: "email deve ser um email válido"

}

];
```

### Configuração da iteração

```javascript
const index = parseInt(pm.environment.get("ddt_index"));

pm.environment.set("requestBody", JSON.stringify(data[index].body));

pm.environment.set("expectedField", data[index].expectedField);

pm.environment.set("expectedMessage", data[index].expectedMessage);

pm.environment.set("ddt_total", data.length);
```

### Body

```json
{{requestBody}}
```

### Validação

```javascript
pm.test("Campo Validado Corretamente", function(){

    pm.expect(
        responseJSON[pm.environment.get("expectedField")]
    ).to.eql(
        pm.environment.get("expectedMessage")
    );

});
```

### Controle das iterações

Utiliza o mesmo padrão apresentado no DDT Simples.

---

### DDT com Body Montado Separadamente

### Objetivo

Executar cenários em que apenas parte da requisição muda entre as iterações.

### Quando utilizar

Sempre que o body depender de recursos criados anteriormente, como:

* Produto
* Usuário
* Reserva
* Carrinho
* Pedido

### Estrutura da massa

```javascript
var data = [

{

    quantidade: 4.3,

    expectedField: "produtos[0].quantidade",

    expectedMessage: "produtos[0].quantidade deve ser um inteiro"

},

{

    quantidade: -1,

    expectedField: "produtos[0].quantidade",

    expectedMessage: "produtos[0].quantidade deve ser um número positivo"

}

];
```

### Construção do Body

```javascript
const body = {

    produtos: [

        {

            idProduto: pm.environment.get("produtoId"),

            quantidade: data[index].quantidade

        }

    ]

};
```

### Configuração da iteração

```javascript
pm.environment.set("requestBody", JSON.stringify(body));

pm.environment.set("expectedField", data[index].expectedField);

pm.environment.set("expectedMessage", data[index].expectedMessage);

pm.environment.set("ddt_total", data.length);
```

A principal diferença desse padrão é que o **body** é montado separadamente utilizando dados obtidos durante o setup.

---

## 3.2 Setup utilizando pm.sendRequest()

### Objetivo

Criar automaticamente os recursos necessários antes da execução do teste principal.

### Quando utilizar

* Criar usuários.
* Criar produtos.
* Criar reservas.
* Criar carrinhos.
* Criar qualquer recurso temporário utilizado apenas pelo teste.

### Exemplo

```javascript
const user = {

    nome: pm.variables.replaceIn("{{$randomFullName}}"),

    email: pm.variables.replaceIn("{{$randomEmail}}"),

    password: pm.variables.replaceIn("{{$randomPassword}}"),

    administrador: "true"

};

const request = {

    method: "POST",

    url: pm.variables.get("baseUrl") + "/usuarios",

    header: {

        "Content-Type": "application/json"

    },

    body: {

        mode: "raw",

        raw: JSON.stringify(user)

    }

};

pm.sendRequest(request, (err, res) => {

    if (err) {

        console.log(err);

        return;

    }

    if (res.code !== 201) {

        throw new Error("Não foi possível criar o usuário.");

    }

});
```

Caso seja necessário reutilizar os dados criados posteriormente, basta armazená-los em variáveis de ambiente.

```javascript
const responseData = res.json();

pm.environment.set("usuarioId", responseData._id);
```

Também é possível salvar valores enviados na própria requisição.

```javascript
pm.environment.set("duplicateEmail", user.email);

pm.environment.set("duplicatePassword", user.password);
```

---

## 3.3 Teardown

### Objetivo

Excluir automaticamente os recursos criados durante o setup.

### Quando utilizar

Sempre que o teste criar informações temporárias.

### Exemplos

* Excluir usuário.
* Excluir produto.
* Excluir carrinho.
* Excluir reserva.

O teardown evita interferência entre execuções e mantém o ambiente limpo.

---

## 3.4 Controle das Iterações

Todos os padrões apresentados utilizam o mesmo mecanismo para controlar a execução do Data Driven.

### Variáveis utilizadas

| Variável        | Finalidade                                 |
| --------------- | ------------------------------------------ |
| ddt_index       | Controla a posição atual da massa de dados |
| ddt_total       | Quantidade total de cenários               |
| requestBody     | Body enviado pela requisição               |
| expectedField   | Campo esperado para validação              |
| expectedMessage | Mensagem esperada                          |

### Fluxo

```text
Inicializar índice
        ↓
Montar Body
        ↓
Executar Request
        ↓
Validar Resposta
        ↓
Incrementar índice
        ↓
Ainda existem cenários?

Sim → Executar novamente

Não → Remover variáveis e finalizar
```

### Observação

Embora os três padrões de DDT possuam estruturas diferentes, todos compartilham o mesmo mecanismo de controle das iterações. A principal diferença entre eles está na forma como o body da requisição é construído e nas validações realizadas após a resposta da API.

---

## 3.5 Controle por Iteração do Runner (`pm.info.iteration` e `pm.info.iterationCount`)

### Objetivo

Executar o setup apenas na primeira iteração, manter os recursos disponíveis nas demais iterações e rodar o teardown e a limpeza de variáveis apenas na última iteração de um Data Driven via Collection Runner ou CLI.

### Quando utilizar

* Executar vários cenários de consulta ou filtro sobre os mesmos recursos criados no setup.
* Evitar recriar e excluir os mesmos registros em todas as linhas do arquivo de dados.
* Remover variáveis temporárias do environment somente ao concluir a última iteração.

### Variáveis e métodos nativos utilizados

| Variável / Método               | Finalidade                                                   |
| ------------------------------- | ------------------------------------------------------------ |
| `pm.info.iteration`             | Índice da iteração atual (começa em 0).                      |
| `pm.info.iterationCount`        | Total de iterações da execução atual.                        |
| `pm.execution.skipRequest()`    | Ignora o envio da requisição e o Post-response na iteração.  |
| `pm.environment.unset("var")`   | Remove uma variável temporária do ambiente após o uso.       |

### Setup apenas na primeira iteração

**Pre-request**

```javascript
if (pm.info.iteration > 0) {
    pm.execution.skipRequest();
    return;
}

const randomEmail = pm.variables.replaceIn("{{$randomEmail}}");

pm.environment.set("randomEmail1", randomEmail);
pm.variables.set("setupNome", "John Doe");
pm.variables.set("setupPassword", "769261");
pm.variables.set("setupAdmin", "true");
```

### Teardown apenas na última iteração

**Pre-request do DELETE**

```javascript
const isLastIteration = pm.info.iteration === (pm.info.iterationCount - 1);

if (!isLastIteration) {
    pm.execution.skipRequest();
}
```

### Exclusão das variáveis no último DELETE

Coloque a limpeza no Post-response da última requisição de exclusão (ex.: `Excluir usuário3`), após a validação da resposta do DELETE.

**Post-response**

```javascript
if (pm.info.iteration === (pm.info.iterationCount - 1)) {
    const varsToClean = [
        "user1Id",
        "user2Id",
        "user3Id",
        "randomEmail1",
        "randomEmail2",
        "randomEmail3"
    ];

    varsToClean.forEach((key) => pm.environment.unset(key));
}
```

### Observações

* `pm.info.iteration` começa em 0 (0, 1, 2 em uma massa de 3 linhas), enquanto `pm.info.iterationCount` retorna o total (3). Por isso, a última iteração é `pm.info.iterationCount - 1`.
* `pm.execution.skipRequest()` também impede a execução do Post-response da requisição ignorada, evitando a sobrescrita de IDs em iterações posteriores.
* A limpeza das variáveis fica no Post-response (e não no Pre-request) para que `{{user3Id}}` continue disponível durante o envio do último DELETE.

---

## 3.6 Query String Dinâmica via URLSearchParams (`pm.iterationData` e `pm.request.url.query`)

### Objetivo

Montar parâmetros de consulta (query params) de forma limpa a partir de uma string armazenada na massa de dados (`queryString`), evitando duplicidade entre iterações e caracteres `=` extras na URL final.

### Quando utilizar

* Cenários de busca, filtros ou consultas negativas/inválidas orientados por massa (JSON), com um ou múltiplos parâmetros na query string.
* Evitar a interpolação direta de `?{{queryString}}` na barra de URL quando o Postman interpreta ou serializa os parâmetros de forma inconsistente entre linhas da massa.

### Requisição base

```http
GET {{baseUrl}}/usuarios
```

### Implementação

**Pre-request**

```javascript
const rawQuery = pm.iterationData.get("queryString") || "";
const params = new URLSearchParams(rawQuery);

// Remove query params anteriores para evitar duplicidade entre iterações
pm.request.url.query.clear();

params.forEach((value, key) => {
    pm.request.url.query.add({
        key: key,
        value: value
    });
});
```

### Como funciona

* **Leitura da massa:** `pm.iterationData.get("queryString") || ""` obtém o valor da coluna/chave `queryString` da linha atual (ou uma string vazia se ela não existir ou estiver vazia).
* **Separação dos pares chave=valor:** `new URLSearchParams(rawQuery)` interpreta strings com um único filtro (ex.: `"email=usuario_010@teste.com"`) ou vários filtros separados por `&` (ex.: `"_id=...&nome=...&email=...&administrador=true"`).
* **Limpeza prévia:** `pm.request.url.query.clear()` apaga os query params adicionados na iteração anterior antes de montar os da linha atual.
* **Adição estruturada:** `params.forEach(...)` insere cada par `{ key, value }` em `pm.request.url.query`, garantindo URLs limpas, sem `=` sobrando.
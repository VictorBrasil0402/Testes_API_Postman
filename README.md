# Projetos de Testes de API com Postman

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white&style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript\&logoColor=black\&style=flat-square)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman\&logoColor=white\&style=flat-square)


Este repositório foi desenvolvido com foco em estudos de automação de testes de APIs utilizando Postman, explorando desde cenários básicos até recursos mais avançados, como Data-Driven Testing, autenticação, validação de contratos e criação automática de dados para execução dos testes.

O objetivo é consolidar boas práticas de organização, reutilização de código e construção de coleções de testes de fácil manutenção.

---

## 📁 Estrutura do Repositório

```
.
├── Booker/
├── PetStore/
├── ServeRest/
├── .gitignore
├── PostmanSnippets.md
└── README.md

```

---

## 🔧 Pré-requisitos

Para executar as coleções deste repositório, você vai precisar de:

- **Postman** (para importar, editar e explorar as coleções e environments)
- **Postman CLI** (para execução via linha de comando e integração com CI/CD)
- **Postman API Key** (necessária para autenticar a CLI e executar coleções hospedadas no Postman Cloud)

### Instalação do Postman CLI

- **Linux / WSL:**
  ```
  curl -o- "[https://dl-cli.pstmn.io/install/linux64.sh](https://dl-cli.pstmn.io/install/linux64.sh)" | sh
  ```

- **Windows (PowerShell):**
  ```
  powershell.exe -NoProfile -InputFormat None -ExecutionPolicy AllSigned -Command "[System.Net.ServicePointManager]::SecurityProtocol = 3072; iex ((New-Object System.Net.WebClient).DownloadString('[https://dl-cli.pstmn.io/install/win64.ps1](https://dl-cli.pstmn.io/install/win64.ps1)'))"
  ```

---

## 🔵 Recursos e Conceitos Comuns

* CRUD das entidades da API (usuários, produtos, etc.)
* Testes positivos e negativos
* Data-Driven Testing (DDT)
* Autenticação (baseada em token simples e JWT)
* Validação de Status Codes e Schemas (JSON Schema Validation)
* Encadeamento e preparação de requisições com `pm.sendRequest()`
* Scripts de Pre-request e Post-response
* Variáveis de Ambiente e Variáveis Dinâmicas

### 🔹Booker

Projeto de testes automatizados para a API **Restful Booker**.

Particularidades deste projeto:

* CRUD completo e listagem de reservas
* Autenticação simples via token

---

### 🔹PetStore

Projeto de testes automatizados para a API **Swagger PetStore**.

Particularidades deste projeto:

* CRUD de Usuários e Pets
* Filtros de pesquisa por status/categoria

---

### 🔹ServeRest

Projeto de testes automatizados para a API **ServeRest**.

Particularidades deste projeto:

* CRUD de usuários e produtos
* Fluxo de Carrinho, com setup e teardown de itens
* Autenticação via JWT
* Validação de regras de negócio específicas da API

---

### 📄 PostmanSnippets.md

Guia de consulta contendo padrões reutilizáveis desenvolvidos durante os projetos.

Conteúdo atual:

* Autenticação por Token
* Autenticação JWT
* Validação de coleções
* Pesquisa de recursos
* Query String dinâmica com URLSearchParams e pm.request.url.query
* Recuperação de dados da requisição
* Data-Driven Testing (DDT)
* Setup utilizando `pm.sendRequest()`
* Controle de iterações
* Boas práticas para automação no Postman

---

### ▶️ Como Executar

**Via Postman (Interface Gráfica)**

1. Clone este repositório.

2. Importe a Collection e o Environment desejados (ou acesse o workspace compartilhado).

3. Configure a variável baseUrl, quando necessário.

4. Execute a Collection ou pasta desejada utilizando o Collection Runner (anexando o arquivo .json de massa de dados quando aplicável).

**Via Postman CLI (Linha de Comando)**

1. Clone este repositório e acesse a pasta raiz do projeto.

2. Autentique o Postman CLI utilizando sua chave de API:

```
postman login --with-api-key <SUA_POSTMAN_API_KEY>
```

3. Execute uma pasta específica da Collection apontando para o Environment e, quando houver, para a massa de dados externa:

```
postman collection run <COLLECTION_ID> -e <ENVIRONMENT_ID> -i "<NOME_DA_PASTA>" -d "./<API>/data/<ARQUIVO_MASSA>.json"
```

## 🔄 Integração Contínua (CI)

O repositório utiliza **GitHub Actions** para executar os testes automatizados de API via **Postman CLI** em um `self-hosted runner` Linux, com execução modular por domínio e massa de dados externa.

### Workflow
- `arquivo.yml` (ou o nome definitivo do workflow): executa as suítes das APIs **PetStore**, **Restful-Booker** e **ServeRest** segmentadas por pastas (`-i`) e massas de dados (`-d`).

A execução contempla a autenticação na CLI, o disparo sequencial dos fluxos por API/cenário e a consolidação do resultado da suíte.

São utilizadas **GitHub Secrets** para fornecer a autenticação e os identificadores das coleções e ambientes:
- `POSTMAN_API_KEY`
- `PETSTORE_COLLECTION_ID` e `PETSTORE_ENV_ID`
- `BOOKER_COLLECTION_ID` e `BOOKER_ENV_ID`
- `SERVEREST_COLLECTION_ID` e `SERVEREST_ENV_ID`
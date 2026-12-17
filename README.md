# Plaid Banking API

Este projeto reúne uma collection do Postman para explorar e testar a Plaid API no ambiente Sandbox, com requisições organizadas para validar fluxos de autenticação e consultar contas, saldos e transações.

## Recursos cobertos

O fluxo atual cobre autenticação e dados bancários básicos: cria um public_token, troca esse token por um access_token e usa o acesso obtido para consultar contas, saldos e transações. As respostas de algumas chamadas também alimentam variáveis do environment, permitindo encadear as requisições.

| Grupo | Requisição | O que faz |
|---|---|---|
| Autenticação | Criar Public Token | Cria um `public_token` de Sandbox para uma instituição e produto configurados. |
| Autenticação | Troca Public Token | Troca o `public_token` por `access_token` e `item_id`. |
| Contas | Recuperar Contas | Consulta as contas associadas ao `access_token`. |
| Saldos | Obter Saldo em Tempo Real | Consulta saldos, opcionalmente filtrando por `account_id`. |
| Transações | Obter Dados de Transações | Consulta transações por intervalo de datas e opções de paginação. |

As requisições incluem scripts de teste no Postman para verificar status HTTP, estrutura das respostas, campos esperados e, em alguns casos, ausência de credenciais na resposta. Variáveis retornadas por algumas chamadas são armazenadas no environment para encadear o fluxo.


## Tecnologias utilizadas

| Tecnologia | Versão | Uso no projeto |
|---|---|---|
| [Postman] | E`12.41.3` | Importar e executar a collection, configurar o environment e visualizar os testes. |
| [Postman Collection] | Schema `v2.1.0` | Define as requisições, corpos, scripts e testes automatizados. |
| [JavaScript] | Sem versão ECMAScript explicitamente informada | Scripts de teste, validação de respostas e armazenamento de variáveis entre requisições. |
| [Ajv] | Versão não fixada | Valida as respostas contra os schemas definidos nos scripts da collection. |
| [JSON Schema] | Draft-07 indicado no schema de transações | Descreve e valida a estrutura das respostas da API. |
| [Node.js] | `24.18.0` | Tecnologia opcional para executar a collection via Newman/CLI, caso esse fluxo seja configurado. |
| [Newman] | `6.2.3` | Runner opcional para executar collections Postman pela linha de comando ou em CI. |

## Estrutura

```text
.
Plaid/
├── README.md
├── 01-Sandbox.postman_environment.json
└── Plaid - Banking API.postman_collection.json
    ├── 01 - Authentication
    │   ├── Criar Public Token
    │   └── Troca Public Token
    ├── 02 - Accounts
    │   └── Recuperar Contas
    ├── 03 - Balances
    │   └── Obter Saldo em Tempo Real
    └── 04 - Transactions
        └── Obter Dados de Transações
```

## Variáveis do environment

| Variável | Uso |
|---|---|
| `client_id` | Identificador da aplicação Plaid. |
| `secret` | Segredo de API da aplicação. Trate como credencial sensível. |
| `institution_id` | Instituição Sandbox usada para criar o token. |
| `public_token` | Token temporário usado na troca por um `access_token`. |
| `access_token` | Token usado nas consultas de contas, saldos e transações. Trate como credencial sensível. |
| `item_id` | Identificador do Item associado à conexão. |
| `account_id` | Identificador de conta, usado opcionalmente para filtrar o saldo. |
| `request_id` | Identificador de uma requisição Plaid, útil para diagnóstico. |
| `baseURL` | Variável desabilitada no environment fornecido; as URLs estão definidas diretamente nas requisições. |

Os scripts da collection preenchem algumas variáveis após respostas bem-sucedidas. Para começar de novo, gere um novo `public_token` e execute novamente a troca.


## Segurança

- Não faça commit de `client_id`, `secret`, `access_token`, `public_token` ou outros dados de conexão reais.
- O environment exportado deve conter apenas placeholders ou valores fictícios sem validade. Prefira variáveis locais e secrets do Postman para credenciais.
- Se uma credencial real foi publicada ou compartilhada, revogue/rotacione-a no dashboard da Plaid antes de usar a integração.
- Use credenciais e endpoints de produção somente quando a aplicação estiver configurada e aprovada para produção.


## Limitações

- As respostas e contas do Sandbox são simuladas e podem diferir de dados e comportamentos de instituições reais.
- O fluxo atual é exercitado por chamadas diretas da API na collection Postman; não inclui uma aplicação cliente com Plaid Link nem um backend próprio.
- O conjunto de produtos solicitado na criação do token e os recursos retornados dependem da configuração Sandbox e das permissões da conta Plaid.

## Próximas atualizações

A collection atual aprofunda o fluxo de consulta de transações, mas ainda há outros recursos da Plaid a explorar. Próximas etapas podem incluir novas requisições e testes para áreas como:
- Transactions: sincronização incremental, histórico, paginação e atualização de transações.
- Auth: dados de autenticação de contas e números de roteamento, conforme disponibilidade no Sandbox.
- Identity: informações de identidade associadas a contas.
- Liabilities: empréstimos, cartões de crédito e outras obrigações financeiras.
- Investments: contas, posições e transações de investimento.
- Institutions e Items: detalhes de instituições e gerenciamento da conexão bancária.
- Webhooks: validação dos eventos enviados durante atualizações.
Cada expansão pode acrescentar exemplos de request e response, variáveis necessárias e testes específicos para validar o comportamento de cada endpoint.

## Referências

- [Documentação da Plaid](https://plaid.com/docs/)
- [Referência da API Plaid](https://plaid.com/docs/api/)
- [Postman](https://www.postman.com/)
- [Instalação e execução do Newman](https://learning.postman.com/docs/collections/using-newman-cli/installing-running-newman)
- [Bibliotecas disponíveis nos scripts do Postman](https://learning.postman.com/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm-require)







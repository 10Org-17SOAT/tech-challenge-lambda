# tech-challenge-lambda

Função serverless de autenticação de clientes da oficina — Tech Challenge FIAP (SOAT 17), Fase 3.

> Este é o README inicial (Marco 1 da Fase 3). A versão completa, com execução, deploy, diagramas e documentação da API, será entregue na [#201](https://github.com/10Org-17SOAT/tech-challenge-17soat/issues/201).

## Propósito

Autenticar o cliente pelo CPF. A função recebe o CPF, valida o formato, confere
no banco se o cliente existe e está ativo e, nesse caso, devolve um JWT para ser
usado nas chamadas à aplicação principal.

## Escopo

**É responsabilidade deste repositório:**

- Código da função (validação do CPF, consulta do cliente, emissão do JWT)
- Tratamento de erros e expiração do token
- Testes da função
- Pipeline de CI/CD da função

**Não é responsabilidade deste repositório:**

- Provisionar o banco ou alterar o schema (ficam em `tech-challenge-infra-db` e `tech-challenge-17soat`)
- Cadastro e gestão de clientes (aplicação principal)
- Cluster Kubernetes (`tech-challenge-infra-k8s`)

## Tecnologias previstas

- Go
- AWS Lambda
- PostgreSQL (RDS), somente leitura do cadastro de clientes
- GitHub Actions

## Repositórios do projeto

A solução da Fase 3 está dividida em quatro repositórios, cada um com uma responsabilidade:

| Repositório | Responsabilidade |
|---|---|
| [`tech-challenge-lambda`](https://github.com/10Org-17SOAT/tech-challenge-lambda) | Função serverless de autenticação, em Go: recebe o CPF, consulta o cliente no banco e devolve um JWT |
| [`tech-challenge-infra-k8s`](https://github.com/10Org-17SOAT/tech-challenge-infra-k8s) | Terraform da infraestrutura do cluster: rede (VPC, sub-redes) e cluster EKS |
| [`tech-challenge-infra-db`](https://github.com/10Org-17SOAT/tech-challenge-infra-db) | Terraform do banco gerenciado: instância RDS PostgreSQL, acesso de rede, parâmetros, credenciais e backup |
| [`tech-challenge-17soat`](https://github.com/10Org-17SOAT/tech-challenge-17soat) | Aplicação principal (API NestJS): código, schema e migrações do banco, imagem Docker e manifests Kubernetes |

Dependências previstas entre eles:

```text
infra-k8s ──(VPC, sub-redes)───────────▶ infra-db
infra-k8s ──(cluster EKS)──────────────▶ aplicação
infra-db  ──(endpoint, credenciais)────▶ aplicação, lambda
lambda    ──(JWT do cliente)───────────▶ chamadas às rotas protegidas da aplicação
```

## Fluxo de branches

Os quatro repositórios seguem o mesmo fluxo:

- `develop`: integração; toda mudança entra por Pull Request a partir de uma branch de feature
- `staging`: homologação
- `main`: produção, protegida; só recebe mudanças por Pull Request

## Status

Em construção. Próximas entregas:

- [#177](https://github.com/10Org-17SOAT/tech-challenge-17soat/issues/177) receber e validar o CPF
- [#178](https://github.com/10Org-17SOAT/tech-challenge-17soat/issues/178) consultar existência e status do cliente no banco
- [#179](https://github.com/10Org-17SOAT/tech-challenge-17soat/issues/179) gerar e retornar o JWT
- [#182](https://github.com/10Org-17SOAT/tech-challenge-17soat/issues/182) testes de autenticação

# framefrog-infra-database

Terraform dos bancos de dados do FrameFrog. Garante o requisito do time de ter pelo menos um
banco **SQL** e um **NoSQL**, com um banco por serviço. Faz parte da **camada efêmera**.

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Recursos

| Recurso | Dono | Tipo |
|---|---|---|
| RDS PostgreSQL (instância dedicada) | `video-service` | SQL |
| RDS PostgreSQL (instância dedicada) | Keycloak (`framefrog-identity`) | SQL |
| ElastiCache Serverless (Valkey) | `video-service` | Cache / pub-sub |
| MongoDB Atlas M0 (`US_EAST_1`) — usuário, banco e allowlist | `notification-service` | NoSQL |

O schema de cada banco SQL é responsabilidade do próprio serviço (migrations Flyway no
repositório do serviço; o Keycloak gerencia o seu). Este repositório cria só a instância, o
usuário e os segredos.

## Segurança

- RDS e ElastiCache em subnets privadas, com security groups que aceitam apenas os pods do
  serviço dono.
- Criptografia em repouso com KMS e TLS obrigatório nas conexões.
- Senhas geradas pelo Terraform e guardadas no **Secrets Manager**; nunca em variáveis do
  pipeline nem no código.
- MongoDB Atlas M0 (sem PrivateLink): allowlist só com o IP do NAT Gateway, TLS, usuário com
  permissão apenas no banco do `notification-service`. A chave da API do Atlas usada pelo
  Terraform fica no Secrets Manager.
- Ao destruir a camada efêmera, os dados do RDS são perdidos (decisão de custo para a demo).
  *Proposta:* snapshot final opcional por variável.

## Estrutura (proposta)

```text
terraform/
├── rds-video.tf  rds-keycloak.tf  elasticache.tf  atlas.tf  secrets.tf
├── variables.tf
└── outputs.tf
```

## CI/CD

- **PR**: `fmt`, `validate`, Checkov/tfsec, `plan`.
- **`master`**: `apply`.
- **Workflow manual `destroy`**.

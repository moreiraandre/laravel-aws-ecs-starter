# laravel-aws-ecs-starter

Template de infraestrutura e CI/CD para rodar uma aplicação **Laravel na AWS** com **ECS Fargate**, **RDS PostgreSQL** e **ElastiCache Redis**, provisionado com **Terraform**.

> Status: em desenvolvimento. O roadmap está nas [issues](../../issues).

## O que entrega

- Dockerfile multi-stage (imagem final enxuta, usuário não-root, healthcheck)
- Terraform: VPC, ECR, ECS Fargate, ALB, RDS, ElastiCache, Secrets Manager
- Pipeline no GitLab CI (e espelho em GitHub Actions): testes, scan, build, push e deploy
- Autenticação do CI na AWS por OIDC, sem chaves estáticas
- Deploy sem downtime e migrations seguras
- Web, worker de filas e scheduler como serviços separados
- Alarmes e logs no CloudWatch
- Custo mensal estimado documentado e instruções de destruição do ambiente

## Stack

Laravel · Docker · Terraform · AWS (ECS, RDS, ElastiCache, ALB, ECR) · GitLab CI/CD · GitHub Actions

## Custo

A preencher com o valor real medido do ambiente de exemplo.

## Licença

MIT

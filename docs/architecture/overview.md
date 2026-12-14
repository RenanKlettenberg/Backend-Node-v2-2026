# # Architecture Overview

## 1. Visão geral

O projeto consiste em uma aplicação distribuída baseada em uma arquitetura de microsserviços, desenvolvida com Node.js e TypeScript.

O objetivo principal é estudar e aplicar conceitos de engenharia de software, arquitetura de sistemas distribuídos, comunicação assíncrona, observabilidade, automação e infraestrutura como código.

A aplicação será organizada em um **Monorepo**, contendo os microsserviços, pacotes compartilhados e configurações de infraestrutura em um único repositório Git.

Apesar de compartilharem o mesmo repositório, os microsserviços serão aplicações independentes, com responsabilidades, dependências, testes, processos de build e ciclos de implantação próprios.

## 2. Arquitetura do sistema

O sistema será composto por quatro serviços principais:

### API Gateway

Responsável por centralizar a entrada de requisições HTTP externas e encaminhá-las aos microsserviços correspondentes.

### Service Usuario

Responsável pelo gerenciamento de usuários e autenticação.

### Service Email

Responsável pelo processamento e envio de emails.

### Service File

Responsável pelo armazenamento e gerenciamento de arquivos.

## 3. Organização do repositório

### Services

Contém as aplicações independentes do sistema.

### Packages

Contém pacotes compartilhados entre os projetos do monorepo.

### Infrastructure

Centraliza configurações relacionadas à infraestrutura e execução do sistema.

### Docs

Armazena a documentação técnica e arquitetural do projeto.

## 4. Arquitetura interna dos microsserviços

Os microsserviços utilizarão **Clean Architecture**, buscando manter as regras de negócio independentes de frameworks, bancos de dados e tecnologias externas. A estrutura será organizada em quatro grandes responsabilidades:

1. Domain; 
2. Application;
3. Infrastructure; 
4. Presentation. 

## 5. Tecnologias

| Categoria | Tecnologia |
|---|---|
| Runtime | Node.js |
| Linguagem | TypeScript |
| Framework HTTP | Fastify |
| Validação | Zod |
| Arquitetura | Clean Architecture |
| Mensageria | RabbitMQ |
| Banco de dados | PostgreSQL |
| Documentação de API | Swagger / OpenAPI |
| Logging | Pino |
| Métricas | Prometheus |
| Dashboards | Grafana |
| Tracing | OpenTelemetry |
| Containerização | Docker |
| Orquestração | Kubernetes |
| Gerenciamento de pacotes | pnpm Workspaces |
| CI/CD | GitHub Actions |
| Análise de qualidade | SonarCloud |

## 6. Infraestrutura e implantação

Cada microsserviço será executado em seu próprio container Docker, com suas respectivas configurações e dependências.

O Kubernetes será utilizado para orquestrar os containers, permitindo estudar:

- Deployments e Pods.
- Services e comunicação interna.
- ConfigMaps e Secrets.
- Persistent Volumes.
- Escalabilidade horizontal.
- Ingress e exposição externa.
- Gerenciamento de disponibilidade.

## 7. Observabilidade

O projeto terá uma estrutura de observabilidade para monitorar o comportamento dos microsserviços.

Serão utilizadas três abordagens principais:

- **Logs:** Pino será utilizado para produzir registros estruturados dos acontecimentos e erros das aplicações.
- **Métricas:** Prometheus será responsável pela coleta de indicadores de desempenho e funcionamento.
- **Visualização:** Grafana será utilizado para construir dashboards e acompanhar as métricas.

O OpenTelemetry será utilizado para estudar rastreamento distribuído (*Distributed Tracing*), permitindo acompanhar operações que percorrem diferentes microsserviços.
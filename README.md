Repositório IaC e Labs

Este repositório contém uma coleção de laboratórios e projetos focados em Infraestrutura como Código (IaC), principalmente usando Terraform, Docker e integrações com provedores cloud (AWS/Azure). O conteúdo está organizado por pastas de laboratório (Lab01..Lab05) e projetos (PROJETO1..PROJETO5).

**Visão Geral**

- **Objetivo:** Fornecer exercícios práticos e projetos completos para estudar IaC, deploy de infra e automações.
- **Tecnologias:** Terraform, Docker, scripts shell, AWS (EMR, S3, IAM), Azure, e pequenos utilitários Python.

**Estrutura do Repositório**

- **Lab01**: Exemplo inicial com Dockerfile e main.tf (iniciais/introdução). Veja [Lab01/main.tf](Lab01/main.tf).
- **Lab02**: Vários exercícios organizados em tarefa2..tarefa5 com módulos reutilizáveis (ex.: modules/ec2-instances). Exemplo: [Lab02/Lab2-Parte2/tarefa4/main.tf](Lab02/Lab2-Parte2/tarefa4/main.tf).
- **Lab03**: Conjunto de tarefas com provider.tf, variables.tf e main.tf para praticar provedores e outputs.
- **Lab04**: Contém exemplos avançados e um diretório IaC com deploys e scripts auxiliares (ex.: dsa_iac_deploy).
- **Lab05**: Exemplos adicionais de Terraform no nível raiz da pasta.
- **PROJETO1..PROJETO5**: Projetos maiores com estrutura de IaC, módulos e exemplos reais (EMR, S3, redes, jobs, notebooks). Exemplo: [PROJETO1/IaC/main.tf](PROJETO1/IaC/main.tf).

**Como usar**

1. Pré-requisitos (instale localmente):

```bash
# Terraform
# Docker (quando aplicável)
# AWS CLI (quando for usar recursos AWS)
# Python 3 (para scripts de apoio)
```

2. Fluxo geral para executar uma tarefa Terraform:

```bash
cd <diretório-da-tarefa>        # ex: Lab03/Lab3/tarefa1
terraform init
terraform plan -var-file=terraform.tfvars   # se houver arquivo de variáveis
terraform apply -var-file=terraform.tfvars -auto-approve
```

3. Executando containers/Dockerfiles (quando presentes):

```bash
cd <diretório-com-Dockerfile>
docker build -t nome-imagem .
docker run --rm -it nome-imagem
```

4. Observações sobre variáveis:
- Alguns exemplos usam terraform.tfvars, variables.tf ou arquivos com nomes específicos (ex.: config.tfvars). Verifique o arquivo da tarefa para os nomes corretos.

**Notas e boas práticas**

- Leia o arquivo LEIAME.txt dentro de cada pasta quando presente para instruções específicas do exercício.
- Use workspaces ou nomes de recursos distintos para evitar conflitos ao aplicar múltiplos exercícios na mesma conta cloud.
- Limpe recursos gerados (terraform destroy) quando não estiver usando para evitar custos.

**Contribuir**

- Abra uma issue para sugerir melhorias ou corrigir instruções.
- Envie PRs com pequenos ajustes de documentação ou exemplos de variáveis/outputs.

**Contato**

- Autor/Responsável: mantenha contato no repositório (issues/PRs).

---
Arquivo atualizado automaticamente com base na estrutura do repositório.


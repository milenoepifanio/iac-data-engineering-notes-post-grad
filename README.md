# Infraestrutura como Código (IaC) com Terraform

> Material de revisão para Engenharia de Dados. Baseado na ementa da disciplina, com explicações técnicas complementares e exemplos ilustrativos, não extraídos dos scripts originais dos laboratórios.

## Sumário

- [1. Docker](#1-docker)
- [2. DevOps e IaC](#2-devops-e-iac)
- [3. Fundamentos do Terraform](#3-fundamentos-do-terraform)
- [4. Variáveis, funções e módulos](#4-variáveis-funções-e-módulos)
- [5. State e dependências](#5-state-e-dependências)
- [6. Provisioners e automação](#6-provisioners-e-automação)
- [7. AWS e redes](#7-aws-e-redes)
- [8. Deploy de APIs e Machine Learning](#8-deploy-de-apis-e-machine-learning)
- [9. ECS e Fargate](#9-ecs-e-fargate)
- [10. EMR, Flink e PySpark](#10-emr-flink-e-pyspark)
- [11. Azure](#11-azure)
- [12. Multi-Cloud](#12-multi-cloud)
- [13. Databricks](#13-databricks)
- [14. Segurança, CI/CD e operação](#14-segurança-cicd-e-operação)
- [15. Laboratórios e projetos](#15-laboratórios-e-projetos)
- [16. Checklist e referências](#16-checklist-e-referências)

## 1. Docker

Docker permite empacotar aplicações e dependências em imagens reproduzíveis e executá-las em containers isolados. Containers compartilham o kernel do sistema operacional hospedeiro (ou de uma VM intermediária), ao contrário de máquinas virtuais tradicionais, que possuem seu próprio sistema operacional convidado.

| Conceito | Descrição |
|---|---|
| Image | Artefato em camadas usado para criar containers. |
| Container | Instância executável de uma imagem. |
| Dockerfile | Instruções para construir uma imagem. |
| Registry | Repositório de imagens, como Docker Hub ou ECR. |
| Volume | Armazenamento persistente gerenciado pelo Docker. |
| Bind mount | Mapeamento de um caminho do host para o container. |
| Network | Comunicação entre containers e outros serviços. |
| Compose | Definição e execução de aplicações com múltiplos serviços. |

### Comandos essenciais

```bash
docker run --rm hello-world
docker build -t minha-app:dev .
docker run --rm -p 8080:8080 minha-app:dev
docker ps -a
docker logs nome-container
docker exec -it nome-container sh
docker compose up -d
docker compose logs -f
docker compose down
```

### Dockerfile para máquina cliente Terraform

```dockerfile
FROM hashicorp/terraform:1.10.5
WORKDIR /workspace
```

```bash
docker build -t terraform-client .
docker run --rm -v "${PWD}:/workspace" terraform-client version
```

A versão acima é ilustrativa; selecione uma versão compatível com os providers do projeto. O comando de montagem usa sintaxe de shell POSIX/PowerShell; no CMD do Windows, adapte o caminho. Credenciais devem ser fornecidas em tempo de execução, nunca gravadas na imagem.

### Docker Compose

```yaml
services:
  terraform:
    image: hashicorp/terraform:1.10.5
    working_dir: /workspace
    volumes:
      - .:/workspace
```

```bash
docker compose run --rm terraform init
```

**Boas práticas:** fixar versões, usar `.dockerignore`, evitar execução privilegiada, não incluir segredos nas imagens, verificar vulnerabilidades e persistir dados necessários fora do container.

## 2. DevOps e IaC

**DevOps** reúne práticas de colaboração, automação e operação que reduzem o tempo e o risco de entrega de software. **Infrastructure as Code (IaC)** representa recursos de infraestrutura por meio de arquivos versionáveis, permitindo provisionamento repetível e auditável.

Infraestrutura inclui computação, redes, armazenamento, identidade, permissões, balanceadores, serviços gerenciados e recursos de monitoramento.

| Abordagem | Característica | Exemplo |
|---|---|---|
| Declarativa | Define o estado desejado | Terraform, CloudFormation |
| Imperativa | Define a sequência de operações | Scripts Bash e CLI |
| Configuração | Configura software e sistemas existentes | Ansible |

Um script automatizado não é necessariamente uma solução IaC completa: é importante avaliar repetibilidade, rastreabilidade e gestão do ciclo de vida. IaC também não substitui backups dos dados nem o código da aplicação.

### Princípios

- Idempotência: reaplicar a mesma configuração deve convergir ao estado desejado, quando os recursos e operações permitem.
- Versionamento e revisão de mudanças.
- Modularidade e reutilização.
- Separação de ambientes e responsabilidades.
- Segurança e validação desde o desenvolvimento.

```mermaid
flowchart LR
    A[Git] --> B[Validação e testes]
    B --> C[Terraform Plan]
    C --> D[Revisão e aprovação]
    D --> E[Terraform Apply]
    E --> F[Infraestrutura]
    F --> G[Monitoramento]
```

## 3. Fundamentos do Terraform

Terraform utiliza HCL (HashiCorp Configuration Language) para declarar infraestrutura. Providers traduzem operações do Terraform em chamadas às APIs das plataformas.

| Bloco | Finalidade |
|---|---|
| `terraform` | Requisitos de versão, providers e backend. |
| `provider` | Configuração de acesso à plataforma. |
| `resource` | Recurso gerenciado pelo Terraform. |
| `data` | Consulta informações de recursos existentes. |
| `variable` | Entrada parametrizável. |
| `locals` | Expressões reutilizáveis dentro do módulo. |
| `output` | Valores disponibilizados pelo módulo. |
| `module` | Instância de um conjunto reutilizável de configurações. |

### Estrutura de projeto

```text
infra/
├── versions.tf
├── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
├── .terraform.lock.hcl
└── modules/
    ├── network/
    └── compute/
```

Arquivos `.tf` no mesmo diretório formam um módulo; a ordem alfabética não determina a ordem de criação dos recursos.

### Exemplo de provider e recurso AWS

```hcl
terraform {
  required_version = ">= 1.10, < 2.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.region
}

variable "region" {
  type    = string
  default = "us-east-1"
}

variable "ami_id" {
  type = string
}

variable "subnet_id" {
  type = string
}

resource "aws_instance" "worker" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  subnet_id     = var.subnet_id
  tags = {
    Name = "data-worker"
  }
}

output "instance_id" {
  value = aws_instance.worker.id
}
```

Exemplo parcial: requer credenciais autorizadas, AMI compatível com a região e subnet existente. A criação pode gerar custos.

### Core Terraform Workflow

| Comando | Função |
|---|---|
| `terraform init` | Inicializa backend, módulos e providers. |
| `terraform fmt -recursive` | Padroniza formatação HCL. |
| `terraform validate` | Valida sintaxe e consistência interna. |
| `terraform plan -out=tfplan` | Calcula mudanças e salva o plano. |
| `terraform apply tfplan` | Executa o plano aprovado. |
| `terraform output` | Exibe outputs. |
| `terraform show` | Inspeciona state ou plano. |
| `terraform plan -destroy` | Planeja remoção de recursos. |
| `terraform destroy` | Remove recursos gerenciados após confirmação. |

O arquivo `.terraform.lock.hcl` registra versões e checksums dos providers selecionados; deve normalmente ser versionado. Não fixa versões de módulos remotos, que devem ser controladas separadamente.

## 4. Variáveis, funções e módulos

### Variáveis e validação

```hcl
variable "environment" {
  type    = string
  default = "dev"
  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "Use dev ou prod."
  }
}

variable "subnets" {
  type = map(string)
}

locals {
  common_tags = {
    Environment = var.environment
    Project     = "data-platform"
  }
}
```

Valores podem vir de defaults, variáveis `TF_VAR_*`, arquivos `.tfvars` ou argumentos CLI. Evite colocar credenciais em arquivos versionados.

### Loops e condicionais

```hcl
resource "aws_instance" "workers" {
  for_each      = var.subnets
  ami           = var.ami_id
  instance_type = var.environment == "prod" ? "t3.medium" : "t3.micro"
  subnet_id     = each.value
  tags          = merge(local.common_tags, { Name = each.key })
}
```

| Recurso | Uso |
|---|---|
| `count` | Cria instâncias indexadas numericamente. |
| `for_each` | Cria instâncias identificadas por chaves estáveis. |
| `for` | Transforma coleções em expressões. |
| `lookup`, `try` | Consulta valores e trata determinados erros de expressão. |
| `merge`, `concat` | Combina mapas ou listas. |
| `cidrsubnet` | Calcula sub-redes a partir de um bloco CIDR. |
| `jsonencode`, `templatefile` | Gera JSON ou conteúdo baseado em templates. |

### Módulos

Módulos encapsulam recursos relacionados e expõem interfaces de entrada e saída. O módulo raiz chama módulos filhos.

```hcl
module "network" {
  source      = "./modules/network"
  environment = var.environment
}

module "compute" {
  source    = "./modules/compute"
  subnet_id = module.network.private_subnet_id
}
```

Exemplo conceitual: os módulos locais precisam implementar as variáveis e outputs indicados. Use módulos pequenos, contratos claros e versões explícitas para módulos remotos.

## 5. State e dependências

O `terraform.tfstate` associa endereços declarados aos recursos reais e registra atributos necessários ao gerenciamento. Não é um backup dos dados da aplicação.

```mermaid
flowchart LR
    A[Configuração HCL] --> D[Terraform Plan]
    B[State] --> D
    C[APIs da infraestrutura] --> D
    D --> E[Apply]
    E --> B
    E --> C
```

### State remoto

```hcl
terraform {
  backend "s3" {
    bucket       = "SUBSTITUIR-BUCKET-EXISTENTE"
    key          = "data-platform/dev/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

O backend deve existir antes da inicialização. O exemplo usa locking nativo do S3 disponível em versões compatíveis do Terraform; configurações antigas podem usar DynamoDB. Habilite versionamento, acesso restrito e criptografia. O state pode conter segredos mesmo quando outputs são marcados como `sensitive`.

### Drift e dependências

- Drift: alteração externa que diverge da configuração declarada.
- Dependência implícita: referência a um atributo de outro recurso.
- `depends_on`: dependência explícita quando não existe referência suficiente.
- `terraform graph`: representação das dependências.
- `terraform import`: associa recurso existente ao state; a configuração correspondente precisa ser mantida.
- `moved`: registra mudanças de endereço durante refatorações.

```bash
terraform graph > graph.dot
# Requer Graphviz:
dot -Tsvg graph.dot -o graph.svg
```

Não edite o state manualmente como procedimento rotineiro. Separe states por ambiente e domínio para limitar impacto de falhas.

## 6. Provisioners e automação

Provisioners executam operações adicionais associadas ao ciclo de vida de recursos. Devem ser último recurso, pois seus efeitos externos nem sempre são representados pelo state.

| Provisioner | Função |
|---|---|
| `local-exec` | Executa comando na máquina cliente Terraform. |
| `remote-exec` | Executa comandos na máquina remota. |
| `file` | Copia arquivos para a máquina remota. |

```hcl
resource "terraform_data" "report" {
  triggers_replace = [aws_instance.worker.id]
  provisioner "local-exec" {
    command = "echo Instance provisioned"
  }
}
```

Provisioners de criação executam durante a criação; os de destruição usam `when = destroy`, sujeitos a restrições do ciclo de vida. Para acesso remoto, use conexão autenticada, verificação de host e chaves protegidas. Evite SSH aberto à internet.

### Alternativas preferíveis

- `user_data` e cloud-init para inicialização de instâncias.
- Imagens pré-configuradas para ambientes reproduzíveis.
- Ansible ou ferramentas de configuração para tarefas complexas.
- Serviços gerenciados e APIs nativas do provider.

```hcl
# Fragmento dentro de aws_instance
user_data = <<-EOT
  #!/bin/bash
  echo 'Inicialização do worker' > /var/tmp/bootstrap.log
EOT
```

## 7. AWS e redes

| Serviço ou conceito | Finalidade |
|---|---|
| EC2 | Máquinas virtuais configuráveis. |
| VPC | Rede virtual isolada. |
| Subnet | Segmento de rede associado a uma zona de disponibilidade. |
| Route Table | Regras de encaminhamento de tráfego. |
| Internet Gateway | Conectividade com internet para recursos adequadamente configurados. |
| NAT Gateway | Saída para internet a partir de redes privadas, em configuração típica. |
| Security Group | Firewall stateful associado a interfaces/recursos. |
| IAM | Identidades, roles e políticas de acesso. |
| S3 | Armazenamento de objetos. |
| CloudWatch | Métricas, logs e alarmes. |

Uma subnet pública possui rota para Internet Gateway; isso não torna automaticamente todas as instâncias acessíveis publicamente. Uma instância também precisa de endereçamento e regras apropriados.

```mermaid
flowchart TD
    A[Internet] --> B[ALB em subnets públicas]
    B --> C[Aplicação em subnet privada A]
    B --> D[Aplicação em subnet privada B]
    C --> E[S3 ou banco de dados]
    D --> E
```

### Autenticação

```bash
aws configure sso
aws sso login --profile dev
aws sts get-caller-identity --profile dev
```

Configure o provider para usar o perfil autorizado ou credenciais temporárias da identidade de execução. Em CI/CD, prefira federação de identidade (OIDC) a chaves permanentes. A camada gratuita não garante ausência de cobranças; confira preços, limites e recursos ativos.

## 8. Deploy de APIs e Machine Learning

O Lab 4 integra treinamento de modelo, API, aplicação web, Docker e provisionamento AWS. O modelo deve ser tratado como artefato versionado, com dependências compatíveis e interface de inferência definida.

```mermaid
flowchart LR
    A[Dados de treinamento] --> B[Treinamento]
    B --> C[Artefato do modelo]
    C --> D[API de inferência]
    D --> E[Imagem Docker]
    E --> F[Infraestrutura AWS]
    G[Terraform] --> F
    H[Cliente web] --> F
```

**WSGI** é uma interface entre servidores web e aplicações Python síncronas. Gunicorn é um exemplo de servidor WSGI; aplicações ASGI utilizam servidores compatíveis, como Uvicorn.

```bash
# Exemplo para uma aplicação WSGI existente em app.py
gunicorn --bind 0.0.0.0:8080 app:app
```

Valide entradas, controle acesso, use TLS, registre métricas de latência e erros e não carregue artefatos de modelo provenientes de fontes não confiáveis. Separe treinamento de inferência para permitir escalabilidade independente.

## 9. ECS e Fargate

Amazon ECS orquestra containers. AWS Fargate fornece capacidade computacional gerenciada para tarefas, sem exigir administração direta de instâncias EC2.

| Componente | Responsabilidade |
|---|---|
| ECS Cluster | Agrupamento lógico de serviços e tarefas. |
| Task Definition | Imagem, CPU, memória, portas, roles e configuração. |
| Task | Instância em execução de uma definição. |
| ECS Service | Mantém quantidade desejada de tarefas e gerencia deploy. |
| ALB | Distribui requisições HTTP/HTTPS. |
| Target Group | Registra destinos e executa health checks. |
| Listener | Recebe tráfego e aplica regras de encaminhamento. |
| CloudWatch Logs | Centraliza logs da aplicação. |
| Task Execution Role | Permissões para operações da infraestrutura da tarefa. |
| Task Role | Permissões utilizadas pelo código da aplicação. |

```mermaid
flowchart LR
    U[Usuário] --> A[ALB Listener]
    A --> T[Target Group]
    T --> E1[ECS Task 1]
    T --> E2[ECS Task 2]
    E1 --> L[CloudWatch Logs]
    E2 --> L
    R[Registry de imagens] --> E1
    R --> E2
```

### Exemplo parcial de Task Definition

```hcl
resource "aws_ecs_task_definition" "app" {
  family                   = "data-api"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = "256"
  memory                   = "512"
  execution_role_arn       = var.execution_role_arn
  task_role_arn            = var.task_role_arn

  container_definitions = jsonencode([{
    name      = "api"
    image     = var.image_uri
    essential = true
    portMappings = [{ containerPort = 8080 }]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        awslogs-group         = var.log_group
        awslogs-region        = var.region
        awslogs-stream-prefix = "api"
      }
    }
  }])
}
```

O fragmento depende de variáveis, roles, imagem e grupo de logs existentes. Para completar o deploy, crie cluster, service, rede, ALB e target group do tipo `ip` para tarefas Fargate. Permita acesso à porta da aplicação somente a partir do security group do ALB. Variáveis sensíveis devem vir de Secrets Manager ou Parameter Store; arquivos de ambiente em S3 não substituem um gerenciador de segredos.

## 10. EMR, Flink e PySpark

Amazon EMR oferece infraestrutura gerenciada para frameworks de processamento distribuído. O provisionamento com Terraform permite padronizar rede, segurança, armazenamento e capacidade de processamento.

| Tecnologia | Uso |
|---|---|
| EMR | Execução de frameworks distribuídos na AWS. |
| Apache Flink | Processamento de streams com estado, janelas e event time. |
| Apache Spark | Processamento distribuído batch e streaming. |
| PySpark | API Python do Spark. |
| S3 | Persistência de datasets, scripts e artefatos. |
| Parquet | Formato colunar com compressão e leitura seletiva. |

### Componentes EMR sobre EC2

- Primary node: coordenação do cluster.
- Core nodes: processamento e armazenamento HDFS quando utilizado.
- Task nodes: capacidade adicional de processamento.
- Service role: permissões do serviço EMR.
- EC2 instance profile: associa role às instâncias do cluster.
- Bootstrap actions: configuração inicial dos nós.
- Steps: submissão de tarefas de processamento.

```mermaid
flowchart LR
    A[Terraform] --> B[EMR Cluster]
    C[S3 Dados] --> B
    B --> D[Flink ou PySpark]
    D --> E[S3 Resultados e modelos]
    B --> F[Logs e métricas]
```

### Flink vs Spark

| Critério | Flink | Spark |
|---|---|---|
| Streaming | Processamento contínuo de eventos | Structured Streaming geralmente em micro-batches |
| Batch | Suportado | Forte ecossistema batch e SQL |
| Estado | Stateful operators e checkpoints | State store e checkpoints em operações stateful |
| Aplicação | Eventos, janelas, baixa latência | ETL, analytics, ML e streaming |

### Exemplo de processamento PySpark

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.appName("data-pipeline").getOrCreate()
df = spark.read.parquet("s3://BUCKET/input/")
result = df.groupBy("category").agg(F.sum("amount").alias("total"))
result.write.mode("overwrite").parquet("s3://BUCKET/output/")
spark.stop()
```

Exemplo destinado a ambiente Spark com acesso S3 configurado; substitua caminhos e colunas. `overwrite` substitui dados no destino, portanto use apenas em caminho dedicado.

Para treinamento distribuído, separe dados de treino e teste antes de ajustar transformadores, persista métricas e modelo, dimensione executores e monitore shuffle, memória e skew. Prefira clusters efêmeros quando a carga não exige disponibilidade contínua.

## 11. Azure

O provider `azurerm` gerencia recursos do Microsoft Azure. O Projeto 3 aborda provisionamento de Resource Group, Virtual Network, Subnet, Network Interface e Virtual Machine.

| Recurso Azure | Correspondência aproximada AWS |
|---|---|
| Resource Group | Agrupamento lógico; sem equivalente direto completo |
| Virtual Network | VPC |
| Subnet | Subnet |
| Network Interface | ENI |
| Network Security Group | Security Group (semântica diferente) |
| Virtual Machine | EC2 |
| Azure Blob Storage | S3 |
| Azure Monitor | CloudWatch |

```bash
az login
az account show
```

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

resource "azurerm_resource_group" "data" {
  name     = "rg-data-dev"
  location = "East US"
}

resource "azurerm_virtual_network" "data" {
  name                = "vnet-data-dev"
  address_space       = ["10.20.0.0/16"]
  location            = azurerm_resource_group.data.location
  resource_group_name = azurerm_resource_group.data.name
}

resource "azurerm_subnet" "private" {
  name                 = "workers"
  resource_group_name  = azurerm_resource_group.data.name
  virtual_network_name = azurerm_virtual_network.data.name
  address_prefixes     = ["10.20.1.0/24"]
}
```

O exemplo requer declaração da variável `subscription_id` e autenticação autorizada. Para uma VM, acrescente NIC, imagem, tamanho, disco e autenticação SSH. Use rede privada e identidade gerenciada quando aplicável.

## 12. Multi-Cloud

Multi-Cloud utiliza serviços de mais de um provedor. Terraform fornece uma linguagem e workflow comuns, mas os recursos e APIs continuam específicos de cada plataforma.

| Benefício potencial | Desafio |
|---|---|
| Escolha de serviços especializados | Complexidade operacional |
| Diversificação de fornecedores | Custos de transferência de dados |
| Requisitos regionais e regulatórios | Identidade e governança distintas |
| Resiliência quando projetada para isso | Replicação e failover precisam ser implementados |

```mermaid
flowchart TD
    A[Terraform Root Module] --> B[Módulo AWS]
    A --> C[Módulo Azure]
    B --> D[EC2 e VPC]
    C --> E[VM e VNet]
```

```hcl
module "aws_compute" {
  source = "./modules/aws-compute"
  providers = { aws = aws }
}

module "azure_compute" {
  source = "./modules/azure-compute"
  providers = { azurerm = azurerm }
}
```

Exemplo conceitual: requer providers configurados e módulos implementados. Use aliases quando houver múltiplas configurações do mesmo provider. Planeje CIDRs sem sobreposição, conectividade, identidade, residência dos dados e custos de egress. Multi-Cloud não implica automaticamente alta disponibilidade.

## 13. Databricks

Databricks é uma plataforma de dados e IA que oferece recursos de processamento distribuído, notebooks, workflows e governança. Terraform pode provisionar recursos da conta e do workspace, conforme o escopo e as permissões do provider.

| Componente | Função |
|---|---|
| Workspace | Ambiente de trabalho e organização de recursos. |
| Cluster / Compute | Capacidade de processamento. |
| Notebook | Código interativo e executável. |
| Job | Orquestração de tarefas e agendamentos. |
| Unity Catalog | Governança, catálogo e controle de acesso. |
| Cluster Policy | Limita configurações de computação permitidas. |

```mermaid
flowchart LR
    A[Terraform] --> B[Workspace existente]
    B --> C[Notebook]
    B --> D[Compute]
    B --> E[Job]
    E --> C
    E --> D
    D --> F[Dados governados]
```

### Exemplo de notebook e job

```hcl
terraform {
  required_providers {
    databricks = {
      source = "databricks/databricks"
    }
  }
}

provider "databricks" {
  host = var.workspace_url
}

resource "databricks_notebook" "etl" {
  path     = "/Shared/data-etl"
  language = "PYTHON"
  source   = "${path.module}/etl.py"
}

resource "databricks_job" "etl" {
  name = "data-etl"
  task {
    task_key            = "transform"
    existing_cluster_id = var.cluster_id
    notebook_task {
      notebook_path = databricks_notebook.etl.path
    }
  }
}
```

Exemplo parcial: pressupõe workspace, cluster, arquivo Python, variáveis e autenticação existentes. Em produção, considere job compute ou serverless quando disponível, políticas de cluster e identidade de serviço. Fixe versão compatível do provider. O projeto da disciplina também contempla módulo de criação do cluster.

## 14. Segurança, CI/CD e operação

### CI/CD e GitOps

CI valida mudanças continuamente; CD automatiza entrega ou deploy, com aprovações conforme o risco. GitOps utiliza configuração declarativa versionada e processos de reconciliação; simplesmente armazenar HCL no Git não garante uma implementação GitOps completa.

```mermaid
flowchart TD
    A[Pull Request] --> B[fmt e validate]
    B --> C[Testes e análise de segurança]
    C --> D[Plan]
    D --> E[Revisão]
    E --> F[Merge e novo plano validado]
    F --> G[Aprovação de produção]
    G --> H[Apply do plano aprovado]
```

```bash
terraform fmt -check -recursive
terraform init -input=false
terraform validate
terraform test
terraform plan -input=false -out=tfplan
```

`terraform test` exige testes definidos para ser útil e pode criar recursos reais conforme o teste. Planos salvos podem conter dados sensíveis: restrinja acesso, retenção e publicação em logs.

### Segurança e compliance

- Princípio do menor privilégio; roles específicas por workload.
- Credenciais temporárias e segregação DEV/PROD.
- Criptografia em trânsito e repouso.
- Revisão de regras de rede e acesso público.
- Proteção e versionamento do state remoto.
- Auditoria de alterações e políticas automatizadas.
- Aprovação para operações destrutivas.

### Monitoramento, custos e recuperação

| Área | O que acompanhar |
|---|---|
| Infraestrutura | CPU, memória, capacidade, disponibilidade |
| Aplicações | Latência, erros, health checks |
| Dados | Freshness, volume, falhas de processamento |
| Custos | Computação ociosa, armazenamento, tráfego, logs |
| IaC | Drift, falhas de apply, bloqueios do state |

Defina RPO (perda de dados aceitável) e RTO (tempo de recuperação aceitável), teste restaurações e mantenha backups dos dados independentemente do state. Use tags, budgets, alertas e políticas de desligamento. Antes de destruir infraestrutura, revise o plano e preserve dados necessários.

### Gitignore sugerido

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan
tfplan
crash.log
.env
*.pem
```

Mantenha `.terraform.lock.hcl` e exemplos de variáveis sem segredos no Git. Não confie apenas no `.gitignore` para proteger credenciais já commitadas.

## 15. Laboratórios e projetos

A tabela sintetiza os objetivos anunciados na ementa, não resultados de execuções verificadas.

| Atividade | Objetivo | Competências |
|---|---|---|
| Estudo de caso Docker | Deploy de app com agente de IA para provisionamento IaC | Imagens, containers, Compose |
| Lab 1 | Automatizar instâncias EC2 | AWS, autenticação, Terraform workflow |
| Lab 2 | Automatizar recursos com variáveis e módulos | HCL, subnets, outputs, state |
| Lab 3 | Provisioners e tarefas de automação | SSH, Bash, security groups, condicionais |
| Lab 4 | Deploy de API de Data Science | Modelo ML, API, WSGI, Docker, AWS |
| Lab 5 | Deploy de aplicação web no ECS | Fargate, ALB, IAM, VPC, CloudWatch |
| Projeto 1 | Infraestrutura EMR com Flink | Processamento distribuído, rede, roles |
| Projeto 2 | Treinamento distribuído com PySpark no EMR | Módulos, bootstrap, Parquet, ML |
| Projeto 3 | Stack de infraestrutura no Azure | Azure CLI, VNet, subnet, NIC, VM |
| Projeto 4 | Deploy Multi-Cloud AWS e Azure | Providers e módulos multiplataforma |
| Projeto 5 | Cluster Databricks com Terraform | Compute, notebook, job, CLI |

### Roteiro de execução e validação

1. Definir requisitos, arquitetura e estimativa de custos.
2. Configurar credenciais, versões e backend.
3. Declarar rede, identidade, armazenamento e computação.
4. Executar validações e revisar o plano.
5. Provisionar e testar conectividade e workload.
6. Verificar logs, segurança, resultados e custos.
7. Documentar e remover recursos de laboratório que não sejam mais necessários.

## 16. Checklist e referências

- [ ] Diferenciar imagem, container, volume e registry.
- [ ] Explicar IaC declarativa, idempotência e DevOps.
- [ ] Identificar providers, resources, data sources, variáveis e outputs.
- [ ] Executar e explicar init, validate, plan, apply e destroy.
- [ ] Diferenciar count e for_each e organizar módulos.
- [ ] Explicar state, locking, drift e grafo de dependências.
- [ ] Identificar riscos de provisioners e alternativas.
- [ ] Projetar VPC, subnets, security groups e roles IAM.
- [ ] Diferenciar ECS, Fargate, task e service.
- [ ] Explicar ALB, target group e listener.
- [ ] Provisionar conceitualmente EMR para Flink e PySpark.
- [ ] Explicar a função de Parquet em processamento distribuído.
- [ ] Identificar recursos equivalentes e diferenças entre AWS e Azure.
- [ ] Explicar desafios de Multi-Cloud.
- [ ] Relacionar compute, notebook e job no Databricks.
- [ ] Definir controles de CI/CD, segurança, custos e recuperação.

### Referências técnicas complementares

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform Registry](https://registry.terraform.io/)
- [Docker Documentation](https://docs.docker.com/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [Amazon ECS](https://docs.aws.amazon.com/ecs/)
- [Amazon EMR](https://docs.aws.amazon.com/emr/)
- [Microsoft Azure](https://learn.microsoft.com/azure/)
- [Databricks Terraform Provider](https://registry.terraform.io/providers/databricks/databricks/latest/docs)
- [Apache Flink](https://flink.apache.org/)
- [Apache Spark](https://spark.apache.org/docs/latest/)

> Os exemplos são fragmentos didáticos, não foram executados e podem exigir ajustes de versão, credenciais e recursos. Os links são referências sugeridas, não verificadas nesta elaboração. Não execute provisionamento em produção sem revisão e avaliação de custos.

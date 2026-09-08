# Infraestrutura como Código com Terraform, AWS, Azure e Databricks

## Sobre

Este documento reúne anotações gerais da disciplina **Infraestrutura como Código com Terraform, AWS, Azure e Databricks**, com foco nos principais conceitos, ferramentas, arquiteturas e práticas estudadas.

O objetivo é servir como material de consulta sobre:

- Infraestrutura como Código (IaC);
- DevOps;
- Docker;
- Terraform;
- AWS;
- Azure;
- Databricks;
- infraestrutura para Engenharia de Dados;
- processamento distribuído;
- Amazon EMR;
- Apache Flink;
- Apache Spark e PySpark;
- ambientes Multi-Cloud.

---

# 1. Introdução

## 1.1 Infraestrutura

Infraestrutura de TI representa o conjunto de recursos necessários para executar aplicações, armazenar dados, permitir comunicação entre sistemas e disponibilizar serviços.

Alguns exemplos:

- servidores;
- máquinas virtuais;
- containers;
- redes;
- subnets;
- firewalls;
- bancos de dados;
- armazenamento;
- clusters;
- balanceadores de carga;
- sistemas de monitoramento;
- plataformas de processamento de dados.

Em ambientes Cloud, esses componentes são disponibilizados como recursos que podem ser criados e configurados através de APIs.

---

## 1.2 Infraestrutura Tradicional

Tradicionalmente, a criação da infraestrutura pode envolver configurações manuais.

Exemplo:

```text
Administrador
     ↓
Console da Cloud
     ↓
Criar VPC
     ↓
Criar Subnet
     ↓
Criar VM
     ↓
Configurar Firewall
     ↓
Configurar Aplicação
```

Essa abordagem funciona, mas apresenta problemas quando a infraestrutura cresce.

Entre eles:

- dificuldade de reprodução;
- erros humanos;
- configurações diferentes entre ambientes;
- pouca rastreabilidade;
- dificuldade de versionamento;
- processos demorados;
- dificuldade para automatizar deploys.

---

## 1.3 Infraestrutura como Código — IaC

**Infrastructure as Code (IaC)** é a prática de definir e gerenciar infraestrutura através de arquivos de código ou configuração.

Em vez de criar recursos manualmente:

```text
Console → Criar servidor → Configurar rede → Configurar segurança
```

podemos definir:

```text
Código IaC
    ↓
Ferramenta de IaC
    ↓
API do Provider
    ↓
Infraestrutura
```

Exemplo conceitual:

```hcl
resource "aws_instance" "server" {
  ami           = "ami-example"
  instance_type = "t3.micro"
}
```

O arquivo descreve uma instância que deve existir.

A ferramenta de IaC interpreta essa configuração e realiza as operações necessárias no provedor.

---

## 1.4 Benefícios da IaC

### Automação

Reduz tarefas manuais relacionadas ao provisionamento.

### Reprodutibilidade

A mesma configuração pode ser utilizada para criar ambientes semelhantes.

```text
Código
 ├── DEV
 ├── TEST
 └── PROD
```

### Versionamento

Arquivos de infraestrutura podem ser armazenados no Git.

Isso permite:

- histórico;
- Pull Requests;
- Code Review;
- rollback do código;
- auditoria.

### Padronização

Ambientes podem seguir padrões definidos pela organização.

### Escalabilidade

A criação de dezenas ou centenas de recursos pode ser automatizada.

### Documentação

O próprio código representa parte importante da documentação da infraestrutura.

---

## 1.5 Terraform

Terraform é uma ferramenta de Infrastructure as Code que permite criar e gerenciar infraestrutura utilizando arquivos declarativos.

O fluxo básico é:

```text
Terraform Configuration
          ↓
       Terraform
          ↓
       Provider
          ↓
Cloud / SaaS / Plataforma
          ↓
     Infraestrutura
```

Terraform pode trabalhar com diferentes providers, como:

- AWS;
- Azure;
- Google Cloud;
- Databricks;
- Kubernetes;
- GitHub;
- entre outros.

---

## 1.6 AWS

Amazon Web Services (AWS) é uma plataforma de Cloud Computing que oferece serviços de:

- Compute;
- Storage;
- Networking;
- Databases;
- Analytics;
- Machine Learning;
- Segurança;
- Processamento distribuído.

Alguns serviços utilizados ao longo da disciplina:

| Serviço | Finalidade |
|---|---|
| EC2 | Máquinas virtuais |
| VPC | Rede virtual |
| IAM | Identidade e permissões |
| ECS | Orquestração de containers |
| Fargate | Execução serverless de containers |
| ALB | Balanceamento de carga |
| CloudWatch | Logs e monitoramento |
| EMR | Processamento distribuído |

---

## 1.7 Microsoft Azure

Microsoft Azure é a plataforma de Cloud Computing da Microsoft.

Alguns conceitos importantes:

- Resource Groups;
- Virtual Networks;
- Subnets;
- Network Interfaces;
- Virtual Machines;
- Identity;
- Storage.

Terraform pode provisionar recursos Azure através do provider correspondente.

---

## 1.8 Databricks

Databricks é uma plataforma voltada principalmente para:

- Engenharia de Dados;
- processamento distribuído;
- Data Science;
- Machine Learning;
- Analytics.

A plataforma possui forte integração com Apache Spark.

Entre os recursos que podem ser automatizados estão:

- clusters;
- notebooks;
- jobs;
- configurações da workspace.

---

# 2. Preparando o Ambiente de Trabalho

## 2.1 Ferramentas

Um ambiente de desenvolvimento para IaC normalmente possui:

```text
Editor
  +
Git
  +
Terraform
  +
Docker
  +
Cloud CLI
```

Exemplos:

- Visual Studio Code;
- Git;
- Docker Desktop;
- Terraform CLI;
- AWS CLI;
- Azure CLI;
- Databricks CLI.

---

## 2.2 Terraform CLI

Terraform é normalmente utilizado através de linha de comando.

O fluxo mais comum envolve:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Para remover os recursos:

```bash
terraform destroy
```

---

## 2.3 Docker como Ambiente de Desenvolvimento

Terraform pode ser instalado diretamente na máquina ou executado dentro de um container Docker.

Exemplo:

```text
Windows / Linux / macOS
          ↓
        Docker
          ↓
  Container Terraform
          ↓
        Cloud
```

Uma vantagem dessa estratégia é padronizar as dependências utilizadas pelos desenvolvedores.

---

## 2.4 Credenciais

Terraform precisa autenticar-se no provider utilizado.

Por exemplo:

```text
Terraform
    ↓
Credenciais
    ↓
AWS Provider
    ↓
AWS API
```

Credenciais não devem ser armazenadas diretamente no código Terraform.

Evitar:

```hcl
access_key = "minha-chave"
secret_key = "meu-secret"
```

Preferir mecanismos como:

- variáveis de ambiente;
- arquivos de credenciais;
- IAM Roles;
- Service Principals;
- Secret Managers;
- autenticação via CLI.

---

# 3. Fundamentos do Docker

## 3.1 O que é Docker?

Docker é uma plataforma utilizada para construir, distribuir e executar aplicações em containers.

Um container empacota:

```text
Aplicação
    +
Dependências
    +
Runtime
    +
Configuração
```

Isso reduz diferenças entre ambientes.

---

## 3.2 Container x Máquina Virtual

### Máquina Virtual

```text
Hardware
   ↓
Host OS
   ↓
Hypervisor
   ├── Guest OS → App
   └── Guest OS → App
```

Cada VM possui seu próprio sistema operacional.

### Container

```text
Hardware
   ↓
Host OS
   ↓
Docker Engine
   ├── Container
   ├── Container
   └── Container
```

Containers compartilham o kernel do host.

Por isso, normalmente são mais leves que máquinas virtuais.

---

## 3.3 Imagem Docker

Uma imagem é um template imutável utilizado para criar containers.

```text
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Container
```

---

## 3.4 Docker Registry

Registry é um serviço utilizado para armazenar e distribuir imagens.

Fluxo:

```text
Developer
    ↓
docker build
    ↓
Image
    ↓
docker push
    ↓
Registry
    ↓
docker pull
    ↓
Server
```

---

## 3.5 Principais Comandos

Listar containers em execução:

```bash
docker ps
```

Listar todos:

```bash
docker ps -a
```

Listar imagens:

```bash
docker images
```

Executar container:

```bash
docker run IMAGE
```

Executar em background:

```bash
docker run -d IMAGE
```

Mapear porta:

```bash
docker run -p 8080:80 IMAGE
```

Executar comando dentro do container:

```bash
docker exec -it CONTAINER bash
```

Logs:

```bash
docker logs CONTAINER
```

Parar:

```bash
docker stop CONTAINER
```

Remover:

```bash
docker rm CONTAINER
```

Remover imagem:

```bash
docker rmi IMAGE
```

---

## 3.6 Dockerfile

Dockerfile descreve como uma imagem deve ser construída.

Exemplo:

```dockerfile
FROM python:3.12

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "app.py"]
```

---

## 3.7 Principais Instruções Dockerfile

| Instrução | Função |
|---|---|
| `FROM` | Imagem base |
| `WORKDIR` | Diretório de trabalho |
| `COPY` | Copia arquivos |
| `RUN` | Executa comando durante o build |
| `ENV` | Define variável |
| `EXPOSE` | Documenta uma porta |
| `CMD` | Comando padrão |
| `ENTRYPOINT` | Processo principal |

---

## 3.8 Build

Criar imagem:

```bash
docker build -t minha-imagem .
```

Executar:

```bash
docker run minha-imagem
```

---

## 3.9 Volumes

Containers são efêmeros.

Quando um container é removido, arquivos armazenados somente no filesystem do container podem ser perdidos.

Volumes permitem persistência.

```text
Container
    ↓
 Volume
    ↓
Dados Persistentes
```

Exemplo:

```bash
docker run -v dados:/app/data minha-imagem
```

---

## 3.10 Bind Mount

Permite mapear um diretório da máquina para dentro do container.

```text
Host                    Container

./terraform   ───────→   /terraform
```

Muito útil para utilizar Terraform dentro de Docker.

---

## 3.11 Docker Compose

Docker Compose permite definir múltiplos serviços através de YAML.

Exemplo:

```yaml
services:

  app:
    build: .
    ports:
      - "8000:8000"

  database:
    image: postgres
```

Executar:

```bash
docker compose up
```

Em background:

```bash
docker compose up -d
```

Encerrar:

```bash
docker compose down
```

---

# 4. DevOps e Infraestrutura como Código

## 4.1 DevOps

DevOps combina práticas de desenvolvimento e operações para melhorar a entrega de software.

Objetivos comuns:

- automação;
- colaboração;
- entregas frequentes;
- observabilidade;
- confiabilidade;
- feedback rápido.

---

## 4.2 O que é Infraestrutura?

Infraestrutura pode envolver:

```text
Infrastructure
│
├── Compute
├── Network
├── Storage
├── Databases
├── Security
├── Load Balancers
├── Containers
├── Monitoring
└── Data Platforms
```

IaC permite representar muitos desses componentes em código.

---

## 4.3 Declarativo x Imperativo

### Imperativo

Descreve os passos.

```text
1. Crie uma rede
2. Crie uma subnet
3. Crie um servidor
4. Conecte o servidor à subnet
```

### Declarativo

Descreve o resultado esperado.

```text
Quero:

- 1 VPC
- 2 Subnets
- 3 servidores
```

Terraform é predominantemente declarativo.

---

## 4.4 Idempotência

Idempotência significa que executar repetidamente uma operação deve convergir para o mesmo estado desejado.

Se a infraestrutura já está correta:

```bash
terraform apply
```

não deveria recriar tudo sem necessidade.

Fluxo:

```text
Estado desejado
      ↓
Comparação
      ↓
Estado atual
      ↓
Diferença?
 ┌────┴────┐
Não       Sim
 ↓         ↓
Nada    Alteração
```

---

## 4.5 Infrastructure Drift

Drift acontece quando a infraestrutura real diverge da configuração gerenciada.

Exemplo:

```text
Terraform:

instance_type = t3.micro

Cloud alterada manualmente:

instance_type = t3.large
```

Existe agora uma diferença entre:

```text
Configuration ≠ Infrastructure
```

O `terraform plan` ajuda a identificar essas diferenças.

---

## 4.6 CI/CD com Terraform

Terraform pode fazer parte de pipelines.

```text
Developer
    ↓
Git Push
    ↓
CI Pipeline
    ↓
terraform fmt
    ↓
terraform validate
    ↓
terraform plan
    ↓
Review
    ↓
terraform apply
```

O `apply` normalmente exige controles mais rigorosos que `validate` e `plan`.

---

## 4.7 GitOps

GitOps utiliza um repositório Git como fonte de verdade para configurações.

Benefícios:

- versionamento;
- revisão;
- auditoria;
- rollback do código;
- colaboração.

---

## 4.8 Segurança

Boas práticas:

- não armazenar secrets no Git;
- utilizar mínimo privilégio;
- revisar planos antes do apply;
- proteger o Terraform State;
- utilizar state remoto quando necessário;
- restringir permissões do pipeline;
- manter providers atualizados de forma controlada.

---

# 5. Terraform — Fundamentos Parte 1

## 5.1 HCL

Terraform utiliza a **HashiCorp Configuration Language (HCL)**.

Exemplo:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = "t3.micro"
}
```

---

## 5.2 Blocks

Estrutura:

```hcl
BLOCK_TYPE "LABEL_1" "LABEL_2" {
  ARGUMENT = VALUE
}
```

Exemplo:

```hcl
resource "aws_instance" "web" {
  instance_type = "t3.micro"
}
```

Onde:

```text
resource       → tipo de bloco
aws_instance   → tipo do recurso
web            → nome lógico
instance_type  → argumento
t3.micro       → valor
```

---

## 5.3 Provider

Provider é o componente que permite ao Terraform conversar com uma API externa.

```text
Terraform
    ↓
Provider AWS
    ↓
AWS API
```

Exemplo:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

---

## 5.4 Terraform Registry

Terraform Registry disponibiliza:

- providers;
- modules;
- documentação;
- recursos;
- data sources.

Ao utilizar um recurso, a documentação do provider é uma referência importante para conhecer:

- argumentos obrigatórios;
- argumentos opcionais;
- atributos;
- exemplos.

---

## 5.5 Resources

Resources representam objetos que Terraform gerencia.

Exemplos:

```text
aws_instance
aws_vpc
aws_subnet
azurerm_resource_group
databricks_cluster
```

Sintaxe:

```hcl
resource "TIPO" "NOME" {
}
```

---

## 5.6 Referências

Recursos podem utilizar atributos de outros recursos.

Exemplo conceitual:

```hcl
resource "aws_subnet" "data" {
  vpc_id = aws_vpc.main.id
}
```

A expressão:

```hcl
aws_vpc.main.id
```

cria uma dependência implícita.

Terraform sabe que a VPC precisa existir antes da subnet.

---

## 5.7 Core Terraform Workflow

```text
Write
  ↓
Init
  ↓
Validate
  ↓
Plan
  ↓
Apply
```

---

## 5.8 terraform init

Inicializa o diretório.

```bash
terraform init
```

Pode realizar:

- download de providers;
- inicialização do backend;
- download de modules;
- preparação do diretório.

---

## 5.9 terraform fmt

Formata arquivos Terraform.

```bash
terraform fmt
```

É útil para manter padrão de código.

---

## 5.10 terraform validate

Valida a configuração.

```bash
terraform validate
```

Ajuda a identificar erros estruturais e de configuração.

---

## 5.11 terraform plan

Gera um plano de execução.

```bash
terraform plan
```

Terraform compara:

```text
Configuration
     +
State
     +
Provider
     ↓
Execution Plan
```

Símbolos comuns:

```text
+ create
~ update
- destroy
```

---

## 5.12 terraform apply

Executa as alterações.

```bash
terraform apply
```

Fluxo:

```text
Configuration
      ↓
Plan
      ↓
Confirmation
      ↓
Provider API
      ↓
Infrastructure
      ↓
State atualizado
```

---

## 5.13 Dependency Lock File

O arquivo:

```text
.terraform.lock.hcl
```

registra informações sobre dependências de providers.

Ajuda a garantir que diferentes execuções utilizem versões compatíveis das dependências.

Normalmente deve ser versionado no Git.

---

## 5.14 Variáveis

Exemplo:

```hcl
variable "region" {
  type        = string
  description = "AWS region"
  default     = "us-east-1"
}
```

Utilização:

```hcl
provider "aws" {
  region = var.region
}
```

---

# 6. Terraform — Fundamentos Parte 2

## 6.1 Tipos de Variáveis

Terraform suporta tipos como:

```text
string
number
bool
list
set
map
tuple
object
```

Exemplo:

```hcl
variable "instance_count" {
  type    = number
  default = 2
}
```

---

## 6.2 List

```hcl
variable "subnets" {
  type = list(string)

  default = [
    "subnet-a",
    "subnet-b"
  ]
}
```

Acesso:

```hcl
var.subnets[0]
```

---

## 6.3 Map

```hcl
variable "instance_types" {
  type = map(string)

  default = {
    dev  = "t3.micro"
    prod = "t3.large"
  }
}
```

Acesso:

```hcl
var.instance_types["dev"]
```

---

## 6.4 Object

```hcl
variable "server" {
  type = object({
    name = string
    cpu  = number
  })
}
```

Objetos são úteis para representar configurações estruturadas.

---

## 6.5 terraform.tfvars

Podemos separar declaração e valores.

`variables.tf`:

```hcl
variable "region" {
  type = string
}
```

`terraform.tfvars`:

```hcl
region = "us-east-1"
```

---

## 6.6 Outputs

Outputs expõem valores produzidos pela infraestrutura.

```hcl
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

Visualizar:

```bash
terraform output
```

Ou:

```bash
terraform output instance_ip
```

---

## 6.7 Organização dos Arquivos

Terraform lê os arquivos `.tf` do diretório como uma única configuração.

Uma organização comum:

```text
terraform/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

Os nomes ajudam na organização humana, mas os arquivos fazem parte da mesma configuração.

---

## 6.8 Modules

Modules permitem reutilizar e organizar configurações.

Exemplo:

```text
project/
├── main.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Uso:

```hcl
module "network" {
  source = "./modules/network"

  cidr = "10.0.0.0/16"
}
```

---

## 6.9 Root Module e Child Module

A configuração principal é chamada de **Root Module**.

Módulos chamados por ela são **Child Modules**.

```text
Root Module
│
├── Network Module
├── Compute Module
└── Security Module
```

---

## 6.10 Inputs e Outputs entre Módulos

```text
Root Module
    │
    │ Input
    ↓
Network Module
    │
    │ Output
    ↓
VPC ID
```

Isso reduz acoplamento e melhora reutilização.

---

## 6.11 Terraform State

Terraform precisa saber quais recursos reais correspondem aos recursos declarados.

Essa informação é mantida no **State**.

Arquivo padrão:

```text
terraform.tfstate
```

O state pode conter:

- IDs;
- atributos;
- relações;
- metadados;
- informações necessárias para gerenciar os recursos.

---

## 6.12 Por que o State é importante?

Considere:

```hcl
resource "aws_instance" "web" {
}
```

Terraform precisa saber qual instância da AWS corresponde a:

```text
aws_instance.web
```

O State mantém esse mapeamento.

```text
Terraform Resource
aws_instance.web
        ↓
State
        ↓
AWS Resource
i-xxxxxxxx
```

---

## 6.13 State não deve ser editado manualmente

Alterar `terraform.tfstate` manualmente pode causar inconsistências.

Terraform possui comandos específicos para operações sobre state.

Listar:

```bash
terraform state list
```

Inspecionar:

```bash
terraform state show RESOURCE
```

---

## 6.14 Remote State

Em projetos colaborativos, armazenar state apenas na máquina local é problemático.

```text
Developer A → state A
Developer B → state B
```

Com Remote State:

```text
Developer A ─┐
             ├──→ Remote State
Developer B ─┘
```

Benefícios:

- compartilhamento;
- colaboração;
- centralização;
- integração com pipelines;
- possibilidade de mecanismos de locking, conforme o backend utilizado.

---

## 6.15 State Locking

Duas operações simultâneas modificando o mesmo state podem causar problemas.

```text
Apply A ─┐
         ├── State
Apply B ─┘
```

Locking busca evitar modificações concorrentes.

---

## 6.16 Terraform Functions

Terraform possui funções internas.

Exemplos de categorias:

- String;
- Numeric;
- Collection;
- Encoding;
- Filesystem;
- Date/Time.

Exemplos:

```hcl
upper("terraform")
```

```hcl
length(["a", "b", "c"])
```

```hcl
merge(
  { env = "dev" },
  { team = "data" }
)
```

---

## 6.17 Resource Graph

Terraform cria um grafo de dependências.

Exemplo:

```text
VPC
 ↓
Subnet
 ↓
Network Interface
 ↓
Instance
```

Isso permite determinar:

- ordem;
- dependências;
- recursos independentes;
- operações que podem ser paralelizadas.

---

# 7. Terraform — Fundamentos Parte 3

## 7.1 Provisioners

Provisioners permitem executar ações adicionais durante o lifecycle de recursos.

Tipos estudados:

- `local-exec`;
- `remote-exec`;
- `file`.

Provisioners devem ser utilizados com cuidado.

Terraform é principalmente uma ferramenta de provisionamento de infraestrutura, não uma ferramenta completa de gerenciamento de configuração.

---

## 7.2 local-exec

Executa um comando na máquina onde Terraform está rodando.

Exemplo:

```hcl
provisioner "local-exec" {
  command = "echo Infrastructure created"
}
```

---

## 7.3 remote-exec

Executa comandos em um recurso remoto.

Exemplo conceitual:

```hcl
provisioner "remote-exec" {
  inline = [
    "sudo apt update",
    "sudo apt install nginx -y"
  ]
}
```

Normalmente precisa de configuração de conexão.

---

## 7.4 file

Permite copiar arquivos.

```hcl
provisioner "file" {
  source      = "app.conf"
  destination = "/tmp/app.conf"
}
```

---

## 7.5 Connection

Exemplo conceitual:

```hcl
connection {
  type        = "ssh"
  host        = self.public_ip
  user        = "ubuntu"
  private_key = file("key.pem")
}
```

---

## 7.6 Creation-Time e Destroy-Time

Provisioner padrão:

```text
Resource criado
      ↓
Provisioner executado
```

Também pode existir lógica executada durante destruição.

```text
Destroy solicitado
      ↓
Destroy-Time Provisioner
      ↓
Resource removido
```

---

## 7.7 Por que evitar excesso de Provisioners?

Provisioners adicionam operações que podem ser difíceis de representar corretamente no modelo declarativo.

Quando possível, preferir:

- imagens previamente configuradas;
- cloud-init/user data;
- serviços gerenciados;
- ferramentas específicas de configuração;
- containers.

---

## 7.8 count

Permite criar múltiplas instâncias.

```hcl
resource "aws_instance" "worker" {
  count = 3

  instance_type = "t3.micro"
}
```

Referência:

```hcl
count.index
```

---

## 7.9 for_each

Permite criar recursos a partir de uma coleção.

```hcl
resource "aws_instance" "server" {
  for_each = toset(["dev", "test", "prod"])

  tags = {
    Name = each.key
  }
}
```

---

## 7.10 Condicionais

Sintaxe:

```hcl
condition ? true_value : false_value
```

Exemplo:

```hcl
instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"
```

---

## 7.11 Troubleshooting

Quando Terraform apresenta problemas, alguns comandos importantes são:

```bash
terraform fmt
terraform validate
terraform plan
terraform state list
terraform state show RESOURCE
terraform providers
```

Uma abordagem útil:

```text
Erro
 ↓
Validar sintaxe
 ↓
Validar Provider
 ↓
Validar credenciais
 ↓
Analisar Plan
 ↓
Analisar State
 ↓
Analisar recurso no Provider
```

---

# 8. Deploy de Infraestrutura e API na AWS

## 8.1 Arquitetura de uma Aplicação de Machine Learning

Uma aplicação de ML pode ser composta por:

```text
Usuário
   ↓
Aplicação Web
   ↓
API
   ↓
Modelo de ML
   ↓
Predição
```

A infraestrutura necessária pode ser provisionada com Terraform.

---

## 8.2 Separação entre Modelo e Infraestrutura

É importante separar:

```text
Código da Aplicação
Código do Modelo
Infraestrutura
```

Terraform cuida principalmente da infraestrutura.

Docker pode empacotar a aplicação.

---

## 8.3 API

Uma API permite expor funcionalidades do modelo através de HTTP.

Exemplo:

```text
POST /predict

Request:
{
  "feature_1": 10,
  "feature_2": 20
}

Response:
{
  "prediction": 1
}
```

---

## 8.4 Deploy Local

Antes de provisionar infraestrutura na Cloud, é útil validar:

- modelo;
- API;
- dependências;
- container;
- portas.

Fluxo:

```text
Código
 ↓
Teste Local
 ↓
Docker
 ↓
Teste do Container
 ↓
Cloud Deploy
```

---

## 8.5 WSGI

WSGI significa **Web Server Gateway Interface**.

É uma especificação para comunicação entre servidores web e aplicações Python compatíveis.

Arquitetura simplificada:

```text
Cliente
  ↓
Web Server / WSGI Server
  ↓
Aplicação Python
  ↓
Resposta
```

---

## 8.6 Terraform + Docker + AWS

```text
Application
    ↓
Docker Image
    ↓
AWS Infrastructure
    ↑
Terraform
```

Terraform pode provisionar os recursos necessários, enquanto Docker define o ambiente da aplicação.

---

# 9. AWS ECS, Fargate e Application Load Balancer

## 9.1 Amazon ECS

Amazon Elastic Container Service (ECS) é um serviço de orquestração de containers da AWS.

Conceitos importantes:

```text
ECS
├── Cluster
├── Task Definition
├── Task
└── Service
```

---

## 9.2 Cluster

Cluster é um agrupamento lógico onde workloads ECS são executados.

---

## 9.3 Task Definition

Task Definition funciona como uma especificação da aplicação.

Pode definir:

- imagem;
- CPU;
- memória;
- portas;
- variáveis de ambiente;
- logging;
- IAM Roles.

---

## 9.4 Task

Uma Task é uma instância em execução de uma Task Definition.

```text
Task Definition
      ↓
     Task
```

---

## 9.5 Service

Service mantém uma quantidade desejada de Tasks em execução.

Exemplo:

```text
Desired Count = 3

ECS Service
├── Task 1
├── Task 2
└── Task 3
```

Se uma Task falhar, o serviço pode iniciar outra.

---

## 9.6 AWS Fargate

Fargate permite executar containers sem gerenciar diretamente servidores EC2.

```text
Container
   ↓
ECS
   ↓
Fargate
   ↓
AWS gerencia infraestrutura subjacente
```

Isso reduz a responsabilidade operacional sobre servidores.

---

## 9.7 CloudWatch

CloudWatch oferece recursos de observabilidade.

Pode ser utilizado para:

- logs;
- métricas;
- alarmes;
- monitoramento.

No ECS:

```text
Container
    ↓
Logs
    ↓
CloudWatch Log Group
```

---

## 9.8 Application Load Balancer

ALB distribui tráfego HTTP/HTTPS.

```text
Users
  ↓
ALB
  ↓
Target Group
 ├── Task
 ├── Task
 └── Task
```

---

## 9.9 Target Group

Target Group representa o conjunto de destinos para onde o ALB encaminha tráfego.

Também pode executar Health Checks.

```text
ALB
 ↓
Target Group
 ↓
Healthy Targets
```

---

## 9.10 Listener

Listener verifica conexões em determinada porta e protocolo.

Exemplo:

```text
Listener
Port 80 / HTTP
      ↓
Target Group
```

---

# 10. Networking e Segurança na AWS

## 10.1 VPC

Virtual Private Cloud (VPC) é uma rede virtual isolada dentro da AWS.

Exemplo:

```text
VPC
10.0.0.0/16
```

Dentro dela podem existir múltiplas subnets.

---

## 10.2 CIDR

CIDR define intervalos de endereços IP.

Exemplo:

```text
10.0.0.0/16
```

Subnets:

```text
10.0.1.0/24
10.0.2.0/24
```

---

## 10.3 Subnets

Subnet divide a rede.

```text
VPC
│
├── Public Subnet
│
└── Private Subnet
```

Também podem ser distribuídas entre Availability Zones.

```text
VPC
├── AZ-A
│   └── Subnet A
└── AZ-B
    └── Subnet B
```

---

## 10.4 Security Groups

Security Group funciona como firewall virtual associado a recursos.

Possui:

```text
Inbound Rules
Outbound Rules
```

Exemplo conceitual:

```text
Internet
   ↓
ALB Security Group
   ↓
ECS Security Group
   ↓
Container
```

Uma estratégia melhor do que liberar o container para toda a internet é permitir tráfego vindo apenas do Security Group do ALB.

---

## 10.5 IAM

Identity and Access Management controla identidade e autorização na AWS.

Conceitos:

- Users;
- Groups;
- Roles;
- Policies.

---

## 10.6 IAM Policy

Policy define permissões.

Conceitualmente:

```text
Principal
   ↓
Policy
   ↓
Action
   ↓
Resource
```

---

## 10.7 IAM Role

Role representa um conjunto de permissões que pode ser assumido por uma entidade ou serviço.

Exemplo:

```text
ECS Task
   ↓
IAM Role
   ↓
Permissão
   ↓
AWS Service
```

---

## 10.8 Least Privilege

O princípio do mínimo privilégio determina que uma entidade deve receber somente as permissões necessárias.

Evitar:

```text
Action: *
Resource: *
```

quando permissões mais específicas forem suficientes.

---

## 10.9 Outputs

Terraform Outputs podem expor informações úteis após o deploy.

Exemplo:

```hcl
output "alb_dns" {
  value = aws_lb.app.dns_name
}
```

Depois:

```bash
terraform output alb_dns
```

---

# 11. AWS EMR e Apache Flink

## 11.1 Amazon EMR

Amazon EMR é um serviço AWS voltado à execução de frameworks de processamento distribuído.

Pode ser utilizado para workloads de Big Data e Engenharia de Dados.

---

## 11.2 Processamento Distribuído

Em vez de processar tudo em uma única máquina:

```text
Dataset
   ↓
Machine
```

o trabalho pode ser distribuído:

```text
Dataset
   ↓
Cluster
├── Worker 1
├── Worker 2
├── Worker 3
└── Worker 4
```

Benefícios potenciais:

- paralelismo;
- escalabilidade;
- processamento de grandes volumes.

---

## 11.3 Estrutura de Cluster EMR

Dependendo da configuração e do modelo de cluster, os nós podem exercer diferentes funções.

Conceitualmente:

```text
EMR Cluster
│
├── Primary Node
├── Core Nodes
└── Task Nodes
```

---

## 11.4 Apache Flink

Apache Flink é um framework de processamento distribuído.

É especialmente conhecido por processamento de streams, embora também possa trabalhar com diferentes workloads de processamento.

Conceitos relevantes:

- paralelismo;
- estado;
- processamento distribuído;
- streaming.

---

## 11.5 EMR + Flink

```text
Data Source
     ↓
Amazon EMR
     ↓
Apache Flink
     ↓
Distributed Processing
     ↓
Output
```

---

## 11.6 Provisionamento Manual x IaC

### Manual

```text
AWS Console
 ↓
Configurar EMR
 ↓
Selecionar Nodes
 ↓
Configurar IAM
 ↓
Configurar Network
```

### Terraform

```text
Terraform Code
 ↓
terraform plan
 ↓
terraform apply
 ↓
EMR Cluster
```

A segunda abordagem melhora principalmente:

- repetibilidade;
- versionamento;
- padronização;
- automação.

---

## 11.7 Segurança no EMR

Clusters precisam de permissões para acessar recursos AWS.

Isso pode envolver:

- IAM Roles;
- Instance Profiles;
- Security Groups.

---

## 11.8 EMR Service Role

Permite que o serviço EMR execute determinadas operações na AWS.

---

## 11.9 EC2 Instance Profile

As instâncias EC2 do cluster também precisam de permissões.

Conceitualmente:

```text
EMR
 ↓
EC2 Instance
 ↓
Instance Profile
 ↓
IAM Role
 ↓
AWS Resources
```

---

# 12. Engenharia de Dados com EMR e Flink

## 12.1 Arquitetura

Um cluster distribuído depende de diferentes componentes:

```text
AWS
│
├── VPC
├── Subnets
├── Security Groups
├── IAM Roles
└── EMR Cluster
       ↓
    Apache Flink
```

Terraform permite provisionar esses componentes de forma coordenada.

---

## 12.2 Availability Zones

Regiões Cloud normalmente são divididas em múltiplas zonas.

```text
AWS Region
│
├── Availability Zone A
├── Availability Zone B
└── Availability Zone C
```

Distribuir recursos entre zonas pode fazer parte de arquiteturas de alta disponibilidade.

---

## 12.3 SSH

SSH permite acesso remoto seguro a máquinas.

Autenticação pode utilizar chaves.

```text
Client
  ↓
Private Key
  ↓
SSH
  ↓
Remote Host
```

A chave privada deve ser protegida.

---

## 12.4 Deploy

Workflow:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Depois do deploy:

```text
Terraform
   ↓
AWS
   ↓
EMR Cluster
   ↓
Flink Job
```

---

## 12.5 Execução de Job

Conceitualmente:

```text
Input Data
    ↓
Flink Job
    ↓
Distributed Operators
    ↓
Workers
    ↓
Result
```

---

## 12.6 Paralelismo

Um processamento pode ser dividido em múltiplas unidades.

```text
Data
├── Partition 1 → Worker A
├── Partition 2 → Worker B
├── Partition 3 → Worker C
└── Partition 4 → Worker D
```

O ganho depende de fatores como:

- volume;
- particionamento;
- recursos;
- operações;
- transferência de dados;
- distribuição da carga.

---

## 12.7 Destruição

Recursos Cloud podem gerar custos enquanto estiverem ativos.

Após laboratórios:

```bash
terraform destroy
```

O plano de destruição deve ser revisado antes da confirmação.

---

# 13. Checkpoint — Engenharia de Dados na Nuvem

## 13.1 Papel da Engenharia de Dados

Engenharia de Dados trabalha com sistemas responsáveis por:

- ingestão;
- transformação;
- armazenamento;
- qualidade;
- disponibilização;
- processamento de dados.

---

## 13.2 Pipeline

Exemplo:

```text
Source
  ↓
Ingestion
  ↓
Raw Storage
  ↓
Processing
  ↓
Curated Data
  ↓
Analytics / ML
```

A infraestrutura necessária para executar esse pipeline também pode ser gerenciada como código.

---

## 13.3 IaC aplicada a Dados

```text
Git Repository
      ↓
Terraform
      ↓
Cloud
      ↓
Data Infrastructure
      ↓
Processing Engine
      ↓
Data Pipeline
```

Isso permite que infraestrutura e pipelines façam parte de processos de engenharia reproduzíveis.

---

## 13.4 Infraestrutura x Pipeline

É importante diferenciar:

```text
Terraform
   ↓
Cria infraestrutura

Spark / Flink
   ↓
Processa dados
```

Terraform não substitui Spark ou Flink.

Terraform prepara e gerencia os recursos onde esses workloads podem ser executados.

---

# 14. Machine Learning Distribuído com PySpark no EMR

## 14.1 Apache Spark

Apache Spark é um engine de processamento distribuído.

Arquitetura simplificada:

```text
Application
    ↓
Driver
    ↓
Executors
├── Executor 1
├── Executor 2
└── Executor 3
```

---

## 14.2 PySpark

PySpark é a API Python do Apache Spark.

Exemplo:

```python
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder
    .appName("example")
    .getOrCreate()
)
```

---

## 14.3 DataFrame

Leitura:

```python
df = spark.read.parquet("input/")
```

Transformação:

```python
result = df.filter(df.status == "ACTIVE")
```

Escrita:

```python
result.write.parquet("output/")
```

---

## 14.4 Transformations e Actions

Spark trabalha com avaliação lazy.

Transformações:

```python
df.filter(...)
df.select(...)
df.groupBy(...)
```

Actions:

```python
df.count()
df.collect()
df.show()
```

As transformações constroem um plano; uma Action dispara a execução necessária.

---

## 14.5 Partitions

Partitions representam divisões dos dados utilizadas durante o processamento.

```text
Dataset
├── Partition 1
├── Partition 2
├── Partition 3
└── Partition 4
```

Essas partições podem ser processadas em paralelo pelos executors.

---

## 14.6 Driver

Driver coordena a aplicação Spark.

Responsabilidades incluem:

- criar o contexto da aplicação;
- construir planos;
- coordenar execução;
- distribuir tarefas.

---

## 14.7 Executors

Executors executam tarefas nos workers.

```text
Driver
  ↓
Tasks
  ↓
Executors
```

---

## 14.8 Infraestrutura Modular

Para um projeto mais complexo, Terraform pode ser separado em módulos.

```text
Terraform
│
├── Storage Module
├── Security Module
├── Processing Module
└── Bootstrap Module
```

---

## 14.9 Storage Module

Responsável por recursos relacionados ao armazenamento.

Pode separar:

```text
Raw Data
Processed Data
Model Artifacts
Logs
```

---

## 14.10 Security Module

Pode concentrar:

- IAM;
- Security Groups;
- Roles;
- Policies;
- Instance Profiles.

---

## 14.11 Processing Module

Responsável pelo cluster de processamento.

```text
Processing Module
      ↓
EMR Cluster
      ↓
Spark
```

---

## 14.12 Bootstrap

Bootstrap executa configurações durante a inicialização de máquinas ou clusters.

Pode ser utilizado para:

- instalar bibliotecas;
- configurar dependências;
- preparar ambiente.

---

## 14.13 Remote State

Projetos maiores se beneficiam de state centralizado.

```text
Developer
    ↓
Terraform
    ↓
Remote Backend
    ↓
State
```

O backend deve ser protegido porque o state pode conter informações sensíveis da infraestrutura.

---

## 14.14 Parquet

Apache Parquet é um formato de armazenamento colunar.

Em vez de organizar os dados prioritariamente por linha:

```text
Linha 1 → id, nome, idade
Linha 2 → id, nome, idade
Linha 3 → id, nome, idade
```

a organização colunar favorece leitura por coluna.

```text
id    → [...]
nome  → [...]
idade → [...]
```

---

## 14.15 Benefícios do Parquet

Entre os benefícios:

- armazenamento colunar;
- compressão eficiente;
- schema;
- leitura seletiva de colunas;
- adequado para processamento analítico.

Exemplo:

```python
df = spark.read.parquet("data/")
```

---

## 14.16 Machine Learning Distribuído

Um pipeline pode seguir:

```text
Data
 ↓
Cleaning
 ↓
Feature Engineering
 ↓
Training
 ↓
Evaluation
 ↓
Model
```

Com Spark, determinadas etapas podem utilizar processamento distribuído.

---

# 15. Azure com Terraform

## 15.1 Microsoft Azure

Azure organiza infraestrutura através de diferentes níveis e recursos.

Conceitos utilizados:

```text
Subscription
    ↓
Resource Group
    ↓
Resources
```

---

## 15.2 Azure CLI

Azure CLI permite interagir com Azure através do terminal.

Autenticação:

```bash
az login
```

Terraform pode utilizar a autenticação configurada de acordo com o ambiente e a estratégia adotada.

---

## 15.3 Azure Provider

Exemplo:

```hcl
terraform {
  required_providers {
    azurerm = {
      source = "hashicorp/azurerm"
    }
  }
}

provider "azurerm" {
  features {}
}
```

---

## 15.4 Resource Group

Resource Group é um container lógico para recursos Azure.

```text
Resource Group
│
├── Virtual Network
├── Virtual Machine
├── Network Interface
└── Outros Recursos
```

---

## 15.5 Virtual Network

VNet é a rede virtual no Azure.

```text
VNet
10.0.0.0/16
```

---

## 15.6 Subnet

Uma VNet pode possuir subnets.

```text
VNet
├── Subnet A
└── Subnet B
```

---

## 15.7 Network Interface

NIC conecta uma máquina virtual à rede.

```text
Virtual Machine
      ↓
Network Interface
      ↓
Subnet
      ↓
Virtual Network
```

---

## 15.8 Virtual Machine

Máquinas virtuais Azure representam recursos de compute.

Configurações podem envolver:

- tamanho;
- sistema operacional;
- disco;
- rede;
- autenticação.

---

## 15.9 Arquitetura

```text
Resource Group
      ↓
Virtual Network
      ↓
Subnet
      ↓
Network Interface
      ↓
Virtual Machine
```

Essas relações formam dependências que Terraform pode representar no Resource Graph.

---

## 15.10 terraform graph

Terraform pode gerar representação do grafo.

```bash
terraform graph
```

O grafo ajuda a compreender dependências entre recursos.

---

## 15.11 Workflow

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Destruição:

```bash
terraform destroy
```

---

# 16. Multi-Cloud com Terraform

## 16.1 O que é Multi-Cloud?

Multi-Cloud significa utilizar serviços de mais de um provedor de Cloud.

Exemplo:

```text
Infrastructure
├── AWS
└── Azure
```

---

## 16.2 Motivações

Possíveis razões:

- requisitos organizacionais;
- utilização de serviços específicos;
- estratégia de fornecedores;
- distribuição geográfica;
- aquisições e ambientes legados.

Multi-Cloud também aumenta a complexidade operacional, portanto não deve ser tratado automaticamente como melhor arquitetura.

---

## 16.3 Desafios

### Segurança

Cada provider possui modelos próprios de identidade.

### Networking

Conectar Clouds pode exigir arquiteturas adicionais.

### Observabilidade

Logs e métricas ficam distribuídos.

### Custos

Cada provedor possui modelos diferentes.

### Conhecimento

Equipes precisam conhecer múltiplas plataformas.

### Governança

Políticas precisam ser consistentes entre ambientes.

---

## 16.4 Terraform e Multi-Cloud

Terraform fornece uma linguagem e workflow semelhantes para múltiplos providers.

```text
             Terraform
            /         \
           ↓           ↓
     AWS Provider   Azure Provider
           ↓           ↓
          AWS         Azure
```

---

## 16.5 Múltiplos Providers

Exemplo conceitual:

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "azurerm" {
  features {}
}
```

---

## 16.6 Organização

```text
terraform/
├── providers.tf
├── variables.tf
├── main.tf
└── modules/
    ├── aws/
    └── azure/
```

---

## 16.7 Módulo AWS

Pode encapsular recursos específicos:

```text
modules/aws/
├── main.tf
├── variables.tf
└── outputs.tf
```

---

## 16.8 Módulo Azure

```text
modules/azure/
├── main.tf
├── variables.tf
└── outputs.tf
```

---

## 16.9 Dependency Graph

Se recursos AWS e Azure não dependem uns dos outros, Terraform pode tratá-los como ramos independentes do grafo.

```text
Terraform
├── AWS Resource
└── Azure Resource
```

---

## 16.10 Debug

Problemas Multi-Cloud podem envolver:

```text
Erro
├── Terraform
├── AWS Provider
├── Azure Provider
├── AWS Authentication
├── Azure Authentication
├── Resource Configuration
└── State
```

Identificar a camada onde ocorreu o problema ajuda no troubleshooting.

---

# 17. Databricks com Terraform

## 17.1 Databricks

Databricks é uma plataforma de dados baseada em tecnologias de processamento distribuído e arquitetura Lakehouse.

Casos de uso incluem:

- ETL;
- ELT;
- Engenharia de Dados;
- Data Science;
- Machine Learning;
- processamento distribuído;
- analytics.

---

## 17.2 Workspace

Workspace fornece ambiente colaborativo para componentes como:

```text
Databricks Workspace
│
├── Notebooks
├── Compute
├── Jobs
└── Outros recursos
```

---

## 17.3 Cluster

Cluster fornece recursos computacionais para workloads.

Conceitualmente:

```text
Cluster
│
├── Driver
└── Workers
    ├── Worker 1
    ├── Worker 2
    └── Worker N
```

---

## 17.4 Driver e Workers

### Driver

Coordena a aplicação Spark.

### Workers

Executam as tarefas distribuídas.

---

## 17.5 Databricks Provider

Terraform pode utilizar um provider Databricks.

Arquitetura:

```text
Terraform
    ↓
Databricks Provider
    ↓
Databricks API
    ↓
Workspace Resources
```

---

## 17.6 Projeto Modular

```text
terraform/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
└── modules/
    ├── cluster/
    ├── notebook/
    └── job/
```

---

## 17.7 Cluster Module

Pode definir configurações como:

- runtime;
- tipo de node;
- workers;
- autoscaling;
- configurações Spark.

Fluxo:

```text
Terraform
   ↓
Cluster Module
   ↓
Databricks Cluster
```

---

## 17.8 Notebook Module

Notebooks podem ser provisionados na workspace.

```text
Local Source
     ↓
Terraform
     ↓
Databricks Workspace
     ↓
Notebook
```

---

## 17.9 Job Module

Jobs permitem automatizar execução de workloads.

```text
Databricks Job
      ↓
Task
      ↓
Notebook
      ↓
Cluster
      ↓
Execution
```

---

## 17.10 Jobs e Tasks

Um Job representa uma definição de workflow.

Uma Task representa uma unidade de execução.

Exemplo:

```text
Job
├── Task 1: Ingestion
├── Task 2: Transformation
└── Task 3: Aggregation
```

---

## 17.11 Databricks CLI

Databricks CLI permite interação com a plataforma através do terminal.

Pode ser utilizada para operações de desenvolvimento, automação e configuração conforme o ambiente.

---

## 17.12 Terraform + Databricks

Fluxo completo:

```text
Git Repository
      ↓
Terraform
      ↓
Databricks Provider
      ↓
Workspace
├── Cluster
├── Notebook
└── Job
      ↓
PySpark
      ↓
Distributed Processing
```

---

## 17.13 PySpark no Databricks

Exemplo:

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.getOrCreate()

df = spark.read.parquet("/data/input")

result = (
    df
    .filter("status = 'ACTIVE'")
    .groupBy("category")
    .count()
)

result.write.mode("overwrite").parquet("/data/output")
```

---

## 17.14 Lifecycle

Provisionamento:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Execução:

```text
Cluster
  ↓
Notebook
  ↓
Job
  ↓
PySpark
```

Encerramento dos recursos gerenciados:

```bash
terraform destroy
```

---

# 18. Revisão Geral

## 18.1 Infrastructure as Code

IaC transforma a infraestrutura em uma configuração reproduzível e versionável.

```text
Infrastructure
      ↓
Code
      ↓
Git
      ↓
Automation
```

Principais características:

- declaratividade;
- automação;
- reprodutibilidade;
- versionamento;
- padronização.

---

## 18.2 Docker

Fluxo:

```text
Dockerfile
    ↓
Image
    ↓
Container
```

Principais conceitos:

- Image;
- Container;
- Registry;
- Dockerfile;
- Volume;
- Docker Compose.

---

## 18.3 Terraform

Fluxo:

```text
Configuration
     ↓
terraform init
     ↓
terraform plan
     ↓
terraform apply
     ↓
Infrastructure
     ↓
State
```

Principais conceitos:

- HCL;
- Providers;
- Resources;
- Variables;
- Outputs;
- Modules;
- State;
- Remote State;
- Functions;
- Resource Graph;
- Provisioners.

---

## 18.4 Provider

Provider conecta Terraform a uma API.

```text
Terraform
    ↓
Provider
    ↓
API
    ↓
Resource
```

---

## 18.5 Resource

Representa infraestrutura gerenciada.

```hcl
resource "provider_resource" "name" {
}
```

---

## 18.6 Variable

Entrada da configuração.

```hcl
variable "environment" {
  type = string
}
```

---

## 18.7 Output

Valor produzido:

```hcl
output "resource_id" {
  value = resource.example.id
}
```

---

## 18.8 Module

Agrupa e reutiliza configurações.

```text
Root Module
├── Network Module
├── Security Module
└── Compute Module
```

---

## 18.9 State

Mantém o mapeamento entre configuração Terraform e infraestrutura.

```text
Terraform Code
      ↓
State
      ↓
Real Resource
```

---

## 18.10 AWS

Principais componentes estudados:

```text
AWS
│
├── Compute
│   └── EC2
│
├── Networking
│   ├── VPC
│   ├── Subnets
│   └── Security Groups
│
├── Security
│   └── IAM
│
├── Containers
│   ├── ECS
│   └── Fargate
│
├── Load Balancing
│   └── ALB
│
├── Monitoring
│   └── CloudWatch
│
└── Big Data
    └── EMR
```

---

## 18.11 Azure

```text
Azure
│
├── Resource Group
├── Virtual Network
├── Subnet
├── Network Interface
└── Virtual Machine
```

---

## 18.12 Processamento Distribuído

```text
Large Dataset
     ↓
Distributed Engine
     ↓
Cluster
├── Worker 1
├── Worker 2
├── Worker 3
└── Worker N
```

Tecnologias estudadas:

- Amazon EMR;
- Apache Flink;
- Apache Spark;
- PySpark;
- Databricks.

---

## 18.13 Multi-Cloud

```text
Terraform
├── AWS Provider
│   └── AWS
└── Azure Provider
    └── Azure
```

Terraform oferece uma abordagem comum de IaC, mas cada Cloud continua possuindo seus próprios:

- serviços;
- conceitos;
- permissões;
- APIs;
- custos;
- limitações.

---

# Cheat Sheet — Terraform

## Workflow Principal

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Destruir:

```bash
terraform destroy
```

---

## Inicialização

```bash
terraform init
```

Inicializa:

- providers;
- modules;
- backend.

---

## Formatação

```bash
terraform fmt
```

---

## Validação

```bash
terraform validate
```

---

## Planejamento

```bash
terraform plan
```

Salvar plano:

```bash
terraform plan -out=tfplan
```

Aplicar plano salvo:

```bash
terraform apply tfplan
```

---

## Outputs

```bash
terraform output
```

Output específico:

```bash
terraform output NAME
```

---

## State

Listar:

```bash
terraform state list
```

Detalhes:

```bash
terraform state show RESOURCE
```

Mover endereço no state:

```bash
terraform state mv SOURCE DESTINATION
```

Remover gerenciamento do state:

```bash
terraform state rm RESOURCE
```

> `terraform state rm` remove o recurso do State, não necessariamente o recurso real no provider.

---

## Providers

```bash
terraform providers
```

---

## Graph

```bash
terraform graph
```

---

## Show

```bash
terraform show
```

---

## Version

```bash
terraform version
```

---

# Cheat Sheet — Docker

## Imagens

```bash
docker images
```

Build:

```bash
docker build -t app .
```

Remover:

```bash
docker rmi IMAGE
```

---

## Containers

Executar:

```bash
docker run IMAGE
```

Background:

```bash
docker run -d IMAGE
```

Porta:

```bash
docker run -p 8080:80 IMAGE
```

Listar:

```bash
docker ps
```

Todos:

```bash
docker ps -a
```

Parar:

```bash
docker stop CONTAINER
```

Remover:

```bash
docker rm CONTAINER
```

---

## Executar Comando

```bash
docker exec -it CONTAINER bash
```

---

## Logs

```bash
docker logs CONTAINER
```

---

## Docker Compose

Subir:

```bash
docker compose up
```

Background:

```bash
docker compose up -d
```

Encerrar:

```bash
docker compose down
```

---

# Boas Práticas de Terraform

## 1. Versionar o Código

Utilizar Git:

```text
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
└── providers.tf
```

---

## 2. Não Versionar Secrets

Evitar:

```hcl
password = "123456"
```

Preferir mecanismos seguros de autenticação e gerenciamento de secrets.

---

## 3. Revisar o Plan

Antes:

```bash
terraform apply
```

executar:

```bash
terraform plan
```

O plano deve ser revisado para identificar:

- criação inesperada;
- alteração inesperada;
- destruição inesperada.

---

## 4. Utilizar Módulos

Evitar duplicação:

```text
dev/
  network.tf

test/
  network.tf

prod/
  network.tf
```

Quando a infraestrutura possui padrão comum, considerar:

```text
modules/
└── network/
```

---

## 5. Separar Configuração de Valores

```text
variables.tf
terraform.tfvars
```

Isso facilita reutilização.

---

## 6. Proteger o State

State pode conter informações importantes ou sensíveis.

Em ambientes colaborativos:

- controlar acesso;
- considerar Remote State;
- utilizar mecanismos de proteção do backend;
- evitar exposição pública.

---

## 7. Evitar Alterações Manuais

Alterações manuais podem gerar:

```text
Infrastructure Drift
```

Sempre que possível:

```text
Change
 ↓
Terraform Code
 ↓
Git
 ↓
Plan
 ↓
Apply
```

---

## 8. Aplicar Least Privilege

Terraform e workloads devem possuir apenas as permissões necessárias.

---

## 9. Usar Nomes Consistentes

Exemplo:

```text
project-environment-resource
```

Como:

```text
data-dev-vpc
data-prod-cluster
```

---

## 10. Utilizar Tags

Tags ajudam em:

- organização;
- ownership;
- custos;
- ambientes;
- governança.

Exemplo conceitual:

```hcl
tags = {
  Environment = "dev"
  Project     = "data-platform"
  ManagedBy   = "terraform"
}
```

---

# Estrutura Recomendada de Projeto Terraform

```text
terraform/
│
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
│
└── modules/
    │
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── security/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── compute/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

---

# Fluxo Completo de IaC

```text
Requirement
    ↓
Architecture
    ↓
Terraform Code
    ↓
Git
    ↓
Code Review
    ↓
terraform fmt
    ↓
terraform validate
    ↓
terraform plan
    ↓
Review Plan
    ↓
terraform apply
    ↓
Cloud Provider
    ↓
Infrastructure
    ↓
Terraform State
```

---

# Mapa Mental da Disciplina

```text
Infrastructure as Code
│
├── DevOps
│   ├── Automation
│   ├── CI/CD
│   ├── GitOps
│   ├── Security
│   └── Compliance
│
├── Docker
│   ├── Image
│   ├── Container
│   ├── Registry
│   ├── Dockerfile
│   ├── Volume
│   └── Docker Compose
│
├── Terraform
│   │
│   ├── HCL
│   │
│   ├── Providers
│   │   ├── AWS
│   │   ├── Azure
│   │   └── Databricks
│   │
│   ├── Resources
│   ├── Variables
│   ├── Outputs
│   ├── Modules
│   ├── Functions
│   ├── Provisioners
│   ├── Resource Graph
│   │
│   └── State
│       ├── Local State
│       └── Remote State
│
├── AWS
│   │
│   ├── Compute
│   │   └── EC2
│   │
│   ├── Network
│   │   ├── VPC
│   │   ├── Subnets
│   │   └── Security Groups
│   │
│   ├── Security
│   │   └── IAM
│   │
│   ├── Containers
│   │   ├── ECS
│   │   └── Fargate
│   │
│   ├── Load Balancing
│   │   └── ALB
│   │
│   ├── Monitoring
│   │   └── CloudWatch
│   │
│   └── Data Processing
│       └── EMR
│           ├── Apache Flink
│           └── PySpark
│
├── Azure
│   ├── Resource Group
│   ├── Virtual Network
│   ├── Subnet
│   ├── Network Interface
│   └── Virtual Machine
│
├── Multi-Cloud
│   ├── AWS Provider
│   └── Azure Provider
│
└── Databricks
    ├── Workspace
    ├── Cluster
    │   ├── Driver
    │   └── Workers
    ├── Notebook
    ├── Job
    ├── PySpark
    └── Terraform Provider
```

---

# Resumo Final

A disciplina conecta conceitos de **DevOps, Cloud Computing, Engenharia de Dados e Infrastructure as Code**.

O Terraform funciona como principal ferramenta de automação:

```text
Terraform
    ↓
Providers
    ↓
Infrastructure
```

A infraestrutura é declarada em HCL e gerenciada através do workflow:

```text
Write
 ↓
Init
 ↓
Validate
 ↓
Plan
 ↓
Apply
```

O Terraform mantém um **State** para relacionar a configuração declarada com os recursos reais.

```text
Configuration
     ↓
Terraform State
     ↓
Infrastructure
```

Módulos permitem criar componentes reutilizáveis:

```text
Infrastructure
├── Network Module
├── Security Module
├── Compute Module
└── Data Module
```

Na AWS, Terraform pode automatizar desde redes e servidores até ambientes de containers e processamento distribuído:

```text
Terraform
   ↓
AWS
├── VPC
├── EC2
├── IAM
├── ECS
├── Fargate
├── ALB
└── EMR
```

Para Engenharia de Dados:

```text
Terraform
    ↓
EMR
    ↓
Spark / Flink
    ↓
Distributed Processing
    ↓
Data
```

No Azure:

```text
Terraform
    ↓
Azure Provider
    ↓
Resource Group
    ↓
VNet
    ↓
Subnet
    ↓
Virtual Machine
```

Terraform também permite trabalhar com múltiplos providers:

```text
Terraform
├── AWS
├── Azure
└── Databricks
```

No Databricks, a infraestrutura da plataforma pode ser automatizada:

```text
Terraform
    ↓
Databricks
├── Cluster
├── Notebook
└── Job
      ↓
   PySpark
      ↓
Distributed Processing
```

A ideia central é tratar infraestrutura da mesma forma que outros artefatos de Engenharia de Software:

```text
Infrastructure
      ↓
Code
      ↓
Version Control
      ↓
Review
      ↓
Automation
      ↓
Reproducible Infrastructure
```

Isso torna IaC especialmente relevante para Engenharia de Dados, onde pipelines dependem não apenas do código de transformação, mas também de uma infraestrutura reproduzível, segura e automatizada para armazenamento e processamento.
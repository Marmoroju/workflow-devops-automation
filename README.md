# Github Actions

É uma plataforma de automação integrada ao Github capaz de criar pipelines para compilar, testar, fazer deploy a partir de um evento.

## Estrutura
- Evento -> Workflow -> Jobs -> Actions

- `Workflow`: conjunto de automações definido em um arquivo `.yml`
- `Job`: grupo de etapas que rodam em um mesmo ambiente
- `Step`: cada comando ou ação dentro de um job
- `Action`: tarefa reutilizável, pode ser pública ou customizada

## Arquivo básico
São definidos dentro do diretório `.github/workflows/arquivo.yml`. 
Um arquivo básico contém:
- `name`: nome do workflow
- `on`: evento que dispara a execução
- `jobs`: lista de tarefas organizadas em etapas (steps)

O arquivo.yml pode ter qualquer nome e sua sintaxe normalmente é asim:
```bash
name: Definição do Workflow

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  validade:
    name: Validação
    runs-on ubuntu-latest
    steps:
      - name: Checkout do cídigo
        uses: actions/checkout@v3
```
## Workflows
Mais utilizados:
- on:
    - `push`: ao enviar código
    - `pull_request`: ao abrir ou atualizar uma PR
    - `schedule`: execução agendada (cron)
    - `workflow_dispatch`: execução manual
    - releases, issues, deployment...

- `Variáveis`: usadas para reaproveitar valores
- `Secrets`: armazenam dados sensíveis (tokens, senhas)
- `Contextos`: fornecem metadados do ambiente (github, env,steps, etc)

Exemplo:
```bash
name: Exemplo de Triggers

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  schedule:
    - cron: "0 3 * * *"  # executa todos os dias às 3h UTC
  workflow_dispatch:      # permite execução manual no GitHub
  release:
    types: [published]
  issues:
    types: [opened]
  deployment:
    types: [created]

jobs:
  mostrar-evento:
    runs-on: ubuntu-latest
    steps:
      - name: Exibir evento que disparou
        run: echo "Executado por: ${{ github.event_name }}"
```

## Runners
Os Runners são as máquinas virtuais do próprio Github Actions que executam os jobs.Existem dois tipos:
- `Runners Hospedados pelo Github`: ambientes pré-configurados pelo próprio github
- `Runners Auto-Hospedados`: configurados localmente pelo próprio usuário

## Configurar Github no linux

Definir conta
```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
git config --global --list
```

O GitHub não aceita mais autenticação via senha para operações Git feitas por HTTPS. Então, a melhor solução é configurar autenticação via SSH. 

Como configurar autenticação SSH no WSL para o GitHub:
1. Gere uma chave SSH no WSL. No terminal WSL, execute:
```bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
```
Quando solicitado:
- Local do arquivo: pressione Enter para aceitar o padrão (~/.ssh/id_ed25519)
- Senha: pode deixar em branco ou definir uma frase secreta

2. Adicione sua chave pública ao GitHub. Execute:
```bash
cat ~/.ssh/id_ed25519.pub
```
Copie o conteúdo que aparece (começa com ). Depois:
• 	Vá para github.com
• 	Clique na sua foto de perfil → Settings
• 	No menu lateral: SSH and GPG keys
• 	Clique em New SSH key
• 	Cole o conteúdo da chave pública
• 	Dê um nome (ex: ) e salve

3. Teste a conexão
No WSL, execute:
```bash
ssh -T git@github.com
```
Se tudo estiver certo, você verá:
```
Hi <SEU_USUARIO>! You've successfully authenticated...
```
4. Use o Git com SSH
Agora, clone repositórios usando o formato SSH:
```bash
git clone git@github.com:<seu_usuario>/seu-repositorio.git
```
Resultado
Com isso, você poderá fazer git push, pull, clone e tudo mais sem nunca digitar senha, e sem depender do Windows. É rápido, seguro e ideal para quem usa WSL.


## WORKFLOW - Criação do Ambiente ##

### 1. Criar estrutura do projeto
Criar pasta para clonar o repositório
```bash
mkdir workflow
```
Gerar AZURE_CREDENTIALS em json que será copida e colada no secrets do repositório no github
```bash
az ad sp create-for-rbac --name "mdcgithubactions" --role contributor --scopes /subscriptions/<SUBSCRIPTION_ID> --sdk-auth
```
### 2. Configurar github e credenciais
- Criar repositório no Github
- Sincronizar repositório com o diretório workflow
- Criar secrets no Github:
  - AZURE_CREDENTIALS = credencial em json
  - ADMIN_PASSWORD = SEU_PASSWD
  - ARM_SUBSCRIPTION_ID = SUBSCRIPTION_ID

### 3. Pré-configurar ambiente Azure
Criar variáveis para o Resource Group
```bash
RESOURCE_GROUP="rg-tfstate"
```
Criar Storage Account
```bash
STORAGE_ACCOUNT="tfstatecurso$RANDOM"
```
Criar Container = s3 Bucket
```bash
CONTAINER_NAME="tfstate"
```
Criar variáveis para o Location
```bash
LOCATION="eastus"
```
Criar Resource Group
```bash
az group create --name $RESOURCE_GROUP --location $LOCATION
```
Criar Storage Account
```bash
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Standard_LRS \
  --encryption-services blob
```

Criar Storage Container
```bash
az storage container create \
  --name $CONTAINER_NAME \
  --account-name $STORAGE_ACCOUNT \
  --auth-mode login
```
### 4. Configuração Github Actions

Em .github/workflows/deploy.yml, insira o workflow com workflow_dispatch e input destroy.

Ao rodar:
- `destroy: false`: Cria infra, configura e testa
- `destroy: true`: Destrói toda a infra

### 5. Commit e Push

```bash
git add .
git commit -m "Lab - Terraform + Ansible com botão de Destroy"
git push
```

### 6. Github Actions - Workflow
1. Vá até a aba Actions do GitHub
2. Escolha o workflow `Deploy Terraform to Azure`
3. Clique em Run workflow
4. Selecione `destroy = false` para criar ou `destroy = true` para destruir

### Importar Resource Group 
No arquivo deploy.yml, onde se lê `/rg-tfstate`, altere para o nome do seu `RESOURCE_GROUP`.  Pois caso tenha criado um antes de iniciar o terraform, ele não será absorvido pelo `.tfstate` e para isso é preciso importá-lo dessa forma. 
```bash
- name: Aplicar Terraform
        working-directory: infra
        env:
          ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
          TF_VAR_subscription_id: ${{ secrets.ARM_SUBSCRIPTION_ID }}
        run: |          
          terraform init
          terraform state rm azurerm_resource_group.rg || true
          terraform import azurerm_resource_group.rg /subscriptions/${{ secrets.ARM_SUBSCRIPTION_ID }}/resourceGroups/rg-tfstate 
          terraform apply -auto-approve
```

### Testar Aplicação no navegador
IP
```bash
<IP>:8081/swagger-ui/index.html
```
### Destruir Ambiente
Escolher `Destroy = true`. Depois confirmar no Azure se realmente o ambiente foi excluído.


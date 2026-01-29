# Criando seu primeiro container

### 1. Pré-requisitos

- Instalar o Docker: disponível para Windows, macOS e Linux.

- Verificar instalação:

```Bash

docker --version

```

### 2. Baixando uma imagem

Um container é baseado em uma imagem. Vamos usar a imagem oficial do nginx como exemplo:

```bash

docker pull nginx

```

Isso baixa a imagem do servidor web Nginx do Docker Hub.

### 3. Criando e executando o container

- -d → executa em segundo plano (detached mode).

- -p 8080:80 → mapeia a porta 80 do container para a porta 8080 do host.

- --name → dá um nome ao container.

- nginx → imagem usada.

### 4. Testando o container

Abra o navegador e acesse:

```bash

http://localhost:8080

```

Você verá a página inicial do Nginx, confirmando que o container está rodando.

### 5. Gerenciando containers

- Listar containers ativos:
```bash
docker ps
```

- Parar o container:
```bash
docker stop meu-primeiro-container
```

- Remover o container:
```bash
docker rm meu-primeiro-container
```


---


# Trabalhando com imagens: docker build, docker pull, docker push

As imagens Docker são a base dos containers. Elas contêm tudo o que é necessário para executar uma aplicação: código, dependências, bibliotecas e configurações. Vamos entender como criar, baixar e enviar imagens.

### 1. Criando imagens com docker build

O comando docker build é usado para construir uma imagem personalizada a partir de um arquivo Dockerfile.

**Exemplo de Dockerfile simples:**

```Dockerfile

# Usando imagem base oficial do Python
FROM python:3.10-slim

# Definindo diretório de trabalho
WORKDIR /app

# Copiando arquivos da aplicação
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

# Comando padrão ao iniciar o container
CMD ["python", "app.py"]

```

**Construindo a imagem:**

```Bash

docker build -t minha-imagem:1.0 .

```

- -t → define nome e tag da imagem.

- . → indica que o Dockerfile está no diretório atual.

### 2. Baixando imagens com docker pull

Se você quiser usar uma imagem já existente no Docker Hub ou em outro registro:

```bash

docker pull nginx:latest

```

- nginx → nome da imagem.

- latest → tag (se não especificar, o padrão é latest).

Isso baixa a imagem para o seu ambiente local.

### 3. Enviando imagens com docker push

Depois de criar sua própria imagem, você pode publicá-la em um registro (como Docker Hub) para compartilhar com outros.

**Passos:**

a. Login no Docker Hub:
```bash
docker login
```

b. Marcar a imagem com seu repositório:
```bash
docker tag minha-imagem:1.0 usuario/meu-repo:1.0
```

c. Enviar a imagem:
```bash
docker push usuario/meu-repo:1.0
```

Agora sua imagem está disponível para qualquer pessoa que fizer:

```bash
docker pull usuario/meu-repo:1.0
```









---

# Persistência de dados com Volumes

Compreender volumes é crucial para trabalhar com dados persistentes no Docker. Como vimos, contêineres são efêmeros - tudo que é criado dentro deles some quando o contêiner é removido. Volumes resolvem exatamente esse problema.

## Tipos de Armazenamento no Docker

Tipo | Descrição | Uso Principal
-- | -- | --
Volumes | Gerenciados pelo Docker (/var/lib/docker/volumes/) | Persistência de dados (modo recomendado)
Bind Mounts | Vinculam diretórios específicos do host | Desenvolvimento (compartilhar código)
tmpfs mounts | Armazenamento apenas em memória RAM | Dados temporários/sensíveis

### 1. Volumes (Gerenciados pelo Docker)

Comandos Básicos de Gerenciamento

```bash

# Criar um volume nomeado
docker volume create meu-volume

# Listar todos os volumes
docker volume ls

# Inspecionar um volume (ver detalhes como localização no host)
docker volume inspect meu-volume

# Remover um volume (se não estiver em uso)
docker volume rm meu-volume

# Remover todos os volumes não utilizados
docker volume prune

```

Usando Volumes com Contêineres

```bash

# Criar um contêiner com um volume (o Docker cria o volume automaticamente se não existir)
docker run -d --name meu-db \
  -v dados-mysql:/var/lib/mysql \
  mysql:8.0

# Especificar um volume existente explicitamente
docker run -d --name meu-app \
  -v meu-volume:/app/data \
  minha-app:latest

# Usar modo read-only para segurança
docker run -d --name app-segura \
  -v dados-app:/app/data:ro \
  minha-app:latest

```

### 2. Bind Mounts





# Comunicação entre containers: Redes Docker
# Gerenciando containers em tempo real: logs, stats, exec
# Registries e versionamento de imagens (Docker Hub, GitHub, AWS ECR)
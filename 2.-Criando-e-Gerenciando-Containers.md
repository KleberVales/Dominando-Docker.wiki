# Criando seu primeiro container

# Trabalhando com imagens: docker build, docker pull, docker push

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
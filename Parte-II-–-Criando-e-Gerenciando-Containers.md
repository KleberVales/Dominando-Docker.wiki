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



# Comunicação entre containers: Redes Docker
# Gerenciando containers em tempo real: logs, stats, exec
# Registries e versionamento de imagens (Docker Hub, GitHub, AWS ECR)
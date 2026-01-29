# Dockerizando uma aplicação Spring Boot

Dockerizar uma aplicação Spring Boot significa empacotá-la em um container para facilitar a execução, distribuição e escalabilidade. Isso elimina problemas de compatibilidade e garante que a aplicação rode de forma consistente em qualquer ambiente.


### Pré-requisitos

Ter o Docker instalado.

Uma aplicação Spring Boot já construída (geralmente um .jar gerado pelo Maven ou Gradle).

Familiaridade com o terminal.

### Estrutura do projeto

Após compilar sua aplicação, você terá algo como:
```bash
/meu-app
 ├── target/
 │    └── meu-app-0.0.1-SNAPSHOT.jar
 ├── src/
 └── Dockerfile
```

### Criando o Dockerfile

O Dockerfile define como a imagem será construída.

**Exemplo básico:**
```Dockerfile
# Usando imagem base do OpenJDK
FROM openjdk:17-jdk-slim

# Definindo diretório de trabalho
WORKDIR /app

# Copiando o JAR para dentro do container
COPY target/meu-app-0.0.1-SNAPSHOT.jar app.jar

# Expondo a porta padrão do Spring Boot
EXPOSE 8080

# Comando para rodar a aplicação
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Construindo a imagem

No diretório do projeto, execute:
```bash
docker build -t meu-springboot-app:1.0 .
```

- -t → nome e versão da imagem.

- . → indica que o Dockerfile está no diretório atual.

### Executando o container

```bash
docker run -d -p 8080:8080 --name springboot-container meu-springboot-app:1.0
```

- -p 8080:8080 → mapeia a porta do container para o host.

- --name → dá um nome ao container.

Agora, acesse no navegador:
```bash
http://localhost:8080
```

### Otimizando a imagem (multi-stage build)

Para reduzir o tamanho da imagem, podemos usar multi-stage builds:

```Dockerfile
# Etapa 1: build da aplicação
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Etapa 2: imagem final
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY --from=build /app/target/meu-app-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Publicando a imagem em um registry

Depois de dockerizar, você pode enviar sua imagem para um registry (Docker Hub, GitHub ou AWS ECR):

```bash
docker tag meu-springboot-app:1.0 usuario/meu-springboot-app:1.0
docker push usuario/meu-springboot-app:1.0
```

# Criando um Dockerfile eficiente para Java

Um Dockerfile eficiente para aplicações Java deve equilibrar performance, tamanho da imagem e facilidade de manutenção. A ideia é evitar imagens pesadas, reduzir tempo de build e garantir que a aplicação rode de forma consistente em qualquer ambiente.

### Boas práticas gerais

- Usar imagens oficiais e leves (como openjdk:17-jdk-slim ou eclipse-temurin).

- Multi-stage builds para separar o processo de compilação da execução.

- Evitar copiar arquivos desnecessários (usar .dockerignore).

- Definir variáveis de ambiente para configuração.

- Expor apenas as portas necessárias.

### Exemplo básico de Dockerfile para Java

```Dockerfile
# Imagem base leve
FROM openjdk:17-jdk-slim

# Diretório de trabalho
WORKDIR /app

# Copiar o JAR da aplicação
COPY target/minha-app.jar app.jar

# Expor porta padrão
EXPOSE 8080

# Comando de inicialização
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Esse exemplo é simples, mas gera uma imagem maior porque o JAR já precisa estar pronto.

### Dockerfile otimizado com multi-stage build

```Dockerfile
# Etapa 1: Build da aplicação
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app

# Copiar código e dependências
COPY pom.xml .
COPY src ./src

# Compilar e empacotar
RUN mvn clean package -DskipTests

# Etapa 2: Imagem final
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Copiar apenas o JAR gerado
COPY --from=build /app/target/minha-app.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Vantagens:**

A imagem final contém apenas o JRE e o JAR da aplicação.

O Maven e dependências de build não ficam na imagem final.

Redução significativa do tamanho da imagem.

### Usando .dockerignore

Crie um arquivo .dockerignore para evitar copiar arquivos desnecessários:

```bash
target/
.git
README.md
*.log
```

Isso mantém a imagem mais limpa e rápida de construir.

### Ajustes de performance

- Heap size configurável:
```Dockerfile
ENV JAVA_OPTS="-Xms512m -Xmx1024m"
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

- Camadas otimizadas: copie primeiro arquivos que mudam menos (como pom.xml) para aproveitar cache de build.

- Imagens base Alpine: reduzem tamanho, mas podem exigir ajustes em bibliotecas nativas.

### Casos de uso

Aplicações web Spring Boot → multi-stage build com Maven.

Microserviços leves → imagens base alpine para reduzir footprint.

Ambientes corporativos → uso de registries privados e tags versionadas (1.0.0, prod, dev).




# Usando docker-compose com banco de dados (MySQL, PostgreSQL)

O docker-compose facilita a orquestração de múltiplos containers, permitindo definir serviços (como aplicação e banco de dados) em um único arquivo YAML. Isso é especialmente útil para rodar aplicações que dependem de bancos como MySQL ou PostgreSQL.

### O que é docker-compose?

Ferramenta para definir e gerenciar ambientes multi-container.

Usa um arquivo docker-compose.yml para descrever serviços, redes e volumes.

Permite subir todo o ambiente com um único comando:
```bash
docker-compose up -d
```

### Exemplo com PostgreSQL

```yaml
version: '3.8'

services:
  app:
    image: openjdk:17-jdk-slim
    container_name: minha-app
    working_dir: /app
    volumes:
      - ./target:/app
    command: ["java", "-jar", "meu-app.jar"]
    ports:
      - "8080:8080"
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    container_name: meu-postgres
    environment:
      POSTGRES_USER: usuario
      POSTGRES_PASSWORD: senha
      POSTGRES_DB: minha_base
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**O que acontece aqui:**

O serviço postgres cria automaticamente o banco minha_base.

Usuário e senha são configurados via variáveis de ambiente.

Os dados ficam persistidos no volume postgres_data.

### Comandos úteis

**Subir os serviços:**
```bash
docker-compose up -d
```

**Parar os serviços:**
```bash
docker-compose down
```

**Ver logs de um serviço específico:**
```bash
docker-compose logs -f app
```

### Boas práticas

- Usar volumes para persistência de dados.

- Definir variáveis sensíveis em arquivos .env (não direto no YAML).

- Versionar o docker-compose.yml junto ao código da aplicação.

- Usar depends_on para garantir ordem de inicialização.

# Variáveis de ambiente e perfis de configuração (application-dev.yml, application-prod.yml)
# Testes e debug em containers Java
# Integração com Testcontainers para testes automatizados
# Reduzindo o tamanho da imagem com JDKs leves

Um dos maiores desafios ao dockerizar aplicações Java é o tamanho das imagens. Usar imagens pesadas aumenta tempo de build, consumo de rede e espaço em disco. A solução é optar por JDKs/JREs leves e boas práticas de otimização.

### Por que reduzir o tamanho da imagem?

- Performance: imagens menores são baixadas e iniciadas mais rápido.

- Eficiência: menos consumo de espaço em registries e servidores.

- Segurança: menos pacotes → menor superfície de ataque.

- Portabilidade: ideal para ambientes de CI/CD e orquestradores como Kubernetes.

### Usando JDKs leves

- Imagens base slim:

    - openjdk:17-jdk-slim → versão enxuta, sem ferramentas extras.

    - eclipse-temurin:17-jre-alpine → baseada em Alpine Linux, extremamente leve.

- JRE vs JDK:

    - Use JRE (Java Runtime Environment) em produção, já que não precisa compilar código.

    - Reserve JDK apenas para builds.

### Multi-stage builds

Separar build e execução garante que apenas o necessário vá para a imagem final.

```Dockerfile
# Etapa 1: Build
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Etapa 2: Runtime leve
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/minha-app.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Usando ferramentas de otimização

- jlink: cria uma runtime Java personalizada contendo apenas os módulos necessários.
```bash
jlink --module-path $JAVA_HOME/jmods --add-modules java.base,java.sql --output /customjre
```

- jpackage: empacota aplicações Java com dependências mínimas.

- Distroless images (Google): imagens sem sistema operacional completo, apenas runtime necessário.

### Boas práticas adicionais

- Criar um .dockerignore para evitar copiar arquivos desnecessários.

- Usar camadas otimizadas (copiar pom.xml antes do código para aproveitar cache).

- Evitar instalar pacotes extras no container.

- Usar tags específicas (17-jre-alpine) em vez de latest para consistência.

### Comparação de tamanhos (aproximado)

Imagem base | Tamanho médio
-- | --
openjdk:17 | ~650 MB
openjdk:17-slim | ~300 MB
eclipse-temurin:17-jre | ~200 MB
eclipse-temurin:17-jre-alpine | ~80 MB
Runtime customizado via jlink | ~40–60 MB


# Multi-stage builds para produção
# Segurança em containers
# Versionamento e organização de imagens
# Automatizando builds com CI/CD (GitHub Actions, GitLab CI)
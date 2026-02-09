# Estrutura básica de um Dockerfile

* **FROM**

Define a imagem base. Exemplo:

```Dockerfile
FROM ubuntu:22.04
```

* **LABEL**

Adiciona metadados à imagem, como autor ou versão.

```Dockerfile
LABEL maintainer="kleber@example.com"
```

* **RUN**
  
Executa comandos durante a construção da imagem.

```Dockerfile
RUN apt-get update && apt-get install -y python3
```

* **COPY / ADD**
  
Copia arquivos do host para dentro da imagem.

```Dockerfile
COPY app.py /usr/src/app/
```

* **WORKDIR**
  
Define o diretório de trabalho dentro da imagem.

```Dockerfile
WORKDIR /usr/src/app
```

* **ENV**
 
Define variáveis de ambiente.

```Dockerfile
ENV PORT=5000
```

* **EXPOSE**
  
Indica a porta que o container vai usar.

```Dockerfile
EXPOSE 5000
```

* **CMD**
  
Define o comando padrão que será executado quando o container iniciar.

```Dockerfile
CMD ["python3", "app.py"]
```

* **ENTRYPOINT**

Similar ao CMD, mas fixa o comando principal, permitindo argumentos adicionais.

```Dockerfile
ENTRYPOINT ["python3", "app.py"]
```   

# Multi Stage

### Estágio de build

### Estágio de execução

### Test stage  

### Lint/Analysis stage  

### Dev stage  

### Final/Production stage  

1. Criar um Dockerfile

2. Criar o estágio de Build

```Dockerfile
FROM gradle:jdk21 AS build
WORKDIR /app
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle clean bootJar -x test
```

3. Criar o estágio de execução

```Dockerfile
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
```

4. Expor a porta

```Dockerfile
EXPOSE 8081
```

5. Define variáveis do Spring Security via ambiente (opcional, mas recomendado)

```Dockerfile
ENV SPRING_SECURITY_USER_NAME=admin
ENV SPRING_SECURITY_USER_PASSWORD=admin_pass
```

6. 
```Dockerfile
ENTRYPOINT ["java", "-jar", "app.jar", "--server.port=8081"]
```



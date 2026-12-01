# Testando Docker Compose

O Docker Compose permite definir e executar aplicações compostas por múltiplos serviços, como frontend, backend e banco de dados, a partir de um único arquivo `docker-compose.yml` (ou `compose.yaml`).

Os comandos devem ser executados na raiz do projeto, onde está localizado o arquivo Compose.

### 1. Build das imagens

```bash
docker-compose build
```

Constrói as imagens dos serviços definidos no arquivo Compose.

### 2. Subir os serviços

```bash
docker-compose up
```

Cria e inicia os containers, redes e demais recursos necessários para executar a aplicação.

### 3. Executar em segundo plano

```bash
docker-compose up -d
```

Inicia os serviços em segundo plano (*detached mode*), liberando o terminal para outros comandos.

### 4. Acessar a aplicação

Se a porta `8080` estiver exposta no arquivo Compose:

```text
http://localhost:8080
```

### 5. Listar os containers

```bash
docker-compose ps
```

Exibe os containers do projeto e seus respectivos estados.

### 6. Derrubar os serviços

```bash
docker-compose down
```

Para e remove os containers e as redes criadas pelo Compose. Os volumes nomeados são preservados por padrão.

### 7. Acessar um container

```bash
docker exec -it nome_do_container sh
```

Abre um terminal interativo dentro de um container em execução.

- `exec`: executa um comando em um container existente.
- `-i`: mantém a entrada interativa aberta.
- `-t`: disponibiliza um terminal.
- `sh`: inicia um interpretador de comandos.

**Observação:** se o container possuir Bash instalado, também é possível utilizar `bash` no lugar de `sh`.

### Fluxo básico

```bash
docker-compose build
docker-compose up -d
docker-compose ps
docker-compose down
```

**Nota:** nas versões atuais do Docker Compose, a sintaxe recomendada é `docker compose`, sem hífen. Exemplo: `docker compose up -d`.
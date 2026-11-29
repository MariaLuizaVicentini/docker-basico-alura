# Docker — Conectando uma aplicação a um banco de dados

## Objetivo

Executar dois containers Docker:
- **MongoDB:** banco de dados NoSQL, utilizando a imagem `mongo:4.4`.
- **Node.js:** aplicação Alura Books, utilizando a imagem `douglasq/alura-books:cap05`.

Os dois containers precisam estar na mesma rede Docker para que a aplicação consiga se comunicar com o banco de dados.

## 1. Baixar as imagens

Primeiro, baixamos as imagens que serão utilizadas:

**MongoDB:**
```bash
docker pull mongo:4.4
```

**Aplicação Node.js:**
```bash
docker pull douglasq/alura-books:cap05
```

## 2. Criar uma rede Docker

Criamos uma rede chamada `minha-rede` para permitir a comunicação entre os containers.

```bash
docker network create minha-rede
```

Quando dois containers estão na mesma rede Docker, eles conseguem se comunicar entre si utilizando o nome do container.

## 3. Criar o container do MongoDB

Agora, criamos e executamos o container do banco de dados:

```bash
docker run --network minha-rede --name meu-mongo mongo:4.4
```

- `--network minha-rede`: conecta o container à rede criada.
- `--name meu-mongo`: define o nome do container.
- `mongo:4.4`: imagem utilizada para criar o container.

## 4. Criar o container da aplicação Node.js

Por último, criamos e executamos o container da aplicação:

```bash
docker run -p 8080:3000 --network minha-rede douglasq/alura-books:cap05
```

- `-p 8080:3000`: mapeia a porta 3000 do container para a porta 8080 da máquina local.
- `--network minha-rede`: conecta a aplicação à mesma rede do MongoDB.
- `douglasq/alura-books:cap05`: imagem utilizada para criar o container.

## Resultado

Agora temos dois containers executando na mesma rede:

| Container | Função | Rede |
|---|---|---|
| `meu-mongo` | Banco de dados MongoDB | `minha-rede` |
| Aplicação Node.js | Aplicação Alura Books | `minha-rede` |

**Importante:** dentro da rede Docker, a aplicação pode acessar o MongoDB pelo nome `meu-mongo`, sem precisar utilizar o IP do container.

A aplicação fica acessível pela máquina local através da porta `8080`.
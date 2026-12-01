# Docker Compose

O Docker Compose utiliza um arquivo `docker-compose.yml` para definir todos os serviços necessários para executar uma aplicação.

Em vez de criar cada container manualmente, configuramos tudo nesse arquivo e deixamos o Docker Compose cuidar da inicialização.

## 1. Definindo os serviços

Primeiro, podemos declarar a versão do formato do arquivo:

```yml
version: '3'
```

**Atenção:** nas versões atuais do Docker Compose, essa propriedade `version` está obsoleta e pode ser omitida.

## 2. Configurando os containers

Depois, utilizamos `services` para definir os containers que farão parte da aplicação.

```yml
services:
    nginx:
        build:
            dockerfile: ./docker/nginx.dockerfile
            context: .
        image: douglasq/nginx
        container_name: nginx
        ports:
            - "80:80"
        networks:
            - production-network
        depends_on:
            - node1
            - node2
            - node3

    mongodb:
        image: mongo
        networks:
            - production-network

    node1:
        build:
            dockerfile: ./docker/alura-books.dockerfile
            context: .
        image: douglas/alura-books
        container_name: alura-books1
        ports:
            - "3000"
        networks:
            - production-network
        depends_on:
            - mongodb

    node2:
        build:
            dockerfile: ./docker/alura-books.dockerfile
            context: .
        image: douglas/alura-books
        container_name: alura-books2
        ports:
            - "3000"
        networks:
            - production-network
        depends_on:
            - mongodb

    node3:
        build:
            dockerfile: ./docker/alura-books.dockerfile
            context: .
        image: douglas/alura-books
        container_name: alura-books3
        ports:
            - "3000"
        networks:
            - production-network
        depends_on:
            - mongodb

networks:
    production-network:
        driver: bridge
```

## 3. Entendendo as configurações

- `services`: define os serviços que serão executados.
- `build`: informa que a imagem será construída a partir de um Dockerfile.
- `dockerfile`: indica o caminho do Dockerfile.
- `context`: define o diretório que será enviado para o processo de build. Nesse caso, a raiz do projeto (`.`).
- `image`: define o nome da imagem que será criada ou utilizada.
- `container_name`: define um nome específico para o container.
- `ports`: configura o mapeamento de portas entre a máquina host e o container.
- `networks`: conecta os containers à rede definida.
- `depends_on`: define a dependência entre os serviços, indicando quais precisam ser iniciados antes.

## 4. Criando uma rede

No final do arquivo, definimos a rede que será utilizada pelos serviços:

```yml
networks:
    production-network:
        driver: bridge
```

- `production-network`: nome da rede.
- `driver: bridge`: utiliza o driver bridge, permitindo que os containers conectados à rede se comuniquem entre si.

## 5. Entendendo a arquitetura

Nossa aplicação terá os seguintes serviços:

- **Nginx:** recebe as requisições, entrega arquivos estáticos e distribui o tráfego entre os containers Node.js.
- **MongoDB:** banco de dados utilizado pela aplicação.
- **Node 1, Node 2 e Node 3:** três instâncias da mesma aplicação Node.js, conectadas ao MongoDB.

O Nginx funciona como ponto de entrada da aplicação, enquanto as três instâncias Node.js permitem distribuir as requisições entre diferentes containers.
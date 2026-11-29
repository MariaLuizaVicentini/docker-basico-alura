# Como subir múltiplos containers

Na prática, uma aplicação geralmente depende de vários serviços para funcionar, como banco de dados, backend, frontend e outros.

Se precisássemos subir cada serviço usando comandos Docker separados, teríamos alguns problemas:

- Muitos comandos e flags para lembrar.
- Processo muito manual.
- Maior chance de cometer erros.
- Precisar lembrar a ordem correta para iniciar cada serviço.

## Docker Compose

O Docker Compose facilita o gerenciamento de aplicações que dependem de múltiplos containers.

Ele permite definir, em um único arquivo `.yml`, as configurações e instruções necessárias para subir todos os serviços da aplicação.

Com isso, não precisamos executar vários comandos manualmente. O Compose lê as configurações do arquivo e inicia os containers conforme o que foi definido.

## Colocando em prática

Para simular um cenário mais próximo da realidade, vamos utilizar uma aplicação em Node.js que se conecta a um banco de dados MongoDB.

Dessa vez, a arquitetura será um pouco mais complexa, envolvendo mais de um serviço.

### Nginx (servidor web e proxy reverso)

Nessa arquitetura, também teremos um servidor Nginx, responsável por receber as requisições e direcioná-las para os serviços corretos.

Ele terá três responsabilidades:

- **Distribuir o tráfego:** encaminhar as requisições entre os diferentes containers da aplicação.
- **Servir arquivos estáticos:** entregar diretamente arquivos como HTML, CSS, JavaScript e imagens.
- **Encaminhar requisições:** quando a requisição não for de um arquivo estático, o Nginx encaminha para um dos containers da aplicação. Nesse cenário, ele distribui as requisições entre três containers.

### Dockerfile do Nginx

```dockerfile
FROM nginx:latest

LABEL maintainer="Malu Vicentini"

COPY /public /var/www/public

COPY /docker/config/nginx.conf /etc/nginx/nginx.conf

# Mantém o Nginx rodando em primeiro plano
CMD ["-g", "daemon off;"]
```

**Entendendo o Dockerfile:**

- `FROM nginx:latest`: utiliza a imagem oficial do Nginx como base.
- `LABEL maintainer=`: identifica quem mantém a imagem 
- `COPY /public /var/www/public`: copia os arquivos estáticos para dentro da imagem.
- `COPY /docker/config/nginx.conf /etc/nginx/nginx.conf`: substitui a configuração padrão do Nginx pela configuração do projeto.
- `CMD ["-g", "daemon off;"]`: mantém o Nginx em primeiro plano, permitindo que o Docker acompanhe o processo principal do container.
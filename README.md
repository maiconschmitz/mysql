# Servidor MySQL com Docker

Este projeto facilita a execução de um servidor MySQL utilizando Docker e Docker Compose, com configuração via variáveis de ambiente.

## Pré-requisitos

- [Docker](https://www.docker.com/) instalado
- [Docker Compose](https://docs.docker.com/compose/) instalado

## Configuração

1. Crie um arquivo `.env` na raiz do diretório baseando-se no exemplo:
   ```bash
   cp .env.example .env
   ```
2. Edite o arquivo `.env` conforme sua necessidade:

   ```env
   # Senha do usuário root
   MYSQL_ROOT_PASSWORD=secret

   # Nome da rede Docker compartilhada
   NETWORK_NAME=app_network

   # Caminho para persistência de dados
   DATA_PATH=./data
   ```

> **Nota:** O arquivo `.env` contém credenciais e não deve ser versionado.

## Utilização

### Iniciar o servidor

Para iniciar o serviço em segundo plano:

```bash
docker-compose up -d
```

O MySQL estará acessível em `127.0.0.1:3306`.

### Parar o servidor

Para parar e remover os containers:

```bash
docker-compose down
```

### Verificar logs

Para visualizar os logs:

```bash
docker-compose logs -f
```

## Estrutura

- `docker-compose.yml`: Definição do serviço MySQL.
- `.env.example`: Modelo das variáveis de ambiente.
- `data/`: Diretório persistente para os dados do banco (conforme `DATA_PATH`).

# Metabase Docker

Este projeto facilita a execução do Metabase usando Docker Compose.

## Pré-requisitos
- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)


## Instalação

1. Clone este repositório:
   ```bash
   git clone https://github.com/vitfera/metabase_docker.git
   cd metabase_docker
   ```
2. Copie o arquivo `.env.example` para `.env` e ajuste as variáveis conforme necessário:
   ```bash
   cp .env.example .env
   # Edite o arquivo .env para configurar as variáveis de ambiente
   ```
3. (Opcional) Para usar um banco Postgres local, descomente o serviço `db` no `docker-compose.yml`.
   - O Metabase já estará configurado para se conectar ao serviço `db` automaticamente se você usar as variáveis padrão do `.env.example`.
   - Os dados do banco ficarão persistidos na pasta `./data`.
4. Inicie os containers:
   ```bash
   docker-compose up -d
   ```
5. Acesse o Metabase em [http://localhost:3000](http://localhost:3000)

## Variáveis de ambiente

Veja o arquivo `.env.example` para todas as variáveis configuráveis. Principais:

- `MB_DB_TYPE`: Tipo do banco de dados (ex: postgres)
- `MB_DB_DBNAME`: Nome do banco de dados
- `MB_DB_PORT`: Porta do banco de dados
- `MB_DB_USER`: Usuário do banco de dados
- `MB_DB_PASS`: Senha do banco de dados
- `MB_DB_HOST`: Host do banco de dados (use `db` se for o container local)
- `MB_JETTY_PORT`: Porta do Metabase (padrão: 3000)

---

Desenvolvido por [vitfera](https://github.com/vitfera)

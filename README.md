# WordPress — Currículo

Engenharia de Software — Ficha laboratorial nº 6 (LEI 2026/2027)  
**Aluno:** José Cardoso — 124708 ([LEI-124708](https://github.com/LEI-124708))

Site WordPress com o meu currículo, executado numa aplicação multi-contentor Docker (WordPress, MySQL e phpMyAdmin) configurada com Docker Compose.

## Requisitos

- Docker Desktop em execução.

## Configuração e Execução

1. Criar o ficheiro `.env` a partir do modelo `.env.example` e definir as passwords:
   ```powershell
   Copy-Item .env.example .env
   ```
2. Iniciar os contentores na raiz do projeto:
   ```powershell
   docker compose up -d
   ```

Na primeira execução, o MySQL importa automaticamente `db/backup.sql` e o WordPress utiliza a pasta `wp-content/`.

## Endereços e Credenciais

| Serviço | URL | Porta | Utilizador | Password |
| :--- | :--- | :--- | :--- | :--- |
| Site WordPress | http://localhost | `80` | — | — |
| Administração (`wp-admin`) | http://localhost/wp-admin/ | `80` | `jose` | `passeteste123` |
| phpMyAdmin | http://localhost:8081/ | `8081` | `root` | valor de `MYSQL_ROOT_PASSWORD` no `.env` |

## Estrutura do Repositório

```text
WordPress/
|-- docker-compose.yml   <- configuração dos 3 contentores (db, phpmyadmin, wordpress) e rede
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados "wordpress"
|-- wp-content/          <- temas, plugins e uploads
|-- .env.example         <- modelo das variáveis de ambiente
|-- .gitignore           <- ignora .env e ficheiros temporários
`-- README.md            <- porta, utilizador e password do wp-admin
```

## Comandos utilizados para o backup

```powershell
docker exec <ID_contentor_MySQL> mysqldump -uroot -p<MYSQL_ROOT_PASSWORD> --single-transaction --set-gtid-purged=OFF wordpress > db/backup.sql
docker cp <ID_contentor_wordpress>:/var/www/html/wp-content ./wp-content
```

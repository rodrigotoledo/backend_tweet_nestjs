# Twitter Clone - Backend

Backend NestJS com ambiente de desenvolvimento simplificado em Docker.

## Arquivos de ambiente

Use `.env` para configurar o projeto. O fluxo padrão de desenvolvimento já espera:

```env
DATABASE_HOST=postgres
DATABASE_PORT=5432
DATABASE_USERNAME=tweet_user
DATABASE_PASSWORD=tweet_password
DATABASE_NAME=tweet_app_dev
USE_MIGRATIONS=false
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
NODE_ENV=development
PORT=3000
APP_PORT=3001
```

`PORT` é a porta usada dentro do container.
`APP_PORT` é a porta publicada no host.

## Subir em desenvolvimento

```bash
docker compose up --build
```

API disponível em `http://localhost:3001`.

## Comandos úteis

```bash
docker compose logs -f backend
docker compose exec backend sh
docker compose down -v
```

## Observações

- O `compose.yml` sobe o PostgreSQL junto com o backend.
- O `Dockerfile` e o `compose.yml` são focados apenas em desenvolvimento.
- Hot reload foi mantido com bind mount do projeto e polling de arquivos.
- Se quiser rodar migrations, execute manualmente com `docker compose exec backend npm run migration:run`.

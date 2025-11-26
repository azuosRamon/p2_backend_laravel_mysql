

1. Iniciar o Ambiente

Na raiz do projeto (onde está o docker-compose.yml), inicie e construa as imagens:

```bash
docker-compose up -d --build
```

2. Configurar o Projeto
   
Acesse o contêiner da aplicação (laravel_app) para instalar as dependências e o banco de dados.

```bash
# 1. Instalar dependências PHP e gerar chave de segurança (APP_KEY)
docker exec laravel_app composer install
docker exec laravel_app php artisan key:generate

# 2. Criar as tabelas no MySQL
docker exec laravel_app php artisan migrate
```

3. Acessar o CRUD
A aplicação estará disponível através do Nginx na porta 8080.

Acesse no navegador:
```bash
http://localhost:8080/categories
```


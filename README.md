# Sistema de eventos

Nesse projeto foi construído um sistema web de organização de eventos que possui as seguintes funcionaliadades:

* Usuário:
    * Registrar usuário;
    * Fazer login;
    * Realizar logout.
    
* Evento:
    * Criar evento;
    * Visualizar todos os eventos;
    * Adicionar participantes ao evento;
    * Remover participantes do evento;
    * Visualizar dashboard com os eventos que o usuário;
    está inscrito e com os eventos que ele criou;
    * Excluir evento;
    * Editar evento;
    * Pesquisar por eventos.


## Tecnologias utilizadas

Para desenvoler o projeto foram combinadas várias tecnologias que permitiram construir um sistema completo seguindo a arquitetura MVC, são estas:

* PHP
* Laravel
* MYSQL
* Migrations
* HTML
* CSS
* JS
* Blade
* Jetstream
* LiveWire
* GIT & GitHub

## Como usar as tecnologias

### 1. Comando para criação e execução do projeto

```bash
# Comando para criar o projeto com laravel
composer create-project --prefer-dist laravel/laravel hdcevents

# Comando para entrar na pasta do projeto
cd hdcevents

# Comando para executar o projeto
php artisan serve
```

### 2. Blade

Blade é uma engine que permite contruir telas dinâmicas com html puro sem precisar escrever código php dentro do html.



```bash
# Comando para criar controller
php artisan make:controller EventController
```

### 3. Interagindo com migrations


```bash
# Comando para executar as migrations
php artisan migrate

# Comando para criar uma migration
php artisan make:migration create_products_table

# Comando para ver o status das migrations
php artisan migrate:status

# Comando para desfazer a última migration criada
php artisan migrate:rollback

# Comando para dar rollback em todas as migrations
php artisan migrate:reset

# Comando para fazer rollback das migrações e executar automaticamente
php artisan migrate:refresh

# Comando para limpar completamene o banco e depois criar novamente
php artisan migrate:fresh
```

### 4. Interagindo com models

```bash
# Comando para criar uma model
php artisan make:model Event
```

### 5.Flash Message

São mensagens trocadas entre a controller e a view.

### 6. Jetstream e  livewire

O jetstream permite criar a autenticação do sistema de maneira rápida e o livewire permite criarmos componentes de autenticação para o blade.

```bash
# Adicionar pacote do jetstream
composer require laravel/jetstream

# Adicionar pacote do livewire
php artisan jetstream:install livewire

# intalar e executar os pacotes (necessário node)
npm install && npm run dev
```
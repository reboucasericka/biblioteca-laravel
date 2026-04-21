# Biblioteca

Sistema de gestão de biblioteca desenvolvido em Laravel, com área pública, dashboards por perfil (`Admin` e `Cidadao`), API autenticada e funcionalidades de catálogo, requisições e checkout.

## Screenshots

### Layout

<img src="docs/layout.png" width="650">

### Dashboard

<img src="docs/dashadm.png" width="650">

### Login

<img src="docs/login.png" width="650">

### Gestão de Livros

<img src="docs/dashadmlivros.png" width="650">

### Gestão de Carrinho

<img src="docs/carrinhocliente.png" width="650">

### Pagamento

<img src="docs/pagstripe.png" width="650">

## Estrutura Relevante

- `app/Http/Controllers` - controllers web e API.
- `app/Http/Controllers/Api` - endpoints REST.
- `app/Models` - modelos de domínio.
- `routes/web.php` - rotas Blade e áreas autenticadas.
- `routes/api.php` - rotas da API.
- `resources/views` - templates Blade.
- `resources/js/components` - componentes Vue (admin, dashboard, público).
- `database/migrations` - estrutura de base de dados.
- `database/seeders` - dados iniciais.
- `.github/workflows/tests.yml` - pipeline de CI para testes.

## Requisitos

- PHP `^8.2`
- Composer
- Node.js `20+` e npm
- SQLite (default dev) ou MySQL/PostgreSQL

## Dependências Principais

- Laravel `^12`
- Jetstream + Fortify (autenticação)
- Sanctum (API autenticada por sessão)
- Livewire + Alpine.js
- Vue 3 + Pinia
- Tailwind CSS + DaisyUI
- Stripe SDK
- Spatie Laravel Permission
- Laravel Excel

## Ambiente e Chave da Aplicação

1. Copiar `.env.example` para `.env`
2. Gerar chave:
    - `php artisan key:generate`
3. Configurar variáveis obrigatórias:
    - `APP_URL`
    - `DB_CONNECTION` / `DB_DATABASE` (ou host/user/password se não for SQLite)
    - `SESSION_DRIVER=database`
    - chaves externas quando necessário (`STRIPE_*`, `GOOGLE_BOOKS_API_KEY`, mail)

## Como Executar (Local)

```bash
composer install
npm install
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
composer run dev
```

Atalho disponível:

```bash
composer run setup
```

## Migrações e Seed

- Aplicar migrations:
    - `php artisan migrate`
- Reaplicar do zero (apenas dev):
    - `php artisan migrate:fresh --seed`
- Seed atual (`DatabaseSeeder`) inclui:
    - roles base (`Admin`, `Cidadao`)
    - utilizador administrativo inicial
    - editoras, autores, categorias e livros

## Servidor de Desenvolvimento

- `composer run dev` inicia em paralelo:
    - servidor Laravel
    - queue worker
    - logs (`pail`)
    - Vite dev server

Também podes iniciar isolado:

- Backend: `php artisan serve`
- Frontend: `npm run dev`

## Qualidade e Testes

- Testes principais:
    - `php artisan test`
    - `composer run test`
    - `composer run test:pest`
- Build de validação:
    - `npm run build`

## Pipeline Completo em CI

Existe pipeline em `.github/workflows/tests.yml` que roda em `push`, `pull_request` e agendamento diário:

1. checkout do código
2. setup de PHP e extensões
3. `composer install`
4. setup do Node + `npm install`
5. `npm run build`
6. copiar `.env.example` para `.env`
7. forçar `APP_ENV=testing` e `APP_DEBUG=false`
8. criar base SQLite
9. `php artisan migrate --force`
10. `php artisan test`

## Build para Produção

```bash
composer install --no-dev --optimize-autoloader
npm ci
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Garantir:

- `APP_ENV=production`
- `APP_DEBUG=false`
- `APP_URL` correto
- servidor web apontando para a pasta `public`
- ambiente a servir os assets compilados de `public/build` (Vite manifest)

## Notas

- O projeto usa `SESSION_DRIVER=database`; migrations precisam estar aplicadas.
- Rever/remover credenciais de desenvolvimento antes de publicar em produção.
- Confirmar configuração de filas, mail e pagamentos conforme ambiente (`dev`, `test`, `prod`).

---

**Autor:** Ericka Rebouças — desenvolvimento em ambiente de estágio.

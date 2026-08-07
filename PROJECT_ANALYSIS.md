# Nome do Projeto

Biblioteca (library-management-system)

# Descrição do Projeto

Sistema de gestão de biblioteca desenvolvido em Laravel 12, com interface híbrida Blade + Vue 3, criado para centralizar o controlo de catálogo bibliográfico, empréstimos (requisições), devoluções, utilizadores e vendas de livros. A aplicação oferece áreas públicas (catálogo, detalhe de livro, carrinho) e áreas autenticadas com dashboards distintos para os perfis **Admin** e **Cidadao**.

O domínio cobre gestão de livros, autores, editoras e categorias; fluxo completo de requisições com aprovação administrativa e controlo de stock; reviews moderadas; favoritos; alertas de disponibilidade; sugestões de livros via Google Books; e checkout com pagamento Stripe. Há também auditoria de alterações (logs), exportação Excel do catálogo, emails transacionais e tarefas agendadas (lembretes de devolução, marcação de atrasos, carrinho abandonado e reconciliação de stock).

O projeto foi desenvolvido em ambiente de estágio (conforme README), com autenticação baseada em Jetstream/Fortify/Sanctum, autorização por roles Spatie (`Admin` e `Cidadao`), testes automatizados (PHPUnit/Pest) e pipeline de CI no GitHub Actions.

# Objetivo

Apoiar a gestão de bibliotecas através da organização do catálogo, controlo de empréstimos e devoluções, gestão de utilizadores e integração de serviços externos (Google Books e Stripe), centralizando informação e automatizando processos administrativos normalmente manuais.

# Problema que o sistema resolve

Bibliotecas e equipas administrativas enfrentam processos manuais dispersos: controlo de stock e disponibilidade, pedidos de empréstimo, devoluções e atrasos, gestão de utilizadores e registo de histórico. Em paralelo, há necessidade de enriquecer o catálogo (importação de metadados), notificar cidadãos sobre disponibilidade e, neste projeto, também permitir compra de exemplares com pagamento online.

O sistema resolve isso num único produto web: catálogo consultável, fluxo de requisição com limites e estados, painéis por perfil, pagamentos Stripe, emails de acompanhamento e ferramentas de auditoria/reconciliação de stock.

# Público-alvo

Com base nos roles e ecrãs existentes no código:

- **Administradores** (`role:Admin`): gestão do catálogo (livros, autores, editoras), utilizadores, requisições (aprovar/rejeitar/devolver), reviews, pedidos/vendas, sugestões de livros, logs, reconciliação de stock e dashboard administrativo.
- **Cidadãos** (`role:Cidadao`): consulta do catálogo, requisição de livros, dashboard do cidadão, favoritos, alertas de disponibilidade, sugestão de livros, reviews após devolução, carrinho/checkout e histórico de compras (`/minhas-compras`).
- **Visitantes não autenticados**: página inicial, detalhe público de livro, catálogo via API pública e pesquisa Google Books (endpoints públicos); carrinho é acessível via view, mas o checkout exige autenticação.

Não existe no repositório documentação explícita de personas de negócio além destes perfis técnicos.

# Principais funcionalidades

Funcionalidades confirmadas no código (controllers, services, rotas, models e jobs):

- Gestão CRUD de **livros**, **autores** e **editoras** (admin), com upload de capa/foto/logo e PDF privado do livro.
- Gestão de **categorias** e associação livro–categoria.
- Catálogo público/API com busca, filtros e ordenação; detalhe do livro com reviews ativas, favoritos, alertas e livros relacionados (similaridade textual da bibliografia).
- **Requisições (empréstimos)**: criação pendente; limite de 3 por utilizador (pending/active/late); aprovação/rejeição admin; devolução; marcação automática de atrasos; número sequencial `RQ-YYYY-0001`; prazo padrão de 5 dias.
- Controlo de **stock** (incluindo `reserved_stock` no checkout), reconciliação e rollback de ajustes.
- **Reviews**: cidadão avalia após devolução; estado inicial `suspended`; moderação admin (aprovar/recusar).
- **Favoritos** e **alertas de disponibilidade** quando o livro está emprestado (active/late).
- **Sugestões de livros** (cidadão) e aprovação/importação pelo admin via Google Books.
- Integração **Google Books API** (pesquisa pública e importação admin).
- **Carrinho** (localStorage no frontend) + **checkout Stripe** com reserva de stock, webhook assinado, expiração de sessão e libertação de reservas.
- Histórico de **compras** do utilizador e gestão/visualização de **pedidos** no admin (stats de vendas).
- **Emails**: requisição criada, lembrete de devolução, livro disponível, carrinho abandonado, confirmação de compra, review criado/status.
- **Logs de auditoria** (módulo, alteração, IP, browser) e visualização admin.
- Exportação Excel do catálogo (`BooksExport`).
- Autenticação completa (registo, login, verificação de email, reset/update de password, 2FA, profile photos, API tokens Jetstream).
- Dashboards diferenciados (admin e cidadão).
- Download de PDF do livro apenas para Admin ou cidadão com requisição `active`/`late`.

# Tecnologias utilizadas

**Backend**

- PHP ^8.2
- Laravel ^12
- Laravel Jetstream ^5.4 + Fortify
- Laravel Sanctum ^4
- Livewire ^3.6
- Spatie Laravel Permission ^7.1
- Stripe PHP SDK ^19.4
- Maatwebsite Laravel Excel ^3.1
- Laravel Reverb ^1.0 (dependência presente; chat/broadcast customizado removido conforme `routes/channels.php`)
- Opcodes Log Viewer
- Filas, scheduler e mail do Laravel

**Frontend**

- Vue 3 + Pinia + Axios
- Vite 7 + laravel-vite-plugin
- Tailwind CSS 3 + DaisyUI
- Alpine.js
- Blade (layouts público, admin, cidadão, guest) + componentes Livewire do Jetstream
- emoji-picker-element (dependência frontend)

**Base de dados / ambiente**

- SQLite (default em `.env.example` e CI)
- MySQL / PostgreSQL suportados pelo stack Laravel (mencionados no README)
- Session e queue com driver `database` (conforme `.env.example`/README)

**Testes e qualidade**

- PHPUnit 11 / Pest 3
- Laravel Pint
- GitHub Actions (`.github/workflows/tests.yml` — PHP 8.4, Node 20, migrate + `php artisan test`)

**Não encontrado no repositório**

- Dockerfile / docker-compose versionados (Sail existe só como dependência de desenvolvimento)
- Documentação OpenAPI/Postman

# Arquitetura

Arquitetura monolítica Laravel com separação clara entre:

1. **Camada Web (Blade)**: páginas e áreas autenticadas (`routes/web.php`) — welcome, catálogo/detalhe, carrinho, checkout, dashboards, CRUDs admin, logs, compras.
2. **Camada API REST** (`routes/api.php`): endpoints JSON para catálogo, requisições, reviews, favoritos, sugestões, checkout, Stripe webhook, Google Books, utilizadores e pedidos.
3. **Domínio / Services**: regras de negócio encapsuladas em services (`RequisitionService`, `ReviewService`, `GoogleBooksService`, `GoogleBooksImportService`, `BookAvailabilityAlertService`, `RelatedBooksService`, `StockReconciliationService`, `LogService`).
4. **Models Eloquent** com relações, casts e estados de domínio.
5. **Jobs / Commands / Schedule**: lembretes, atrasos, carrinho abandonado, libertação de reservas Stripe, verificação de consistência de stock.
6. **Frontend SPA parcial**: componentes Vue montados nas views Blade (`resources/js/components` — admin, público, dashboard), stores Pinia e `CartService` (carrinho em `localStorage`).
7. **Observers** em Book, Author, Publisher e Requisition para efeitos colaterais (ex.: auditoria).
8. **Mailables** para notificações transacionais.
9. **Autorização** por middleware `auth` / `auth:sanctum` / `role:Admin` / `role:Cidadao` e middleware `update.last.seen`.

Fluxos principais:

- **Empréstimo**: cidadão cria requisição `pending` → admin aprova (`active`, decrementa stock) ou rejeita → devolução (`returned`, incrementa stock) → possível review.
- **Compra**: carrinho local → `POST /api/checkout` cria `Order` pendente, reserva stock, sessão Stripe → webhook/`checkout/success` confirma pagamento e baixa stock.
- **Catálogo enriquecido**: pesquisa Google Books → importação admin (ou via sugestão aprovada).

# Estrutura do projeto

```text
library-management-system/
├── app/
│   ├── Actions/          # Fortify / Jetstream
│   ├── Console/Commands/ # stock, reservas expiradas, etc.
│   ├── Exports/          # BooksExport
│   ├── Http/
│   │   ├── Controllers/  # Web + Api/
│   │   ├── Middleware/
│   │   ├── Requests/
│   │   ├── Resources/
│   │   └── Responses/
│   ├── Jobs/
│   ├── Mail/
│   ├── Models/
│   ├── Observers/
│   ├── Providers/
│   ├── Services/
│   └── Support/
├── config/               # fortify, jetstream, sanctum, permission, services (Stripe/Google Books)
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── docs/                 # screenshots PNG
├── public/
├── resources/
│   ├── css/
│   ├── js/               # Vue components, stores, services
│   ├── markdown/         # terms.md, policy.md
│   └── views/            # Blade (admin, auth, books, cart, checkout, dashboard, ...)
├── routes/
│   ├── api.php
│   ├── web.php
│   ├── console.php       # schedule
│   └── channels.php
├── tests/
│   ├── Feature/
│   └── Unit/
├── .github/workflows/
├── README.md
├── composer.json
├── package.json
└── vite.config.js
```

# Banco de dados

Schema definido pelas migrations em `database/migrations` (24 ficheiros). Principais entidades:

| Tabela / modelo | Função resumida |
|---|---|
| `users` | Utilizadores; roles Spatie; 2FA/Jetstream; avatar/status/`last_seen_at` |
| `roles` / `permissions` / pivots Spatie | Autorização `Admin` e `Cidadao` |
| `publishers` | Editoras (`name`, `logo`, `notes` criptografadas) |
| `authors` | Autores (`name`, `photo`) |
| `books` | Catálogo (ISBN, preço, stock, reserved_stock, publisher, bibliografia criptografada, Google volume, PDF, etc.) |
| `author_book` | N:N livro–autor |
| `categories` / `book_category` | Categorias e associação |
| `requisitions` | Empréstimos (status, datas, sequential_number, photo_path) |
| `reviews` | Avaliações ligadas a requisição/livro/utilizador |
| `book_suggestions` | Sugestões via Google Books |
| `book_availability_alerts` | Alertas de disponibilidade |
| `favorites` | Favoritos utilizador–livro |
| `orders` / `order_items` / `order_events` | Pedidos Stripe e histórico de eventos |
| `cart_activities` | Atividade para email de carrinho abandonado |
| `logs` | Auditoria |
| `stock_reconciliation_runs` / `stock_adjustments` | Reconciliação de stock |
| `personal_access_tokens`, `sessions`, `jobs`, `cache`, … | Infra Laravel/Sanctum |

**Seeders**: roles `Admin`/`Cidadao`; admin inicial; editoras, autores, categorias e livros (categorias focadas em tecnologia/programação).

**Notas**: bibliografia do livro e notas da editora usam encriptação no model; não há documentação ERD formal no repositório além das migrations.

# APIs e integrações

## API interna (Laravel)

**Públicas**

- `GET /api/categories`, `/api/books`, `/api/books/{book}`, `/api/authors`, `/api/publishers`
- `GET /api/google-books/search`
- `POST /api/stripe/webhook`

**Autenticadas (`auth:sanctum`)**

- Requisições: listagem, stats, criação; approve/reject/return (admin)
- Sugestões de livros; favoritos; atividade de carrinho
- `POST /api/checkout`
- Reviews (criação cidadão; moderação admin)
- Alertas de disponibilidade (cidadão)
- Utilizadores e roles (admin)
- Pedidos e stats de vendas (admin)
- Importação Google Books (admin)

## Integrações externas confirmadas no código/config

- **Google Books API** (`GOOGLE_BOOKS_API_KEY` em `.env.example` / `config/services.php`): pesquisa e importação de volumes.
- **Stripe Checkout** (`STRIPE_KEY`, `STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET`): criação de sessão, webhook com validação de assinatura, eventos `checkout.session.completed` e `checkout.session.expired`.
- **Email** (mailables Laravel): fluxo de requisições, reviews, disponibilidade, compras e carrinho abandonado. Driver default de exemplo: `log`.

## Não documentado / não implementado como integração de negócio

- OpenAPI/Swagger
- Pagamentos além de Stripe
- Uso ativo de S3/Postmark/SES/Slack como fluxo de domínio (apenas configs padrão Laravel, quando presentes)

# Autenticação

- **Sessão web** Laravel (`web`) com Jetstream (stack Livewire) e Fortify: registo, login, reset de password, verificação de email, atualização de perfil/password, 2FA confirmada, fotos de perfil, eliminação de conta e API tokens.
- **Sanctum** para rotas API autenticadas (e download de livro com `auth:sanctum`).
- **Spatie Permission**: roles `Admin` e `Cidadao`; registo atribui `Cidadao` (`CreateNewUser`); redirecionamento pós-login/dashboard conforme role (`LoginResponse` / rota `/dashboard`).
- Rate limit de login/2FA: 5/min (config Fortify padrão do projeto).
- Middleware `update.last.seen` atualiza presença do utilizador.
- Autorização fina também em controllers (ex.: dono da compra, dono da review/requisição, download de PDF).

# O que foi desenvolvido

Com base no código versionado:

- Aplicação full-stack de biblioteca com catálogo, empréstimos, vendas e administração.
- Modelagem de domínio completa (livros, autores, editoras, categorias, requisições, reviews, pedidos, alertas, favoritos, sugestões, logs, stock).
- Camada de serviços com regras de negócio (limites de requisição, stock, moderação, importação Google Books, similaridade de livros, reconciliação).
- Interface administrativa e pública em Blade + componentes Vue interativos (tabelas admin, catálogo, carrinho, checkout, dashboard cidadão, sugestões, stock tools).
- Integrações Google Books e Stripe (checkout + webhook).
- Sistema de emails e jobs agendados.
- Auditoria via `LogService`/observers e ecrãs de logs.
- Seeders, factories e suite de testes Feature/Unit (auth Jetstream, requisições, reviews, alertas, Google Books, download, logs, export, livros relacionados, roles).
- CI GitHub Actions para build frontend + testes.
- Documentação de setup no README e screenshots em `docs/`.
- Termos e política de privacidade em `resources/markdown/`.

# O que aprendi desenvolvendo este projeto

Secção orientada a portfólio, derivada apenas do que o código evidencia ter sido construído:

- Modelar um domínio real de biblioteca com estados, limites e consistência de stock em transações Eloquent/`lockForUpdate`.
- Separar regras de negócio em services e exceções de domínio (`BookUnavailableException`, `UserRequisitionLimitExceededException`, etc.).
- Combinar Blade/Livewire (Jetstream) com Vue 3/Pinia para UIs mais dinâmicas sem abandonar o monolito Laravel.
- Expor e consumir APIs REST autenticadas com Sanctum e autorizar por roles Spatie.
- Integrar APIs externas (Google Books) com normalização de contrato e importação para o modelo local.
- Implementar checkout Stripe com reserva de stock, webhooks assinados e libertação de reservas expiradas.
- Usar filas, mailables e scheduler para processos assíncronos (lembretes, atrasos, carrinho abandonado).
- Garantir qualidade com Pest/PHPUnit e pipeline CI (migrate + test + build Vite).
- Aplicar auditoria (logs), encriptação de campos sensíveis e storage privado para ficheiros de livros.

# Competências adquiridas

Competências demonstráveis pelo repositório:

- PHP / Laravel 12 (routing, Eloquent, migrations, queues, mail, schedule, policies/middleware)
- Autenticação e segurança de aplicações (Fortify, Jetstream, Sanctum, 2FA, Spatie roles)
- Vue 3, Pinia, Vite, Tailwind/DaisyUI e integração com Blade
- Design de API REST e Form Requests / API Resources
- Integração de pagamentos (Stripe Checkout + webhooks)
- Integração de APIs de terceiros (Google Books)
- Testes automatizados (Feature e Unit) e CI/CD com GitHub Actions
- Gestão de stock, pedidos e auditoria em sistemas transacionais
- Exportação de dados (Laravel Excel)
- Boas práticas de estrutura de projeto Laravel (services, observers, jobs, seeders)

# Possíveis melhorias

Sugestões alinhadas a lacunas ou pontos observáveis no código (sem inventar roadmap externo):

- Formalizar documentação da API (OpenAPI/Postman) — não existe no repositório.
- Adicionar Docker Compose versionado para onboarding (Sail está só em `require-dev`; sem compose no repo).
- Expandir cobertura de testes para checkout/Stripe, carrinho abandonado e reconciliação de stock (a suite atual cobre sobretudo auth, requisições, reviews, alertas, Google Books, logs e export).
- Clarificar/ativar uso de Laravel Reverb: a dependência existe, mas `routes/channels.php` indica que o chat foi removido.
- Revisar metadados do `composer.json` (ainda com nome/descrição padrão `laravel/laravel`).
- Remover/proteger credenciais e utilizador seed de desenvolvimento antes de produção (já alertado no README).
- Considerar persistência server-side do carrinho (hoje a fonte é `localStorage` no frontend).
- Avaliar paginação, cache e índices adicionais para catálogo/API em volumes maiores (não há evidência de estratégia avançada de cache de domínio além do stack Laravel padrão).
- Internacionalização completa da UI (mensagens de domínio misturam PT/EN em exceções/services).

# Resumo em até 10 linhas

Biblioteca é um sistema web full-stack em Laravel 12 + Vue 3 para gestão de catálogo, empréstimos, utilizadores e vendas. Oferece perfis Admin e Cidadão com dashboards e permissões Spatie. O fluxo de requisições controla stock, limites e atrasos, com emails e jobs agendados. Integra Google Books para pesquisa/importação e Stripe para checkout com webhooks. Inclui favoritos, alertas, reviews moderadas, sugestões, logs de auditoria e reconciliação de stock. A UI combina Blade/Jetstream com componentes Vue/Pinia. Há testes Pest/PHPUnit e CI no GitHub Actions. Base de dados relacional via migrations Eloquent (SQLite por defeito). Desenvolvido em contexto de estágio, conforme README. Adequado como peça de portfólio de backend Laravel com integrações reais e domínio de negócio completo.
)

# Stuff n' Go: web platform and API

Web platform for "Stuff n' Go", a fictional supermarket chain: an admin back office, an online shop and a REST API. Built on the Yii2 advanced application template.

The Android client is in a separate repository: [PL2-G7_ProjetoAMSI](https://github.com/FernandoJVideira/PL2-G7_ProjetoAMSI).

## Course

TeSP Programação de Sistemas de Informação, Politécnico de Leiria (ESTG), 2022/23. Group PL2 G7. Course units: Projeto and Plataformas de Sistemas de Informação.

Team:

- Diogo Lopes ([@drvlopes](https://github.com/drvlopes))
- Fernando Videira ([@FernandoJVideira](https://github.com/FernandoJVideira))
- Jorge Lopes ([@JorgeLopes2003](https://github.com/JorgeLopes2003))

## Parts

- `backend`: admin and management panel (AdminLTE). Staff log in here (Admin, Gestor, Funcionario). Screens for products, categories, sections, VAT rates (IVA), stock, stores, company data, payment methods, promo codes, orders, invoices and users. A "gestao" screen manages the per-section ticket queue and publishes updates over MQTT.
- `backend/modules/api`: REST API for the mobile app (see below).
- `frontend`: customer shop (MultiShop template). Sign-up and login, product browsing by category and name, product details, news, stores and sections, cart with promo codes and checkout (store and delivery address), orders, invoices, favourites, addresses and profile.
- `common`: models shared by all apps (users, products, carts, invoices, stores, VAT, stock, promotions, favourites, addresses) and shared config.
- `console`: console commands, including `rbac/init`, which creates the roles and permissions.

The backend also publishes MQTT messages (php-mqtt/client, topics `promo`, `seccao`, `produtos_indisponiveis`) to a broker set in `backend/config/params.php` (`mosquitto`, default `localhost`, port 1883). Failures to connect are ignored.

## Roles

Defined in `console/controllers/RbacController.php`:

| Role | Access |
|---|---|
| Admin | Backend. Full management: create, update, view and delete admins, managers, staff, clients, stores, products, categories, sections, VAT, payment methods, promo codes. Company data, statistics, order history. |
| Gestor | Backend. Manages staff, clients, products, categories, sections, VAT, payment methods, promo codes, addresses and store data. Cannot create, edit or delete admins, create stores or edit company data. |
| Funcionario | Backend. Views and manages clients, updates stock, views order history and updates order status. |
| Cliente | Shop and API only. Places orders, views own data and order history, manages favourites and addresses. No backend access. |

The RBAC script assigns the Admin role to user id 1.

## Stack

- PHP >= 8.1, Yii2 `~2.0.45` (see `composer.json`)
- MySQL or MariaDB (the dump was exported from MySQL 5.7.36)
- AdminLTE 3 (`hail812/yii2-adminlte3`), Bootstrap 5 (`yii2-bootstrap5`), MultiShop template
- dompdf, php-mqtt/client, kartik-v widgets
- Codeception 5 for tests (`backend/tests`, `frontend/tests`, `common`)

## Setup

Not run during the cleanup of this repository. Steps are taken from the repo files.

1. `composer install`
2. `php init` and choose the Development environment. When asked whether to overwrite `common/config/main-local.php`, answer No (it is tracked in the repo and already points to `stuffngo`). The `environments/dev` template would replace it with `dbname=yii2advanced`; if you overwrite it, set `dbname` back to `stuffngo`.
3. Create a database named `stuffngo` and import `database/stuffngo.sql` (tables and essential data, including the test data and the demo users below).
4. Check the credentials in `common/config/main-local.php`: `mysql:host=localhost;dbname=stuffngo`, user `root`, empty password.
5. Serve `frontend/web` and `backend/web` as two web roots, for example two XAMPP virtual hosts or `php yii serve` per app. The API is served by the backend host. The Android app ([PL2-G7_ProjetoAMSI](https://github.com/FernandoJVideira/PL2-G7_ProjetoAMSI)) builds its API URL as `http://<host>/PL2-G7_ProjetoPlatSI/backend/web/api`, so for the app the repo folder must be named `PL2-G7_ProjetoPlatSI` and sit in the web root (for example XAMPP `htdocs`).
6. Optional: run `php yii rbac/init` to recreate the roles and permissions (the dump already contains them). It wipes existing RBAC data.

Template files, not adapted to this project:

- `docker-compose.yml`: services `frontend` (port 20080), `backend` (port 21080) and `mysql` (mysql:5.7, database `yii2advanced`), with each app built from its `Dockerfile`.
- `Vagrantfile`: Ubuntu 18.04 box, hosts `y2aa-frontend.test` and `y2aa-backend.test`, needs a GitHub token in `vagrant/config/vagrant-local.yml`.

## Demo logins

All passwords are `84518451`.

| Role | Username |
|---|---|
| Admin | `admin` |
| Gestor | `gestor1`, `gestor2` |
| Funcionario | `funcionario1`, `funcionario2` |
| Cliente | `cliente1`, `cliente2` |

## API

Module `backend/modules/api`, served by the backend app under the `/api` path of its host. Responses are JSON. URL rules are in `backend/config/main.php`.

Authentication:

- `GET /api/auth` with HTTP Basic credentials returns `{"token": "<auth_key>"}`.
- All other controllers use `CustomAuth`: the token is sent as the `auth_key` query parameter and resolved to a user. Invalid tokens give 403.

Main endpoints (paths as defined by the URL rules and controller actions; not exercised):

| Method and path | Purpose |
|---|---|
| `GET /api/user` | Profile data and addresses |
| `GET /api/produtos`, `GET /api/produtos/{id}` | Product list, product detail |
| `GET /api/produtos/categoria/{id}`, `GET /api/produtos/nome/{nome}` | Products by category, by name |
| `GET /api/promocao`, `GET /api/promocao/{code}` | List promo codes, validate a code |
| `GET /api/seccao/{id}` | Sections of a store (id = store) with current and last ticket number |
| `GET /api/seccao/senha/{id}` | Take the next ticket (id = store-section id) |
| `GET /api/carrinho/{id}`, `POST /api/carrinho` | Get / create cart |
| `PUT /api/carrinho/produto`, `PATCH /api/carrinho/produto/{id}` | Add / remove cart product |
| `POST /api/carrinho/checkout` | Check out (store and address ids) |
| `DELETE /api/carrinho/{id}` | Delete cart |
| `GET /api/encomenda`, `GET /api/encomenda/{id}` | Orders |
| `GET /api/fatura`, `GET /api/fatura/{id}` | Invoices |
| `POST /api/morada`, `DELETE /api/morada/{id}` | Create / delete address |
| `GET /api/favorito`, `POST /api/favorito/{id}`, `DELETE /api/favorito/{id}` | Favourites |

API controllers: Auth, Carrinho, Default, Encomenda, Fatura, Favorito, Morada, Produto, Promocao, Seccao, User.

## Structure

```
backend/       admin panel and API module (backend/modules/api)
frontend/      customer shop
common/        shared models and config
console/       migrations and console commands (rbac/init)
environments/  dev and prod config templates used by `php init`
database/      stuffngo.sql dump
vagrant/       Vagrant provisioning files
```

Also at the root: `composer.json`, `docker-compose.yml`, `Vagrantfile`, `codeception.yml`, `init`, `requirements.php`.

## Status

Archived university project. This README was written from the code; the platform was not run during the cleanup.

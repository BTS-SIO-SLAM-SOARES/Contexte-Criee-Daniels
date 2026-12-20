# La Criée

A team web project based on the fish auction at Poulgoazec. The site includes pages for opening hours, buyer registration, fish lots and auction listings. The archived application uses PHP, CodeIgniter 3.1.8 and MySQL.

[Watch the classroom demo](docs/demo.mp4)

## Local setup

1. Use an isolated Apache environment with PHP, PDO MySQL and MySQL. Serve the checkout at `http://127.0.0.1:8088/codeIgniter318-Criee/` or change `base_url` in [config.php](application/config/config.php) to match your local path.
2. Import [the V6 SQL dump](assets/docs/BDD/ContexteCrieeSQL--V6.sql) into a fresh MySQL instance. The script creates and selects `LaCriee` and inserts example records. Older exports are under `assets/docs/BDD OLD`.
3. Configure the local database host, username, password and database name in [database.php](application/config/database.php). The model uses PDO. Keep your local settings out of version control.

## Check the first page

Open [Accueil](http://127.0.0.1:8088/codeIgniter318-Criee/index.php/Accueil) with the default path. Check for the navigation menu and the auction home page. The explicit `index.php` path avoids a dependency on URL rewriting.

The bare root follows a different route. [Welcome::index](application/controllers/Welcome.php) calls `getClients()` in [the database model](application/models/model_bddclient.php), which queries `client`. The V6 dump defines `ACHETEUR` and `COMPTE` but no `client` table. A missing-table error on that route can therefore occur after a successful import.

## Project map

- [Routes](application/config/routes.php) map page names to controller actions.
- [Welcome](application/controllers/Welcome.php) selects the view and prepares page data.
- [Views](application/views/Accueil.php) render the public pages and forms.

This is an archive of the assignment. Use local sample data when exploring the forms.

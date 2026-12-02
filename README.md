# WildGuardians

WildGuardians is a wildlife conservation awareness website. It shares information about conservation projects, endangered wildlife, and organizations working to protect animals and their habitats. Visitors can also explore adoption, donation, and membership pages.

## Project structure

```text
.
|-- index.html
|-- Css/
|   |-- animations.css
|   |-- responsive.css
|   `-- styles.css
|-- Images/
|   `-- Website image assets
|-- Pages/
|   |-- Projects.html
|   |-- about us.html
|   |-- about.html
|   |-- adopt.html
|   |-- blog.html
|   |-- payment.html
|   `-- proceed payment.html
|-- Php/
|   |-- submit_adoption.php
|   `-- submit_form.php
`-- Sql/
    `-- CREATE DATABASE company;.sql
```

Folder names use an uppercase first letter, so keep their casing when editing links or deploying to a case-sensitive server.

## Run locally

For static pages, open `index.html` in a browser. To serve the project locally with PHP installed, open a terminal in the project root and run:

```sh
php -S localhost:8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Backend and database

The `Php/` folder contains the PHP form endpoints. PHP form submissions require a PHP-enabled web server. The SQL script in `Sql/` currently contains only a `CREATE DATABASE company;` statement; configure the database, required tables, and PHP database connection before relying on form submissions.

## Main pages

- `index.html` - Home page and membership form
- `Pages/Projects.html` - Conservation projects
- `Pages/about us.html` and `Pages/about.html` - Organization information
- `Pages/blog.html` - Wildlife conservation articles
- `Pages/adopt.html` - Adoption and donation options
- `Pages/payment.html` and `Pages/proceed payment.html` - Payment pages

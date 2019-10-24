# Installation

## Prérequis

Nécessite :

* Connexion internet
* [Git 2.17.1](https://git-scm.com/downloads)
* [PHP 7.3.10](https://www.php.net/downloads.php)
* [Composer 1.9.0](https://getcomposer.org/download/)
* [Extension Selenium pour navigateur](https://www.seleniumhq.org/download/)
* [PHPUnit 8](https://phpunit.de/announcements/phpunit-8.html)

Utilise :
* Laravel 6.0.4

## Étapes

1. Cloner le repo.

```bash
git clone https://github.com/PRJG5/gmi.git
```

---

2. Installer les dépendances.

```bash
composer install
```

---

3. Copier le fichier contenant les variables d'environnement.

```bash
cp  .env.example .env
```

---

4. Générer une clef d'encryption.

```bash
php artisan key:generate
```

---

5. Base de données

Si vous utilisez une base de donnée locale, comme Sqlite,<br>
veillez à la créer et à modifier le fichier `.env` en conséquence, soit :
* le driver de la base de donnée (DB_CONNECTION=sqlite et non mysql)
* le nom de la base de donnée (DB_DATABASE= chemin absolu vers la base de données)
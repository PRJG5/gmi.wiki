# Installation

0. Prérequis

Nécessite :

* Connexion internet
* [Git 2.17.1](https://git-scm.com/downloads)
* [PHP 7.3.10](https://www.php.net/downloads.php)
* [Composer 1.9.0](https://getcomposer.org/download/)
* [Extension Selenium pour navigateur](https://www.seleniumhq.org/download/)

Utilise :
* Laravel 6.0.4
* PHPUnit 8

---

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
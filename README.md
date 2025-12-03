<div align="center">
  <h1>Laravel Inertia React Starter</h1>
  <p>Un template de démarrage moderne pour applications web avec Laravel, Inertia.js et React</p>
  
  <p align="center">
    <a href="https://laravel.com" target="_blank">
      <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
    </a>
    <a href="https://reactjs.org/" target="_blank">
      <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
    </a>
    <a href="https://inertiajs.com/" target="_blank">
      <img src="https://img.shields.io/badge/Inertia-000000?style=for-the-badge" alt="Inertia.js">
    </a>
    <a href="https://tailwindcss.com/" target="_blank">
      <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
    </a>
  </p>
</div>

## 🚀 Fonctionnalités

- **Laravel 10** - Le framework PHP pour les artisans du Web
- **Inertia.js** - Créez des applications monopages sans avoir à développer une API
- **React 18** - Bibliothèque JavaScript pour construire des interfaces utilisateur
- **Tailwind CSS** - Framework CSS utilitaire-first
- **Authentification** - Système d'authentification prêt à l'emploi
- **Dark Mode** - Support du mode sombre
- **Routing** - Gestion des routes côté serveur et client
- **Validation des formulaires** - Validation côté serveur et client
- **ESLint & Prettier** - Pour un code propre et cohérent
- **Vite** - Outil de build ultra-rapide

## 🛠 Prérequis

Avant de commencer, assurez-vous d'avoir installé sur votre machine :

- PHP 8.1 ou supérieur
- Composer
- Node.js 16+ et npm 9+
- MySQL 5.7+ ou PostgreSQL 10+
- Git

## 🚀 Installation rapide

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/mauomau/laravel-inertia-react-template.git mon-projet
   cd mon-projet/My_project
   ```

2. **Installer les dépendances PHP**
   ```bash
   composer install
   ```

3. **Installer les dépendances JavaScript**
   ```bash
   npm install
   ```

4. **Configurer l'environnement**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Configurer la base de données**
   Modifiez le fichier `.env` avec vos informations de base de données :
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=laravel
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. **Exécuter les migrations**
   ```bash
   php artisan migrate --seed
   ```

7. **Lancer les serveurs de développement**
   Dans un premier terminal :
   ```bash
   php artisan serve
   ```
   Dans un deuxième terminal :
   ```bash
   npm run dev
   ```

8. **Accéder à l'application**
   Ouvrez votre navigateur à l'adresse : [http://localhost:8000](http://localhost:8000)

## 🏗 Structure du projet

```
My_project/
├── app/                # Logique métier de l'application
├── bootstrap/          # Fichiers d'amorçage
├── config/             # Fichiers de configuration
├── database/           # Migrations, factories, seeders
├── public/             # Point d'entrée public
├── resources/
│   ├── js/             # Composants React
│   │   ├── Components/  # Composants réutilisables
│   │   └── Pages/       # Pages de l'application
│   └── views/          # Vues Blade
├── routes/             # Définition des routes
└── storage/            # Fichiers stockés
```

## 🛠 Commandes utiles

| Commande | Description |
|----------|-------------|
| `php artisan serve` | Démarrer le serveur de développement |
| `npm run dev` | Compiler les assets en mode développement |
| `npm run build` | Compiler les assets pour la production |
| `php artisan migrate` | Exécuter les migrations |
| `php artisan db:seed` | Remplir la base de données avec des données de test |

## 🔒 Authentification

Le template inclut un système d'authentification complet avec :
- Inscription
- Connexion
- Mot de passe oublié
- Réinitialisation du mot de passe
- Vérification d'email

## 🎨 Personnalisation

### Thème

Le template utilise Tailwind CSS avec un système de thème clair/sombre. Vous pouvez le personnaliser en modifiant le fichier `resources/css/app.css`.

### Composants

Les composants React sont situés dans `resources/js/Components/`. Vous pouvez les modifier ou en ajouter de nouveaux selon vos besoins.

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 📞 Support

Pour toute question ou problème, veuillez ouvrir une issue sur GitHub.

## Remerciements

Ce template a été créé avec :

- [Laravel](https://laravel.com) - Le framework PHP pour les artisans du Web
- [Inertia.js](https://inertiajs.com) - Pour créer des applications monopages sans API
- [React](https://reactjs.org) - Pour construire des interfaces utilisateur
- [Tailwind CSS](https://tailwindcss.com) - Un framework CSS utilitaire-first
- [Vite](https://vitejs.dev) - Outil de build ultra-rapide
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Redberry](https://redberry.international/laravel-development)**
- **[Active Logic](https://activelogic.com)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

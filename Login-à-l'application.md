# Connection
## Methode de connection avec le .env
Dans le .env, remplir la ligne user_id avec un utilisateur créer à l'avance qui a le rôle administrateur.
Et afin de pouvoir s'y conhencter lancer la commande:
```bash
    php artisan make:devLogin <username>
```

## Methode de connection avec Azure
### Prérequis
Suivre cette [procédure](https://github.com/CPNV-ES/Joutes-2020/wiki/Impl%C3%A9mentation-du-login-avec-Azure---Intranet)
### Connexion
* Cliquer sur le bouton login depuis la home page
* Se connecter avec son compte du CPNV
* Pour avoir un compte admin, changer les permissions de l'utilisateur avec un admin, sinon changer les permissions depuis la database 
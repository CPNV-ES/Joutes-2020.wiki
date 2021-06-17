# First use
Créer la base de donnée

    DROP DATABASE IF EXISTS joutes;
    CREATE DATABASE joutes;

**Note: Ne pas utiliser un programme externe (ex: Workbench) pour synchroniser le model de base de donnée


Et, seed la bd.

```bash
$ php artisan migrate
$ php artisan db:seed
```

![](https://github.com/CPNV-ES/Joutes-2020/blob/develop/docs/SchemaDB.png)

# Quelques champs importants
## Table users
Dans la table Users le champs "deleted_at" permet de ne pas complétement supprimer l'utilisateur grâce au SoftDelete de laravel qui rend indisponible l'enregistrement tant que le restore n'as pas été fait.

## Table contenders
Le champ "pool_from_id" reprend la pool précédente du contender.
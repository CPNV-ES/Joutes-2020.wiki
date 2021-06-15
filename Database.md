![](https://github.com/CPNV-ES/Joutes-2020/blob/develop/docs/SchemaDB.png)

# Quelques champs importants
Dans la table Users le champs "deleted_at" permet de ne pas complétement supprimer l'utilisateur grâce au SoftDelete de laravel qui rend indisponible l'enregistrement tant que le restore n'as pas été fait.
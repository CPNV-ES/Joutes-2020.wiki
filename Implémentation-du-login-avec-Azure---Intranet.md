# Documentation – Implémentation Azure
## Prérequis
Demander à un des admins de faire un nouvel enregistrement dans Azure pour y récupérer les champs ci-dessous
* Les champs sont à spécifier dans le .env
    * AZURE_KEY=
    * AZURE_SECRET=
    * AZURE_REDIRECT_URI=  
* L’url est à spécifier soi-même. 
    * Localhost pour le développement. « https://localhost/callback »
    * L’adresse hébergée en production. « https://urlswisscenter/callback »
    * Cette adresse sert de point pour le retour des informations après le login dans Azure.

## Implémentation du login
Créer le controller « App/Http/Controller/Auth/AuthController » et implémentez ce snippet
```    
public function redirectToProvider()
    {
        if(env('USER_ID'))
        {
            $this->localLogin(env('USER_ID'));
            return Redirect::to('/');
        }
        else
        {
            return Socialite::driver('azure')->redirect();
        }
    }
```
YOOO

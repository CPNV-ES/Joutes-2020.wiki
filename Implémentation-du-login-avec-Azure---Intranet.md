# Documentation – Implémentation Azure
## Prérequis
- Package laravel/socialite v5.2 (Composer)
    - socialiteproviders/microsoft-azure v4.2
    - socialiteproviders/vkontakte v4.2
- Demander à un des admins de faire un nouvel enregistrement dans Azure pour y récupérer les champs ci-dessous, cet [article](https://docs.microsoft.com/en-us/azure/active-directory/reports-monitoring/howto-configure-prerequisites-for-reporting-api) est très utile pour la configuration 
* Les champs sont à spécifier dans le .env
    * AZURE_KEY=
    * AZURE_SECRET=
    * AZURE_REDIRECT_URI=  
* L’url est à spécifier soi-même. (Nécessite HTTPS) 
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
Voici un exemple de code pour gérer le callback
```
 public function handleProviderCallback()
    {
        try {
            $user = Socialite::driver('azure')->user();
        } catch (Exception $e) {
            return Redirect::to('/auth/azure');
        }

        $authUser = findOnIntranet($user); //TODO
        if(!empty($authUser)){
            Auth::login($authUser);
        }else{
            return Redirect::to('/')->withErrors(['Votre utilisateur ne fait pas parti de l\'application']);;
        }
        return Redirect::to('/');
    }
```
Liste des routes à ajouter
```
Route::get('/auth/azure', 'Auth\AuthController@redirectToProvider')->name('login');
Route::get('/callback', 'Auth\AuthController@handleProviderCallback');
Route::post('/auth/logout', 'Auth\AuthController@logoutUser');
```
Config des clés a ajouter pour azure dans services.php
```
'azure' => [
        'client_id' => env('AZURE_KEY'),
        'client_secret' => env('AZURE_SECRET'),
        'redirect' => env('AZURE_REDIRECT_URI')
    ],
```

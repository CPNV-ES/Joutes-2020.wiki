# Deploy on SwissCenter
To deploy the project on swisscenter, you first have to merge to master and also have to push the public folder on github. Otherwise the project deployed won't have any js/css. Then, you need to make a new release.
Finally, you just have to run the commande : 
```
cap production deploy 
```
If you added some new restful routes, don't forget to add the ->register() function to them. It won't work otherwise.


If you change the repository, you'll need to apply modifications by following [this procedure](https://cpnv-es.github.io/capify_laravel_for_swisscenter.html)
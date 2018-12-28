### HEROKU

Ajouter un nom de domaine `www.mondomaine.com`

Récupérer la cible DNS fournie par Heroku `round-clam-1234567890.herokudns.com`

### OVH

#### Section mes domaines
* Sélectionner `mondomaine.com`

#### Dans l'onglet zone DNS, 
* Ajouter une entrée
* Sélectionner **CNAME**
* Ajouter les `www` dans l'espace vide avant `mondomaine.com`
* Ajouter `round-clam-1234567890.herokudns.com` dans la cible, cliquer sur **Suivant** et **Valider**

#### Dans l'onglet redirection 
* Ajouter une redirection
* Laisser vide pour rediriger le domaine, **ne pas cliquer** sur rediriger aussi `www.mondomaine.com`
* Sélectionner **vers une adresse web**
* Sélectionner **avec une redirection visible**, cliquer sur **suivant**
* Sélectionner **permanente** 
* Saisir l'url `https://www.mondomaine.com`, cliquer sur  **suivant**, puis **valider**

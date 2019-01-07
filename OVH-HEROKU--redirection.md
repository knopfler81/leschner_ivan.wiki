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


La seule solution que j'ai trouvée c'est, au niveau de OVH, de faire une redirection interne de `monsite.com` vers `www.monsite.com` sans pour autant modifier le `A` record (qui de toute façon ne servira plus). Pour cela tu vas dans l'onglet 'Redirection' et tu fais 'une redirection visible permanente'

Ensuite, au niveau de Heroku tu ajoutes un domaine custom https://devcenter.heroku.com/articles/custom-domains
en prenant ton domaine `www.monsite.com` comme référence.

Une fois que tu as ajouté ton custom domain sur Heroku, `www.monsite.com` s'apparie à quelque chose comme `www.monsite.com.herokudns.com`. Tu dois l'ajouter également dans OVH avec un `CNAME` record.
# Reedaction mail

Afin d'assurer une bonne deliverabilite des mails, la redaction du code html composant le message doit etre prise en compte.

Le mail devra etre redige au format Markdown (.md), les convertions automatiques ou la recuperation du code source du mail via le client de messagerie sont a proscrire.

Le Markdown est un language de balisage tres simple cree a la base specifiquement pour la redaction des mails et qui se presente comme ceci :

> ceci est un mot en \*\*gras\*\*    
>ceci est un mot en \*italique\*    
voici un  \[lien](exemple.fr)     
une liste :    
\- un   
\-  deux   
\- ...   
>Une ligne :   
> \***   
>\# Un titre   
>\## Un titre plus petit   
>\### Encore plus petit...   

***
Ce qui donne :
***
> ceci est un mot en **gras**  
> ceci est un mot en *italique*  
> voici un  [lien](exemple.fr)   
> une liste :  
>- un     
>- deux  
>- ...
   
>Une ligne :   
>***    
># Un titre    
>## Un titre plus petit    
>### Encore plus petit...     
>***
			
## Editeurs

Pour la redaction des mails il est possible d'utiliser un editeur markdown tel que Remarkable ou Retext (dispo sur linux et windows) qui dispose d'un apercu en direct du rendu final du texte et la possibilite d'inserer via le menu les differentes balises.

Il existe aussi des editeurs en ligne qui disposent des memes options comme [celui-ci](https://stackedit.io/app) 


## Exemples 

Penser a mettre retour a la ligne...   
Deux fichiers concernant le markdown sont disponibles dans le dossier **Samples** :+1: 
- mail.md qui est un exemple de redaction d'un mail complet en html
- markdown.md qui est un rappel de toutes les balises necessaires ainsi que plusieurs exemples d'emoji

## Exportation en html

Une fois redige le fichier devra etre exporte en format html (tous les editeurs proposent cette fonction). Il est possible de visualiser le resultat final en ouvrant le fichier html cree avec son navigateur web.
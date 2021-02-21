

Afin d'assurer une bonne déliverabilité des mails, la rédaction du code html composant le message doit être prise en compte.

Le mail devra être rédigé au format Markdown (.md), les conversions automatiques ou la récupération du code source du mail via le client de messagerie sont a proscrire.

*Ne pas suivre ces consignes augmentera le risque de mails non délivrés car catégorisés en spam.*

Le Markdown est un langage de balisage très simple crée a la base spécifiquement pour la rédaction des mails et qui se présente comme ceci :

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
			
## Éditeurs

Pour la rédaction des mails il est possible d'utiliser un éditeur markdown tel que Remarkable ou Retext (dispo sur linux et windows) qui dispose d'un aperçu en direct du rendu final du texte et la possibilité d’insérer via le menu les différentes balises.

Il existe aussi des éditeurs en ligne qui disposent les mêmes options comme [celui-ci.](https://stackedit.io/app) 


## Exemples 


Deux fichiers concernant le markdown sont disponibles dans le dossier **Samples**
- mail.md qui est un exemple de rédaction d'un mail complet
- markdown.md qui est un rappel de toutes les balises nécessaires ainsi que plusieurs exemples d'emoji

## Variables

Ce programme est écrit pour prendre en compte 2 variables a modifier dans le texte du mail, le prénom et le lien catalogue.
Ces 2 variables devront être indiquées **exactement**  avec ces termes :
> variable1
>  variable2

Exemple :

> Salut variable1,    
> voila le lien du catalogue :    
> variable2 

## Exportation en html

Une fois rédigé le fichier devra être exporte en format html (tous les éditeurs proposent cette fonction). Il est possible de visualiser le résultat final en ouvrant le fichier html crée avec son navigateur web.
Le fichier sera de préférence nomme sur ce modèle afin d’éviter des confusions entre fichiers.
>mail_s43.html
## Bienvenue sur la partie du wiki consacrée à notre équipe de développement !

Vous retrouverez ici toutes les informations qui vous seront utiles pour le développement du projet.

<u>Essayez de les respecter le plus possible !</u> 😄 

***

## Normes de nommages

### <u>Commit</u>

Essayez de mettre des noms de commits clair pour que tout le monde (y compris vous plus tard) sachiez à quoi il correspond.

Si possible essayez de préciser au début du commit le type de commit dont il s'agit en <u>majuscule</u> (FIX, ADD, REMOVE, ...)

*<u>Exemple</u>: "FIX: annonces qui s'affichaient avant qu'elles soient chargées", ou encore "ADD: création de la page acheter"*

/!\ Faites des commits et push <u>**régulièrement**</u> pour éviter de perdre du code /!\

***

### <u>Branches (git)</u>

Mettez le nom de la branche sur laquelle vous travaillez suivi d'un underscore ( _ ) puis la fonctionnalité que vous voulez faire (vous pouvez éventuellement en mettre un deuxième si vous ne faites qu'une partie de la fonctionnalité).

*<u>Exemple</u>: "development_images" ,ou encore "development_messages_envois"*

***

### <u> Composants</u>

Lorsque vous créez un composant, créez d'abord un <u>dossier</u> qui porte le nom de votre composant (essayez d'être explicite !)

Créez ensuite un fichier <u>index.jsx</u> puis un fichier s'appelant comme votre dossier mais .css <u>nomDuDossier.css</u>

* Pour les **nom des dossiers** écrivez les en <u>PascalCase</u> (majuscule au début et à chaque changement de mot)

* Pour le **nom des fichiers style** (css) écrivez les en <u>camelCase</u> (minuscule au début puis majuscule à chaque changement de mot)

*<u>Exemple</u>: "Dossier: CreerAnnonce, puis fichiers: index.jsx et creerAnnonce.css"*

***

## Bonnes pratiques

* 📚 Essayez de <u>**documenter votre code au fur et à mesure**</u> *(au moins savoir quel code fait quoi)* => Ça nous facilitera la tâche pour quand on devra la faire entièrement !

* 📡 Faites des <u>commits réguliers et **CLAIR**</u> dans leurs noms

* ⚙️ Faites une branche par fonctionnalité (Cf Normes de nommages), et merger la dans development une fois qu'elle est <u>entièrement finie</u> (ou avant si nécessaire mais mieux vaux éviter)

* 🦠 Faites un code sécurisé tout au long du développement, aussi bien pour les utilisateurs que pour nous à resécuriser 😉 

* 💎 Essayez de produire un code le plus <u>optimisé</u> mais surtout <u>**compréhensible**</u> possible pour que quelqu'un d'autre que vous puisse le comprendre, le réutiliser et le modifier ou l'adapter si besoin

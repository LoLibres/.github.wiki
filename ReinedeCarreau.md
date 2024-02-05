# **Telegram**

[Coming soon]

# **FOSDEM 2024**


## Conférence 1 : "A murder party with Lea"

Projet présenté par *Pierre Denis*, qui travaille comme ingénieur logiciel à *Space*.

#### Présentation générale
Lea (qui se prononce "lia" - L'IA) est un programme Python créé pour aider à _calculer des probabilités_, intuitif et facile à utiliser. Ses capacités sont présentées sur la base d'un scénario de résolution d'enquête policière :

*Le Dr Black a été trouvé mort. Quatre suspects potentiels devront être étudiés. Nous disposons, pour chacun, de la probabilité qu'il soit coupable :*
- *Colonel Mustard - 40%*
- *Mrs Peacock - 25%*
- *Mrs White - 10%*
- *Professeur Plum - 25%*

*Nous possédons également des informations fournies par Sigmund, un* profiler *de génie :*
- *Si Mrs White est l'assassin, alors il y a une probabilité de 95% qu'elle ne se présente pas à l'interrogatoire, contre 20% sinon.*
- *Si Mrs Peacock est innocente, alors il y a une probabilité de 75% qu'elle sache qui est l'assassin.*
- *Si Mrs Peacock est l'assassin ou si elle sait qui est l'assassin, alors il y a 50% de chance pour qu'elle soit ivre. Si elle est innocente, cette probabilité tombe à 10%.*
- *Si le Colonel Mustard est l'assassin, alors il y a 75% de chance que le Professeur Plum l'accuse, et 5% sinon.*

Ces informations peuvent ensuite être transcrites dans le _langage Python_ pour être exploitées par Lea.

#### Les fonctionnalités de Lea

Lea fonctionne sur le modèle d'un _lancer de dé_ ou d'un jeu de _pile ou face_ : on programme ce dé en fonction des probabilités que l'on veut traiter. Par exemple, un dé peut tirer au sort le coupable selon les probabilités initiales : 1/10 pour Mrs White, 1/4 pour Mrs Peacock et le Professeur Plum, 4/10 pour le Colonel Mustard. La bibliothèque Matplotlib est intégré au programme, ce qui permet de voir les résultats sous forme d'histogrammes et, en cas de grand nombre de lancers, la fonction Lea.val() affiche les résultats obtenus. 

Pour les problèmes plus complexes, comme celui de cette enquête policière, Lea permet aussi de manipuler les probabilités conditionnelles, et donc de définir des Booléens afin de pouvoir les mettre en place. Cela se fait en combinant les différents dés. 

Plusieurs problèmes de probabilités classiques sont ainsi facilement traitées par Lea : un exemple issu de *The Doctrine of Chance* d'[Abraham de Moivre](https://fr.wikipedia.org/wiki/Abraham_de_Moivre) (calculer la probabilité de tomber sur l'as avec trois lancés) ; le célèbre [paradoxe des deux enfants](https://fr.wikipedia.org/wiki/Paradoxe_des_deux_enfants) ; le [problème de Monty Hall](https://fr.wikipedia.org/wiki/Probl%C3%A8me_de_Monty_Hall).

Lea sera également utile aux joueurs de RPG, s'il faut calculer ses chances de gagner un combat contre un ennemi. Associée à une liste de mots et de règles de grammaire, Lea est aussi un très bon générateur de phrases aléatoires. 

#### Probabilités et affaires judiciaires
Le traitement du scénario présenté ci-dessus se fait donc grâce à la combinaison des informations fournies. On construit un [réseau bayésien](https://fr.wikipedia.org/wiki/R%C3%A9seau_bay%C3%A9sien) pour déterminer les probabilité général puis, à partir d'une liste de preuves, on pose les conditions qui mènent au résultat final (par exemple : *Mrs White n'est pas venue à l'interrogatoire*, *Mrs Peacock est ivre*, *Le tueur est une femme*, ...)

Si la présentation s'appuie sur un scénario ludique, une *murder party*, Pierre Denis rappelle le rôle que peut avoir le calcul de probabilités dans les affaires judiciaires réelles. En particulier, il rappelle le cas du bordereau de l'Affaire Dreyfus, qui s'est fondé sur un mauvais calcul de probabilités. 

## Conférence 2 : "Building the world’s virtual classroom"
Cette conférence, initialement proposée par Fred Dixon et Steven Muegge, n'a été présentée que par ce dernier, son collègue étant absent. Steve Muegge est le directeur exécutif de "BigBlueButton", la plateforme dont il est question ici.

#### "BigBlueButton", une introduction
*BigBlueButton* est une plateforme de visioconférences créée en 2007 à l'Université de Carlton, utilisée pour construire des classes virtuelles, fondé sur un LMS ([learning management system](https://fr.wikipedia.org/wiki/Learning_management_system)) : son objectif est de développer l'éducation à distance. Les cours en ligne y sont proposés dans plus de 55 langues, l'organisation compte plus de 150 développeurs ayant participé au projet et se fait dans la protection des données personnelles.   

#### Développement et réception
Depuis sa création en 2007, BigBlueButton n'a cessé de se développé et a trouvé son apogée pendant la période la pandémie de Covid 19. Dans le Baden-Württemberg en Allemagne, un total de 185 000 utilisateurs pour 3000 écoles ont fait usage de la plateforme. En France, le Ministère de l'Education Nationale a mis la plateforme a disposition des enseignants et utilisée par 500 000 individus. 

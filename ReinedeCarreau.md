# **Telegram**

[Coming soon]

# **FOSDEM 2024**


## Conférence 1 : "A murder party with Lea"

Projet présenté par *Pierre Denis*, qui travaille comme ingénieur logiciel à *Space*.

#### Présentation générale
Lea (qui se prononce "lia" - L'IA) est un programme Python créé pour aider à calculer des probabilités, intuitif et facile à utiliser. Ses capacités sont présentées sur la base d'un scénario de résolution d'enquête policière :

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

Ces informations peuvent ensuite être transcrites dans le langage Python pour être exploitées par Lea.

#### Les fonctionnalités de Lea

Lea fonctionne sur le modèle d'un _lancer de dé_ ou d'un jeu de _pile ou face_ : on programme ce dé en fonction des probabilités que l'on veut traiter. Par exemple, un dé peut tirer au sort le coupable selon les probabilités initiales : 1/10 pour Mrs White, 1/4 pour Mrs Peacock et le Professeur Plum, 4/10 pour le Colonel Mustard. La bibliothèque Matplotlib est intégré au programme, ce qui permet de voir les résultats sous forme d'histogrammes et, en cas de grand nombre de lancers, la fonction Lea.val() affiche les résultats obtenus. 

Pour les problèmes plus complexes, comme celui de cette enquête policière, Lea permet aussi de manipuler les probabilités conditionnelles, et donc de définir des Booléens afin de pouvoir les mettre en place. Cela se fait en combinant les différents dés. 
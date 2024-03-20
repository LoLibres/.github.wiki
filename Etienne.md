<div align = "justify">  

# Telegram
 
## Terrorisme : am, stram, gram, pic et pic et Telegram

### <u>Terrorisme sur messagerie</u> 

L'assassinat d'un prêtre par deux djihadistes se revendiquant de l'état islamique a déclenché des réflexions sur l'utilisation des outils de messageries, notamment Telegram.
Cette application a été mis sur le devant de la scène par la presse, via des articles présentant l'application comme impénétrables et donc idéale pour passer des messages discrètement.
Les politiques soulèvent alors la question de l'accès aux conversations par la mise à disposition des outils de déchiffrage particulièrement lors des enquêtes. L'article questionne la véracité de ces déclarations et suggère un motif caché qui reste à prouver.

### <u>Les fonctionnements de Telegram</u> 
Il existe deux modes de fonctionnement.
Le premier est le fonctionnement entre deux interlocuteurs, les conversations sont alors chiffrées de bout en bout (si activé car ce n'est pas le fonctionnement par défaut). Ce chiffrage dépend alors seulement des appareils et Telegram ne peut pas avoir accès à ces messages. Sauf faille de sécurité.

Dans le cas de conversations groupées, le chiffrement se fait par les serveurs Telegram, ce  qui signifie qu'ils ont accès aux contenus des conversations. Bien que réticent à fournir les contenus, Telegram pourrait changer d'avis en tenant compte du terrorisme.

### <u>Utilisation par les terroristes</u> 

L'utilisation faite par les terroristes est simple, créer une conversation de groupe dans laquelle on ne peut rentrer que par invitation, à l'aide d'un lien. La difficulté réside dans le contrôle, pour rester discret il faut être peu nombreux, mais le but étant de recruter, le nombre de participants augmente forcément. Ce qui crée des failles et rend possible l'infiltration par les services de défense du territoire. 
Pourquoi utiliser Telegram ? D'après l'article, Telegram est "mainstream", et que l'applications a été utilisée en masse suite à la mise en place de suspensions de compte massives sur twitter. Une application victime de son succès utilisée par des internautes comme les autres (avec toutefois des intentions pas comme les autres).

La dernière partie de cet article questionne le fonctionnement des services de renseignement qui avaient infiltré le réseau. Est-ce un problème d'efficacité, d'organisation, de moyens ? Il est question également du fatalisme de ne pouvoir tout contrer et que parfois certains passeront entre les mailles du filet. Mais est-ce acceptable politiquement ? Est-ce plus facile de rejeter la faute sur l'application, d'en faire une récupération politique pour passer des projets discutables ?




# FOSDEM

## Murder party with Lea

### Qui est Lea ?
Lea est un module de programmation python développé pour calculer des probabilités dans le cas de situations présentant nombre d'incertitudes. Ce programme basé sur un système de lancé de dés, bien que pouvant traiter des problèmes difficiles, est capable de présenter les probabilités sous différentes formes ce qui en fait un outil utile pour l'instruction et pour apprendre les probabilités, quel que soit le niveau.

### Commment fonctionne Lea ?

En utilisant un cas de jeu type "Cluedo", Pierre Denis, le créateur du programme, introduit le contexte avec des assertions présentant des probabilités relativement complexes.
Lea est programmée et paramétrable en mode fraction pour une meilleure visibilité et une utilisation éducative. M. Denis fait une démonstration de l'outil et des nombreuses possibilités de paramétrage possible en utilisant la simple pièce et le jeu de pile ou face. Toujours pour présenter les usages de l'outil Lea, on se retrouve à calculer la probabilité d'obtenir "un" sur un lancer de trois dés, puis à se battre contre un troll dans un combat de jeu de rôle. 
Les probabilités imbriquées nous permettent d'obtenir un histogramme des dégâts potentiels si le nain touche sa cible, en fonction des dés lancés pour infliger des blessures. Sont abordés également le paradoxe des deux enfants et le problème de Monty Hall.

Après avoir présentés les possibilités de programmation et de calculs via les différents exemples, M. Denis revient à sa situation initiale et nous présente via un histogramme (à l'aide de l'import Matplotlib), un agencement des données initiales. On y ajoute les données d'un profiler nommer Sigmund qui vont ajouter des variables supplémentaires. 
En ajoutant des données les unes après les autres, Lea affine son "jugement" et plus on apporte de données, plus elle pourra apporter de la précision dans ses prévisions.
Voici les données initiales du jeu :

Le Dr Black a été assassiné. Il y a quatre suspects dont voici les noms et la probabilité de culpabilité :

    * Colonel Moutarde : 40%
    * Mademoiselle Peacock : 25%
    * Mademoiselle White : 10%
    * Professeur Plum : 25%

Le profiler Sigmund, personnage du jeu, ajoute les informations suivantes :

    > Si Mademoiselle White est l'assassin, il y a une probabilité de 95% qu'elle ne se présente pas à l'interrogatoire, 20% sinon.
    > Si Mademoiselle Peacock est innocente, il y a une probabilité de 75% qu'elle sache qui est l'assassin.
    > Si Mademoiselle Peacock est l'assassin ou sait qui il est, il y a 50% de chance qu'elle soit ivre. Si elle est innocente, cette probabilité tombe à 10%.
    > Si le Colonel Moutarde est l'assassin, il y a 75% de chance que le Professeur Plum l'accuse, 5% sinon.


### Applications supplémentaires

Une application très importante et la possibilité d'utiliser des variables au sens mathématiques. Lea est en effet capable de produire des résultats en utilisant le calcul littéral.
De plus en entrant dans des bases de données des règles de grammaires et des listes de vocabulaires, Lea est capable de générer aléatoirement des phrases grammaticalement correctes et de les lire. 
Pour finir avec humour, M.Denis nous propose un léger bug dû à un oubli d'import !

Les utilisations sont impressionnantes et semblent avoir un champ d'application très large et particulièrement lors de vraies affaires judiciaires, même si le cas présenté ici est ludique.


# COPYLEFT

![image](https://github.com/LoLibres/.github/assets/157988996/9b57afe4-e236-43dd-9d4a-666bef73390b "Score copyleft")

















</div>

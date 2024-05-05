# TP1 : Telegram
## Le monde selon Telegram 
Telegram, par ses qualités cryptographiques et ses infrastructures juridiques et techniques complexes, est souvent présenté comme la plateforme de messagerie qu’utilisent les djihadistes. Ses infrastructures techniques seraient réparties sur plusieurs points de la planète pour des raisons de vitesse et de sécurité, et ceci lui permettra, juridiquement, d’être hors de portée des Etats.

### Coding Dojo
Le code source de Telegram contient les adresses IP sur lesquelles les applications trouvent un serveur MTProto auquel se connecter (MTProto est le nom du protocole de communication). Chaque IP désigne le point d’entrée d’un Data Center, qui héberge en fait un groupe de serveurs.

Pour pouvoir ajouter des data centers en cas de besoin, sans que l’utilisateur ait besoin d’effectuer une mise à jour à chaque fois, les développeurs de Telegram ont mis en place un mécanisme qui permet de récupérer une liste à jour des adresses à partir de l’adresse de départ.

### Internet vu du ciel
En général, on se représente Internet comme un réseau en étoile avec un centre où ils résident les informations. En fait, Internet est décentralisé, comme un maillage de réseaux qui sont interconnectés. 

Par exemple, le cheminement des informations pour une recherche Google est comme ceci : il passe d’abord par le réseau de fournisseur d’accès, puis par les réseaux des points d’échange, jusqu’à arriver au réseau interne de l’un des centres de données de Google qui permettra au paquet d’arriver à destination.

Chacun de ces réseaux, gérés par des hébergeurs (universités, fournisseurs…) sont intégrés à un Autonomous System (AS) qui annonce l’ensemble des adresses IP qu’il contrôle, et via le protocole BGP, trouve une route à emprunter pour passer d’un réseau à un autre. Telegram possède trois AS, qui au total annonce un peu plus de 8000 adresses IPv4. 

Deux des AS de Telegram sont appairés à d’autres entreprises (Hurricane Electric et Vodafone Group), et possèdent des outils qui permette de trouver des routes BGP plus facilement depuis différentes implantations. Certaines de ces routes permettent de déduire approximativement l’emplacement des data centers de Telegram (deux DC aux Etats-Unis, deux autres aux Pays-Bas et le dernier à Singapour). 

### Atlas to the rescue
Pour vérifier l’emplacement des data centers, on peut utiliser RIPE Atlas, un réseau de mesure composé de milliers de sondes installées dans la plupart des pays qui permettent de faires des mesures basiques comme l’accessibilité, latence, routes et résolution de noms de domaine. On peut aussi vérifier si un pays ou un opérateur censure un site Web.

Ce qui nous intéresse, pour vérifier l’emplacement des DC, est la mesure du ping c’est-à-dire mesurer le temps nécessaire pour obtenir une réponse à une requête envoyée à machine donnée, plus ce temps est court, plus l’endroit où on sonde est proche des DC de Telegram. Par exemple en effectuant la mesure depuis une sonde située à Singapour, on obtient un temps inférieur à 3 ms, ce qui est bien en dessous de ce qu’on obtient depuis la Malaisie, la Thaïlande, l’Australie et le Japon. Selon cette mesure, il est très probable qu’un des DC se trouve bien à Singapour. 

### Eparpillé façon puzzle

Lorsqu’un utilisateur essais de connecter son appareil à son compte Telegram, l’application transmet son numéro de mobile à une serveur Telegram. Au départ de cette séquence, l’application se connecte à un DC au hasard, le serveur possède alors des codes d’erreur pour demander à l’app de migrer vers un autre DC. Par exemple, lorsque l’utilisateur n’a pas de compte Telegram, le code ‘NETWORK_MIGRATE’ est renvoyé. Dans ce cas, le server essaie alors de déterminer l’emplacement de l’utilisateur à partir de l’adresse IP de son terminal et lui propose le DC le plus proche. En revanche si le numéro de téléphone est connu, le serveur renvoie le code d’erreur ‘PHONE_MIGRATE’ et migre vers le DC auquel l’utilisateur est associé. Ensuite, toutes les données de l’utilisateur seront stockées dans le DC choisi. 

L’infrastructure de Telegram est donc distribuée sur trois parties du monde qui opèrent relativement indépendamment les unes des autres. 

### Pataphysique des câbles
Singapour, les Pays-Bas et la Floride ne sont pas sélectionnés par hasard, ils sont choisis en raison de leur emplacement stratégique, leur connectivité et leur densité en centres de données. Ils sont donc choisis pour des raisons techniques. Cependant ces choix n’offrent aucune garantie en termes de sécurité, car les législations de ces régions permettent des saisies de données et des interceptions par les agences gouvernementales. 

En revanche, le développement du chiffrement en transit rend les interceptions de données sur les réseaux de plus en plus inefficace, poussant les autorités à se concentrer sur les fournisseurs de services et les hébergeurs. Des pratiques telles que le scan d’emails, comme celui de Yahoo ! pour le compte d’une agence gouvernementale américaine pourraient devenir plus courantes à l’avenir. 

Le créateur de Telegram, Pavel Durov, invite les utilisateurs qui ne feraient pas confiance en l’application de n’utiliser que les secret chats, c’est-à-dire le chiffrement de bout en bout. 

# TP3 : FOSDEM 2024
## Les stratégies pour construire une communauté open source

L’objectif de cette conférence est de répondre à la problématique suivante : comment construit-on une communauté open source pour qu’elle soit durable sur le long terme ?
Il y a plusieurs problèmes, d’abord le problème humain car un projet open source ne peut pas exister sans ses contributeurs. Puis le problème des ressources. Aujourd’hui, nous avons beaucoup de projets open source pour peu de contributeurs, donc peu de projets arrivent à conclusion.

### Les motivations

En général, une personne se lance dans la contribution d’un projet open source soit parce que c’est leur profession, soit parce qu’ils sont à la recherche d’expérience. 
Mais cette dernière ne donne pas une raison pour rester sur le même projet. Donc comment motiver les contributeurs ?
-	L’importance d’une bonne communication
-	Être proactif, aider ses pairs quand ils rencontrent un problème, poser des questions spécifiques au projet
-	Rendre son travail accessible, il faut que les autres contributeurs puissent voir ce qu’il a été fait, et le travail en cours de traitement. 

### Gouvernance de projet

Chaque projet doit avoir une documentation claire sur les règles de collaboration, ainsi que l’ambition du projet, en citant les objectifs atteignables et ceux qui le sont moins. Il est primordial que la documentation soit explicite pour que ce soit plus facile pour les contributeurs. 
Qui prend les décisions ? Où poser des questions et contacter les autres contributeurs ? Quelles sont les règles en matière de collaboration ? Tout ceci sont exemples de choses importantes à renseigner. Les documents d’intégration doivent également comporter des informations comme la manière d’effectuer les tests, les instructions relatives aux exigences et les demandes de tirage, ainsi que la configuration de l’environnement de développement.

### Le plan d’action (Roadmap) 

Le plan d’action est indispensable pour que les contributeurs aient une vision commune du projet et une idée de la progression. Le partage de données et rendre son travail accessible permet de mieux collaborer sur le plan d’action à adopter pour les prochaines étapes du projet plus efficacement. 
Afin de réaliser son plan d’action, il est intéressant de commencer avec les objectifs : qu’est ce qui est important pour le projet ? Quelles sont les étapes ? Il peut être bien d’aligner ces objectifs avec la communauté (cela motivera l’équipe et permettra d’impliquer la communauté dans le projet) 

### Echelle de contribution 

Définir une hiérarchie de direction, en donnant la possibilité aux contributeurs d’évoluer vers de nouveaux rôles à responsabilité croissante. Par exemple, un contributeur peut devenir chef de projet, puis monter la hiérarchie jusqu’au plus haut niveau de responsabilité : la maintenance de projet (long terme). 
Prévoir des mesures pour que le projet puisse continuer même après le départ d’une personne a un poste clé. Pour cela, il peut être utile d’être proactif dans la promotion des personnes travaillant sur le projet, afin de garder une hiérarchie dynamique et permettre aux personnes au rôle de maintenance pouvoir prendre leur « retraire ». 

### Choisir les bons indicateurs

Ils dépendent principalement de l’objectif, il faut donc commencer par là et déterminer les critères importants. Il faut bien évidement que ces critères soient mesurables pour pouvoir être utile (par exemple, pour Chaos Project nous aurons un indicateur CNCF etc…).

### Être stratégique 

Développez votre communauté tout en atteignant les objectifs : trouvez des contributeurs pour vous aider avec les documentations, le marketing, la gestion de communauté ou d’autres activités similaires. 

### Mesurer la durabilité du projet

-	Réactivité : plus le projet est grand, plus il faudra de temps pour le clonage et la résolution de problèmes
-	Type de contributeurs : sont-ils des contributeurs occasionnels ? Des réguliers ? 
-	Risque : si un contributeur à un rôle clé doit partir, il faudra les remplacer au plus vite (sinon cela posera un problème pour le projet, le mettre en stand-by ou même être abandonné)

### Conclusion : Mesurer, améliorer, surveiller

Construire une communauté durable est en effet difficile, mais en réfléchissant aux objectifs visés et en utilisant des mesures et indicateurs, cela permettra de trouver des nouvelles façons d’améliorer une communauté open source.  

# TP4 : Ethique

## Qu’est-ce qu’un “Logiciel Libre” ?

Tout d’abord, un logiciel libre ne signifie pas « entrée libre » dans le sens du prix, mais fait plutôt référence à la liberté d’expression. 

Un programme est un logiciel libre si les utilisateurs ont ces quatre types de liberté :
-	Liberté 0 : exécuter le programme, pour tous les usages
-	Liberté 1 : étudier le fonctionnement du programme et l’adapter à ses besoins
-	Liberté 2 : redistribuer des copies (gratuites ou payantes) 
-	Liberté 3 : accès au code source, possibilité d’améliorer le programme et la liberté de publier ou non les modifications (sans être obligé de prévenir qui que ce soit où de payer pour avoir une permission) 

Dans ces libertés, il est question de l’utilisateur et pas du développeur : ainsi l’utilisateur peut utiliser un programme comme bon lui semble, et partager une copie à un autre utilisateur qui pourra lui aussi l’exécuter à sa préférence sans contraintes ni conditions.

La seule ‘contrainte’ demandée lorsqu’on redistribue une copie, il faut inclure le code source à la fois pour la version modifiée et non modifiée du programme, ainsi que sa forme binaire ou exécutable. Le public doit avoir la liberté, lui aussi, de redistribuer ces formes s’ils le peuvent. 

Certains types de règles sur la distribution du logiciel libre sont acceptables, tant qu’elles n’entrent pas en conflit avec les libertés fondamentales (ex : le copyleft, qui protège ces libertés fondamentales).

Par exemple, un logiciel qualifié non-libre est un programme dans lequel le développeur possède le droit de révoquer votre licence sans que vous n’ayez fait quoi que ce soit de mal. 

Dire qu’une licence de logiciel est libre ou non fait l’objet d’une réflexion intense au niveau de l’acceptable et du non acceptable sur les restrictions de la licence. Si celles-ci portent atteinte à la liberté d’utilisation/modification/distribution et qu’elles ne sont pas légitimes, la licence sera qualifiée de non-libre. 

# TP5 : Pandoc

- Conversion Markdown vers PDF pour l'article FOSDEM (TP3) : [FOSDEM.pdf](https://github.com/LoLibres/.github/files/15210171/FOSDEM.pdf)
- Conversion Markdown vers DOCX pour l'article Ethique (TP4) : [Ethique.docx](https://github.com/LoLibres/.github/files/15210173/Ethique.docx)

# TP6 : COPYLEFT

![IMG_20240505_121122](https://github.com/LoLibres/.github/assets/158044400/c9133ee9-b02c-4170-ac7b-01ece0bd9089)





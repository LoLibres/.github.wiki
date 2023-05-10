# FOSDEM23

![fosdem2023](https://www.gentoo.org/assets/img/news/2023/logo-fosdem-2023.png)

## Construire une entreprise évolutive basée sur OSS

## Lien vers la conférence 

[Building a scalable OSS Based Business](https://fosdem.org/2023/schedule/event/business_guidebook/)


## Conférencier

[Matt Yonkovit](https://fosdem.org/2023/schedule/speaker/matt_yonkovit/) responsable de la stratégie open source chez [Scarf](https://about.scarf.sh/), entreprise développant des outils de metrics pour applications open source.


## Résumé

Les projets developpant des applications open source sont très différents des autres car les utilisateurs sont déjà existants. L'application est déjà disponible et mise en production. L'objectif du projet est alors de créer un besoin qui va au delà du modèle gratuit et pour lequel l'utilisateur sera prêt à payer. Le succès d'un projet open source est différent d'un succès commercial. L'utilisation en masse de l'outil n'est pas suffisant, il faut convertir les utilisateurs en clients. 

> **If that car was open source, you can set the price of the car but someone can simply take it home and not pay you or anyone.**

### Business Models

#### Open core
-> L'open core consiste à fournir une application gratuite à intégrer au sein du système IT d'une entreprise. Les fonctionnalités suplémentaires dédiées aux clients les plus avancés sont alors payantes. Le cloud a actuellement tendance a entravé ce type de business model (licences GPL / Enterprise).
#### Saas / cloud
-> L'application est disponible en téléchargement mais les clients peuvent basculer en mode saas avec externalisation de la gestion de l'infrastructure. 
#### Services
-> Il s'agit ici de vendre des resources dédiées au support ou au deployment de l'application. C'est le moyen le plus simple afin de lancer un projet mais cette source de revenue est limitée par les resources disponibles.

### Conversion des clients

Comme nous le mentionions, la bascule des clients en mode payant est la clé d'un projet open source.
De nombreux utilisateurs vont télécharger l'application pour la déployer et la tester, certains d'entre eux continueront l'utilisation en production et peu basculeront en mode payant.

Il s'agit donc d'habituer l'utilisateur tout en créeant des besoins supplémentaires avec suffisamment de valeur ajoutée pour inciter l'utilisateur à devenir client. 

Par ailleurs, plus le projet fédère un grand nombre d'utilisateurs, plus les clients potentiels seront nombreux.
Il s'agit alors de développer une communauté guidée elle-même par des évangelistes, qui permettront d'augmenter la visibilité du projet.
Matt Yonkovit,  met l'accent sur le fait que dans le futur le dévelopement marketing d'une entreprise sera dépendant de la gestion communautaire et non l'inverse comme c'est le cas aujourd'hui.
L'outil open source doit non seulement résoudre un probléme avec une business value, mais aussi marquer les esprits pour permettre sa diffusion via recommandation ou bouche à oreille.

Le conférencier diffuse également certains conseils afin de développer un projet open source avec succès. _Je note pour ma part que ces conseils ne se limitent cependant pas aux projets open source_:
* Créer une interface utilisateur agréable et adaptée aussi bien aux nouveaux utilisateurs qu'aux plus avancés.
* Configurer des valeurs par défaut à l'application, afin qu'elle soit prête à l'emploi.
* Permettre un debuggage facile. L'application sans bug n'existe pas, il faut permettre une analyse détailler des potentiels problèmes techniques.
* Connaitre ses utilisateurs et leurs besoins afin de satisfaire leurs attentes.
* Créer du contenu comme des tutoriaux, des videos, des forums de discussions, une page support pour éviter aux utilisateurs de se sentir seul en cas de problèmes.
* Communiquer, faites usage par exemple, du newsjacking (publier sur des sujets d'actualité.


### Utilisation de metrics

Comme tout projet, le recueil d'informations et d'indicateurs est vital pour évaluer les progrès et prendre les décisions adéquates. De nombreux types de metrics existent, voici les plus importantes pour un projet open source:

1. Visibilité
- Le traffic sur le site web
- Le rating de application (nombre d'etoiles)
- L'engagement de la communauté par les tutoriaux et la documentation disponible
- Le nombre de vues uniques
- Les consultations de la page des prix

2. Utilisation
- Le nombre de téléchargements
- Les enregistrements de nouveaux utilisateurs
- Les Utilisateurs de long terme

3. Conversion 
- Le ratio clients/utilisateurs

4. Rétention
- Longévité des clients
- Taux d'abandons

Cependant, il faut être conscients que les metrics ne reflètent pas toujours la réalité car des bons ratings peuvent être achetés ou des robots peuvent télécharger une application.


# Éthique

<img src="https://user-images.githubusercontent.com/73788308/234856114-3e3b433f-8e42-4de4-bdcf-34a4819dd4a0.png" alt="copyleft" width="200"/>

## Qu'est ce que Copyleft ?

Avant d'aborder la notion de copyleft, il est important de caractériser la notion de logiciel libre et de bien distinguer la notion de gratuité et de liberté. Un logiciel libre est un programme informatique dont le code source est disponible et peut être executé, copié, distribué, étudié ou modifié librement par l'utilisateur en respectant certaines conditions énoncées dans sa licence. La gratuité n'est pas un des critère définissant un logiciel libre.

Ces 4 critères sont essentiels afin de caractériser un logiciel libre:
* La liberté d'utiliser le logiciel, pour n'importe quelle fin.
* La liberté d'étudier le fonctionnement du logiciel, et de l'adapter à ses besoins.
* La liberté de redistribuer des copies du logiciel à d'autres personnes.
* La liberté d'améliorer le logiciel, et de distribuer ces améliorations au public.


Le copyleft, est une des règles de distribution de logiciels libres qui garantit qu'aucune restriction n'est ajoutée lors de la redistribution du programmel. Il s'agit donc d'une clause de la licence d'un logiciel libre qui protégent les libertés fondamentales. La GNU GPL par exemple, est l'une des licences de logiciels libres les plus connues et elle contient une clause de copyleft.

Copyleft est une méthode de protection des libertés des utilisateurs de logiciels libres, en garantissant que ces libertés sont maintenues pour toutes les versions modifiées et distribuées ultérieurement. C'est un méthode moins restrictive que les alternatives aux logiciels propriétaires.

En pratique, cela signifie qu'un créateur peut choisir d'utiliser une licence de Copyleft pour protéger son œuvre, qui permettra à d'autres de l'utiliser, de la modifier et de la redistribuer tout en s'assurant que les versions modifiées restent également ouvertes et libres.

Sans copyleft, rien n'empeche un individu de s'approprier un logiciel libre disponible dans le domaine public, d'y effectuer quelques modifications pour rendre ce logiciel propriétaire. Le copyleft, permet d'éviter ainsi cette appropriation du logiciel en garantissant la continuité du caractère libre de toutes les futures versions. Le nom copyleft s'oppose au copyright qui restreint la liberté des utilisateurs, d'où son nom left (gauche) à l'inverse de right (droite). 

> Par ailleurs, il est intéressant de noter deux paradoxes:
> - le copyright permet d'implémenter le copyleft car le premier est nécessaire afin d'inscrire le second dans les droits d'auteurs du logiciel. 
> - les licences de logiciels libres plus permissives comme les licences BSD ou MIT ne sont pas suffisamment contraignantes pour garantir la continuité du caratère libre du logiciel.


_Recherche annexe des licences libres les plus courantes :_

* Licence publique générale GNU (GPL) : c'est la licence la plus utilisée pour les logiciels libres. Elle permet aux utilisateurs de copier, distribuer et modifier le logiciel tout en garantissant que les versions modifiées soient également libres et ouvertes.

* Licence MIT : cette licence est plus permissive que la GPL. Elle permet aux utilisateurs de copier, distribuer et modifier le logiciel, même à des fins commerciales, mais ne garantit pas que les versions modifiées soient également libres et ouvertes.

* Licence Apache : cette licence est également permissive et permet aux utilisateurs de copier, distribuer et modifier le logiciel à des fins commerciales ou non commerciales. Elle exige toutefois que les utilisateurs donnent crédit aux auteurs originaux et incluent une copie de la licence dans toutes les distributions.

* Licence Creative Commons : il s'agit d'une famille de licences qui s'appliquent à toutes sortes de contenus créatifs, notamment les œuvres d'art, les textes et les vidéos. Ces licences permettent aux créateurs de définir les conditions d'utilisation de leur travail, allant de la simple attribution à l'utilisation non commerciale et à la modification.

* Licence BSD : cette licence est très permissive et permet aux utilisateurs de copier, distribuer et modifier le logiciel, y compris à des fins commerciales, sans garantir que les versions modifiées soient également libres et ouvertes. Seul un crédit à l’auteur est nécessaire.




# Telegram 

<img src="https://upload.wikimedia.org/wikipedia/commons/8/82/Telegram_logo.svg" alt="Telegram" width="200"/>

## Le monde selon Telegram

[Lien vers l'article](https://reflets.info/articles/le-monde-selon-telegram) _sur reflets.info daté du 6 octobre 2016_

Telegram est devenu une alternative populaire à WhatsApp et à d'autres applications de messagerie en raison de sa sécurité et de son chiffrement.
L'auteur de cet article vérifie minitieusement les propos d'un développeur de Telegram, qui expliquait la nature décentralisée de infrastucture de l'application de messagerie «répartie sur plusieurs points de la planète, pour des raisons de vitesse et de sécurité ».
Ainsi, Telegram se mettrait « hors de portée des États », non seulement en s'abritant derrière une structure juridique complexe et par l'usage du chiffrement, mais aussi par le truchement d'une infrastructure distribuée.

L'investigation de l'auteur mène à 5 data centers situés aux Etats-Unis, aux Pays-Bas et à Singapour, on parle ainsi d'infrastructure distribuée.
Le serveur Telegram auquel un utilisateur sera connecté sera le datacenter le plus proche de sa position géographique.

<img src="https://reflets.info/system/images/attachments/1cfd4ff5-1452-4982-8299-9c9c07a403ed/big.png?1518650092#center" alt="Telegram" width="400"/>


L'auteur note également non sans sarcasme que les pays dans lesquels les serveurs de Telegram se trouvent ne sont pas réputés pour "se soucier de la vie privée" des utilisateurs. Ainsi, Telegram n'a pas chosit ces emplacements afin de brouiller les pistes en matière de sécurité et de confidentialité mais pour couvrir une grande zone géographique, se rappochant de ses utilisateurs à l'instar des opérateurs internet.
Par ailleurs, les communications classiques sur Telegram ne sont cryptées que durant leur transmission. Les données arrivent en clair sur le serveur donc de plus en plus de de services de renseignements s'interessent aux données décryptées stockées sur les serveurs, ce qui de rendra de plus en plus difficile de croire que Telegram soit impermeable aux oreilles externes.



# Copyleft

![record](https://user-images.githubusercontent.com/73788308/233922686-177d8e73-8f2e-4182-8a31-e6b133b3bd15.png)


***

pdf version >>> [jonker1 - MarkDown to PDF](https://github.com/LoLibres/.github/files/11347020/jonker1.md.-.Grip.pdf)



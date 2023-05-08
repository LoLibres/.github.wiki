# FOSDEM 2023
## Recommandations musicales simples et ouvertes avec Python
### Introduction
La conférence est présenté par Sam Thursfield, un ingénieur logiciel vivant en Espagne qui travaille principalement sur les possibilités de travail collaboratif et d'échange en informatique. Il présente dans un premier temps l'évolution des outils disponibles pour écouter de la musique avant de

### Rapide historique des outils musicaux

+ Dans les années 1990, le principal moyen d'écouter de la musique était la cassette qui avait pour avantage d'être facile à partager. Par contre, créer un playlist prenait beaucoup de temps.

* Dans les années 2000, le principal moyen d'écouter de la musique étaient des logiciels tels que Winamp ou XMMS qui permettaient de créer des playlists rapidement. Au contraire des cassettes, ses logiciels rendaient difficile le partage de playlists car tout le monde n'avait pas le même type de baladeurs.

- De nos jours, et depuis les années 2010, on utilise très majoritairement les logiciels en ligne tels que Spotify, YouTube ou Deezer. Grâce à ces logiciels, il est à la fois possible de créer et de partager des playlists facilement. De plus, ils proposent des musiques à ajouter à nos playlists et peuvent même créer des playlist entière automatiquement.

### Les logiques derrière la conception d'un logiciel

#### Spotify 
Spotify est une entreprise privée, elle donc donc pour objectif de baisser à maximum les coûts notamment la rémunération des artistes pour donner le plus possible d'argent aux actionnaires et investisseurs. L'application offre une utilisation assez passive à ses clients : lorsqu'on écoute un album, elle ajoute automatiquement des musiques une fois la fin de l'album atteinte. Elle utilise pour cela un algorithme ce qui à fini par avoir un impact sur la musique elle-même puisque les artistes ont adapté leur musique l'algorithme. Ainsi les longues introductions sont devenues rares car les 15 - 20 premières secondes sont les plus importante pour l'algorithme de Spotify.  
  
#### L'"anti-Spotify"
Sam Thursfield a donc réfléchi à comment on pourrait inventer un logiciel qui serait l'exact opposé de Spotify. Il serait à but non-lucratif, mettrait les artistes avant en proposant de consulter leur site, les rémunèrerait grâce au financement participatif sur des plateformes comme Patreon. On pourrait également choisir où sont stockées les musiques, les télécharger et les partager. Sam Thursfield a donc commencer à tester des idées. 

#### Dynamicland
L'idée de Dynamicland est que toute la pièce est un ordinateur. On peut écrire des programmes sur une feuille A4 et les utiliser en déplacent physiquement les feuilles. De plus il s'agit de d'un projet collaboratif. Cela semblent être de bons principes à suivre.

#### Git
Git est également un logiciel intéressant. Il fonctionne grâce à une structure arborescente, il permet de faire travailler beaucoup de personnes sur le même projet car il autorise la créations et utilisations imbriquée de multiples petits programmes écrits dans des langages informatique différents.
 
### Calliope
Calliope présente tout comme une playlist. Ce logiciel est collaboratif et la maintenance est facile à réaliser. Il est écrit en Python.
Les playlists ne sont pas représenté comme des listes mais comme une suite d'éléments. On peut ainsi mélanger les playlists, les trier ou encore récupérer le premier élément. 
Mais pour être plus efficace, on voudrait qu'un algorithme puisse faire des playlists automatiquement. 

#### L'algorithme de création des playlists
Un algorithme pour créer des playlists repose sur un objectif simple : à partir d'une grande playlist -l'ensemble des musiques disponibles- créer une ou des playlists plus petites.
Trois éléments sont essentiels : 

+ La date de la musique, ou plutôt la date de la découverte de la musique par l'utilisateur. Calliope utilise pour cela pylistenbrainz, un programme écrit en python.

- Les informations propre à la musique. Cela comprend l'artiste, le titre ou le nom de l'album mais aussi l'url du document. Calliope utilise pour cela beets, un programme écrit en python.

* La composition voulue. Cela peut être un pourcentage des titres de la playlist d'un certains genre, artiste ou album. Calliope utilise pour cela simpleai, un programme écrit en python.

# Éthique

## Logiciel libre

On peut définir un logiciel comme libre s'il respect 4 principes : 

+ La liberté utiliser le logiciel et l'utiliser pour n'importe quel objectif. 

- La liberté d'étudier le  fonctionnement du programme.
 
* La liberté de partager et de dupliquer le programme.

+ La liberté de modifier et d'améliorer le logiciel et de partager ces modifications.

## Le copyleft

Le copyleft a pour objectif de protéger des logiciels libre de la privatisation. En effet, un individu pourrait reprendre un logiciel libre y faire seulement quelques modifications et le présenter comme un logiciel propriétaire. Il permet donc à un logiciel libre et à ses différentes versions de rester libres. Un exemple de licence de copyleft est GNU GPL. 

Le copyleft n'a pas pour vocation à supprimer le concept juridique de copyright, il s'appuie même dessus. En effet, un copyleft est un copyright mais avec des conditions. C'est conditions garantisse que le programme originel reste libre et que ses différentes versions aussi.
![image](https://user-images.githubusercontent.com/111540503/236837492-90a05622-0512-47d4-ae3b-4a56a27959cd.png)

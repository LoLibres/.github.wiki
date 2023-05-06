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

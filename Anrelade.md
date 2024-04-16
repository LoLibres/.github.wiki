

# TP 3 : FOSDEM 2024 

## **Conférence : Artificial intelligence and Copyright (Intelligence artificielle et Copyright), Andrew Katz **


Il y a plusieurs mythes relatifs à la relation à l’application des copyright à l’intelligence artificielle, dont : 
- un modèle d'intelligence artificielle est constitué de données, or les données ne peuvent pas être soumises à copyright ; 
- au demeurant, réunir des données non soumises à copyright permet de n'avoir aucun problème ; 
- tout ce qui est généré ("output") par une intelligence artificielle ne peut pas être soumis à copyright ; 
- du code généré par des intelligences artificielles ne peut pas déclencher d'obligations de redistribution (Copyleft). 

À l'opposé de ces mythes, cette conférence vise à montrer que : 
- un modèle d’intelligence artificielle peut « contenir » des œuvres dérivées et soumises à copyright ; 
- ce n'est pas parce qu'une intelligence artificielle a été entraînée avec des données qui ne sont pas soumises à copyright qu'elle ne peut pas générer des œuvres qui elles peuvent être soumises à copyright ; 
- des œuvres générées par intelligence artificielle peuvent enfreindre un copyright, ou déclencher des obligations de redistribution (copyleft). 

Une remarque : l'auteur s'exprime surtout pour les systèmes juridiques pour lesquelles il est compétent, en l'occurrence pour l’Angleterre et le Pays de Galle, mais les règles sont suffisamment générales pour qu'elles s'appliquent à un grand nombre de systèmes juridiques, en l'occurrence celui des Etats-Unis et celui de l'Union européenne. 

Concernant les intelligences artificielles, un copyright peut être enfreint à trois étapes : 
1 : au moment de l’ingestion des données ; 
2 : lorsqu'un modèle est transféré, en particulier d’une juridiction à l’autre ; 
3 : le moment où l’IA génère des résultats. 

Quelques rappels sur le copyright : 
1/ Si j’écris un opéra sur le Seigneur des anneaux, il s’agit d’une « œuvre dérivée » (derivative work)
=> Pour le jouer, il faut une licence de Middle Earth Enterprises et de moi. 

2/ Distinction entre le copyright et l’idée : les idées ne sont pas sujettes à copyright, tandis que c’est le cas des expressions. En droit civil : il n’importe pas si on avait l’intention d’enfreindre un copyright. Il n'y a pas d’infraction lorsque deux personnes travaillent indépendamment. Il est toutefois difficile d'invoquer cette règle pour échapper au copyright. En effet, il suffit que la personne détentrice 

3/ Les logiciels sont globalement protégés de la même manière que les œuvres littéraires (c'est le aux Etats-Unis et dans l’Union européenne). 

Revenons à l'intelligence artificielle : 

Un modèle est un ensemble de « faits statistiques ». Peut-il contenir des œuvre dérivées et soumises à copyright ? 

En amont : même si on ne peut pas désassembler ("reverse engineer") le modèle pour déterminer son contenu, cela ne signifie pas qu’il ne contient pas des œuvres soumises à copyright. Des techniques existent d'ailleurs pour savoir si un modèle d’IA a été alimentée par certaines œuvres, comme l'usage de mots qui ne reviennent dans aucune autre œuvre. 
En aval : on peut demander à un modèle de générer des œuvres dérivées. 

Est-ce que l’IA peut reprendre les idées, mais laisser de coté l’expression, et donc ne pas enfreindre le copyright ? Si une intelligence artificielle génère un contenu identique ou similaire à une œuvre protégée, et que l’œuvre protégée fait partie des données d’entraînement, alors il est vraisemblable que le juge détermine que le contenu produit enfreint le copyright. Il est possible que ce soit le cas même si l'œuvre en question ne fait pas partie des données d'entraînement. 
 
Comment éviter cela ? 

Il est possible de filtrer ce qui est généré par l'intelligence artificielle de manière à faire en sorte qu'elle ne produise pas d'œuvres enfreignant un copyright. Le fonctionnement est similaire à celui de l’algorithme de YouTube, et "Copilot duplication detection" permet déjà de faire ce genre de choses. 

Des questions juridiques restent en suspens. Par exemple, il existe une clause spécifique au Royaume-Uni selon laquelle les contenus générés par des intelligences artificielles appartiennent aux personnes qui ont "fait l'arrangement", mais cette notion n'est pas claire : est-ce le concepteur du modèle, ou la personne qui inscrit une commande ? Il s'agirait plutôt de la personne qui inscrit la commande, mais les décisions de justice à venir préciseront tout cela. 

# TP 4 : Ethique des logiciels libres

Richard M. Stallman : qu'est-ce qu'un "logiciel libre" ? 

Définition du logiciel libre : la liberté pour les utilisateurs d'exécuter, de copier, de distribuer, de modifier et d'améliorer le logiciel. Cette liberté n'implique pas que le logiciel soit gratuit : il est possible de payer pour obtenir un logiciel libre. Des logiciels commerciaux existent, et sont même importants. 

Être un logiciel libre suppose une condition : l'accessibilité du corde source. 

Le copyleft est une règle qui signifie, pour simplifier, que lorsque vous que des programmes sont redistribués, des restrictions ne doivent pas être ajoutes pour retirer les libertés fondamentales au public.  Le projet GNU fait usage d'un copyleft, mais ce n'est pas le cas de tous les logiciels libres. 

Développer un logiciel libre ne signifie pas non plus être au-delà du contrôle gouvernemental et des sanctions économiques. Un Etat peut tout à fait imposer des restrictions à la distribution des logiciels. Toutefois, le développeur du logiciel ne doit jamais placer ces restrictions de sa propre initiative, de sorte à ce qu'elles n'affectent pas les personnes qui se trouvent hors des juridictions concernées. 

Les manuels font partie des logiciels libres, et donc ils doivent être également libres. 

Le terme "d'open source" est proche de celui de logiciel libre, mais les deux ne sont pas parfaitement identiques. La notion de "logiciel libre" a des exigences plus importantes en termes de liberté que celle d'open source, ce qui explique pourquoi il vaut mieux la privilégier. 


Richard M. Stallman : pourquoi le Copyleft ? 

Toute personne qui utilise un code "libre" dans un logiciel non-libre essaie d'interdire cette possibilité aux autres. On pourrait croire, par conséquent, que ce n'est pas le problème de la personne qui a rédigé initialement ce code. 

Or, au contraire, cette personne aurait pu utiliser un "copyleft", et donc empêcher la réutilisation de son code à des fins contraires à celle du logiciel libre. Richard M. Stallman en parle en termes éthiques : si on laisse faire, on manque à son devoir de défendre cette liberté pour les autres. 

Il ne s'agit pas d'accuser toute personne qui diffuse un code sous une des licences BSD ou "non-copyleft", mais d'insister sur l'importance d'utiliser le copyleft. 

# TP 5 : Pandoc 

Les articles précédents ont été convertis en format DocBook grâce à Pandoc. 

[TP5.txt](https://github.com/LoLibres/.github/files/15001776/TP5.txt)



# TP 6 : Copyleft 

![HS](https://github.com/LoLibres/.github/assets/158500472/097c2dd7-9259-4f2d-8bae-4ca9f20fe29e)




_Atelier de recherches encadrées 2022-2023: FOSDEM 2023_


# FOSDEM : [Documentation continue de votre code python](https://fosdem.org/2023/schedule/event/python_continuous_documentation/) 

|             Title                       |  Day   |  Room    | Track  | Start |  End  | 
| --------------------------------------- |:------:|:--------:|:------:|:-----:|------:|
| [Continuous documentation for your code](https://fosdem.org/2023/schedule/event/python_continuous_documentation/)                 | Sunday | UD2.218A | Python | 15:00 | 15:30 |


[Anastasiia Tymoshchuk](https://github.com/atymoshchuk)

_Associate director of Engineering @Soundwide, Berlin_


![](https://fosdem.org/2023/schedule/speaker/anastasiia_tymoshchuk/848f72d54abe289bb0ae979faa6edb294a477245545cfc501d0173f27526cd75.jpg)



[Slides](https://fosdem.org/2023/schedule/event/python_continuous_documentation/attachments/slides/5929/export/events/attachments/python_continuous_documentation/slides/5929/ContinuousDocumentationSlides.pdf)



## 1. Introduction et contexte

**Documentez-vous** votre code ? 

Pensez-vous que c'est important ?

**Imaginez** que vous retourniez voir votre code 6 mois plus tard ... il y a une forte probabilité que vous deviez passer un certain temps à retrouver comment fonctionne votre code.
Ou imaginez que votre mission est de débugger un code en production écrit par quelqu'un d'autre, en absence de documentation et sans que personne ne connaisse actuellement le fonctionnement du code...  

Il y a de **nombreux bénéfices** à implémenter une **documentation continue** de votre code:

. Embarquement facile de nouveaux membres d'équipe,

. **Partage** facile de connaissance,

. **Mise à jour** facilitée, 

. Visibilité des objectifs et motivations de chaque partie du code,

. **Contribution** simplifiée si votre code est **open source**. 


[The Documentation System](https://documentation.divio.com) identifie non pas une seule chose appelée **Documentation**, mais quatre: les **guides méthodologiques** (approches orientées sur les objectifs ou sur les problèmes), les **tutoriels** (approches orientées sur l'apprentissage), les **explications** (approches orientées sur la compréhension), et les **références** (approches orientées sur l'information).


## 2. Approche orientée sur les objectifs : Guides méthodologiques

les guides méthodologiques sont des recettes, destinées à remplir un **but identifié**. Ils ne sont pas à confondre avec les tutoriels: les guides méthodologiques répondent à une **question précise** que pose l'utilisateur. 

les guides méthodologiques sont simples et souvent faciles à écrire, et doivent obéir à quelques règles:

. _Fournir une série d'étapes claires_, à suivre dans l'ordre. Les guides méthodologiques doivent être **fiables**.

. _Se concentrer sur les résultats_. les explications détaillées sont hors-sujet.

. _Résoudre un problème particulier_. On suppose que le lecteur connaît déjà l'objectif à atteindre.

. _Ne pas expliquer les concepts_. 

. _Permettre une flexibilité_. Les guides méthodologiques doivent permettre plusieurs façons de résoudre un problème. 

. _Rester succint_. L'**utilisabilité** est plus importante que la complétude. 

. _Bien nommer les guides méthodologiques_. Le **titre** du document doit dire exactement à l'utilisateur ce qu'il fait.

## 3. Approche orientée sur l'apprentissage : Tutoriels

Les tutoriels sont des **leçons** qui prennent le lecteur par la main à travers un processus destiné à un projet complet. ils sont ce dont un projet a besoin pour montrer à un débutant ce qu'il peut en faire. Les tutoriels sont orientés vers l'**apprentissage**, et plus spécifiquement _apprendre comment_ plutôt qu'_apprendre quoi_. Les tutoriels sont écrits en mode enseignant, et doivent pouvoir être suivis par un débutant complet. La plupart des logiciels ont - _au mieux_ - de très mauvais tutoriels, un frein à l'acquisition de nouveaux utilisateurs.

Les tutoriels doivent être utiles aux débutants, faciles à suivre, pleins de sens, robustes, et être maintenus à jour. Quelques règles sont à respecter:

. _Permettre à l'utilisateur d'apprendre en faisant_. 

. _Pouvoir démarrer_ même si l'**utilisateur débutant** ne fait pas ce qu'un expérimenté ferait. il ne s'agit pas d'un guide de bonnes pratiques.

. _Etre sûr que le tutoriel fonctionne_. C'est le plus important, et doit mettre l'utilisateur en pleine confiance. 

. _Etre sûr que l'utilisateur voit immédiatement les résultats_ même s'ils sont modestes. 

. _Rendre le tutoriel réparable_ de façon fiable.  

. _Se concentrer sur des étapes concrètes_, pas des concepts abstraits.

. _Fournir le minimum d'explications nécessaires_.  

. _Rester sur les étapes que l'utilisateur doit faire_. Toutes les options de votre commande ne sont pas pertinentes pour l'utilisateur et n'ont pas besoin d'être décrites. 

## 4. Approche orientée sur la compréhension : Explications

Les explications _ou discussions_ **clarifient et éclairent** un sujet particulier. Ce sont des documentations basées sur la **compréhension**. 
Elles sont discursives par nature, et permettent de prendre du recul sur l'application documentée. Ce type de documentation est rarement créée explicitement, et est souvent dispersée dans les autres sections. La section peut exister et être nommée _Background_, _Autres notes_, ou _Points clés_. 

Les explications respectent un nombre limité de règles:

. _Fournir un contexte_. Les explications détaillent le background, le contexte, et le _pourquoi_ - decisions, raisons historiques, contraintes techniques.  

. _Discuter les alternatives et les opinions_ ou les multiples différentes approches pour la même question.

. _Ne pas fournir d'instructions_. Les explications ne fournissent pas la discussion technique des autres documentations.  

## 5. Approche orientée sur l'information : Références

Les références sont des **descriptions** techniques de la machinerie et comment l'utiliser. Les références ont un seul rôle: décrire. Elles sont **basées sur le code**: elles décrivent les classes clés, les API, les fonctions, les champs, les attributs, les méthodes, et comment les utiliser. Les références sont des approches spécifiquement orientées sur l'**information**. Elles doivent être austères et aller directement au point précis. Il ne s'agit pas de guides méthodologiques, l'objectif n'est pas de guider l'utilisateur dans la méthode d'utilisation. 

Leur écriture respecte quelques règles:

. _Structurer la documentation autour du code_. La documentation de type références a la même structure que le code, afin que l'utilisateur puisse naviguer dans les deux en parallèle. 

. _Etre cohérent_. Dans une documentation de type références, la structure, le ton, le format, doivent être cohérents. 

. _Se contenter de décrire_. La description est aussi claire et complète que possible, en évitant toute tentation de guide méthodologique. 

. _Etre précis_. Les références doivent être précises et être maintenues à jour.  


## 6. Outils pour débuter

[Sphinx](https://docs.readthedocs.io/en/stable/intro/getting-started-with-sphinx.html)

[MkDocs](https://realpython.com/python-project-documentation-with-mkdocs/)


## 7. Bibliographies et lectures complémentaires

1.[simple_docs](https://github.com/atymoshchuk/simple_docs_setup)

2.[Read the Docs](https://readthedocs.org)

3.[Diataxis](https://diataxis.fr)

4.[Understand Legacy Code](https://understandlegacycode.com/blog/where-to-put-documentation/)

# ETHIQUE : [La propriété logicielle, le paradoxe théorique](https://dl.flext.net/Ethique_des_Logiciels_Libres.pdf)

_commentaire de l' article issu de "l'anarchisme triomphant: le logiciel libre et la mort du copyright", in : [Ethique des logiciels libres](https://dl.flext.net/Ethique_des_Logiciels_Libres.pdf), Richard M. Stallman & Eben Moglen, traduction Française : Pierre-Yves Gibello. @Eben Moglen, 2003_

## Synthèse

Le concept de "logiciel" (software) a été développé pour signifier les parties modifiables (donc programmables) d'une machine (donc d'un ordinateur) en comparaison au non-modifiable devenu le "matériel" (hardware). Le concept de logiciel est devenu pour l'informatique l'expression du comportement des machines, et est rentré symboliquement dans la culture générale occidentale comme essence immatérielle métaphore du comportement acquis en opposition à l'inné.
 
Avec la numérisation massive de la société ces trente dernières années et avec l'accélération croissante de cette numérisation avec les mises en réseau, le droit commercial s'est adapté en appliquant la propriété intellectuelle aux logiciels. 

Les hypothèses sous-jacentes de ce chapitre du texte sont que: 

(1) la numérisation massive de nos sociétés génère une quantité exponentielle et bientôt incommensurable de programmes informatiques de plus en plus enchevêtrés, entre lesquels la distinction en terme de droit économique et moral et donc de propriété intellectuelle va devenir infiniment complexe et compliquée et va finir par perdre son sens, 

(2) toute tentative vaine de résistance à cette complexification inexorable est le fait d'agents économiques privilégiés soucieux du fonctionnement financier du système au bénéfice d'un nombre limité de propriétaires actuels, et se fait au détriment de la qualité des programmes informatiques et donc des utilisateurs.   

## Pour comprendre et aller plus loin

La propriété intellectuelle est de 4 types dans les lois en vigueur dans les pays et organisations internationales : le brevet, le droit d'auteur, les secrets commerciaux, les marques commerciales. La place de la propriété intellectuelle du "logiciel" entre ces 4 types varie donc en fonction du pays, de la culture, et du droit considéré. 
Il est intéressant d'ailleurs de noter que le droit Français est l'un des seuls à utiliser le terme de "logiciel". la plupart des autres pays comme les Etats-Unis, le Japon, etc, utilisent dans les textes le terme de "programme informatique". La traduction Française de ce texte a donc suivi le concept Francisé, là où le texte originel faisait sans doute référence au concept dans le droit Américain et donc celui de programme informatique avec un sens plus large.

Dans le droit Américain, pays de common law, la notion de copyright est utilisée comme équivalente à la notion de droit d'auteur utilisé dans les pays de droit civil comme la France. Néanmoins, ces notions ne sont pas similaires. Le copyright relève plus d’une logique économique et accorde un [droit moral](https://fr.wikipedia.org/wiki/Droit_moral) restreint, là où le [droit d'auteur](https://fr.wikipedia.org/wiki/Droit_d%27auteur) assure un droit moral fort en s'appuyant sur [le lien entre l'auteur et son œuvre](https://fr.wikipedia.org/wiki/Droit_d%27auteur#Fondements_philosophiques).

**Sources complémentaires:**

**https://cpl.thalesgroup.com/fr/software-monetization/protecting-software-intellectual-property**

**https://www.murielle-cahen.com/publications/logiciel-auteur.asp**

**https://fr.wikipedia.org/wiki/Copyright**


# TELEGRAM [Censure : 2018, une année noire pour les libertés](https://reflets.info/articles/censure-2018-une-annee-noire-pour-les-libertes)

Après Google, Amazon interdit le domain fronting

## Synthèse

Les applications de messagerie possédant un protocole de chiffrement élevé (comme TELEGRAM ou SIGNAL par exemple), posent un problème potentiel de sécurité aux états et aux services de renseignements qui ne peuvent accéder aux contenus en absence de coopération de l'entreprise éditrice de l'application. 

Plusieurs pays (Russie, Egypte, Émirats arabes unis, Qatar, etc) refusent tout compromis de "sécurité" au nom de la liberté, et plusieurs pays ont ainsi choisi de bloquer l'application SIGNAL ne coopérant pas avec les autorités.
 
La méthode utilisée par SIGNAL pour contourner cette censure reposait en 2018 sur le domain fronting, qui consiste à se faire passer pour une application autorisée en utilisant un subterfuge de nom de domaine.  

Or, l'utilisation subterfuge d'un nom de domaine commercial (Google, Amazon, etc) pour contourner la censure et permettre la connexion à une application interdite peut porter préjudice au nom emprunté, dont des plages de domaine peuvent se retrouver secondairement bloquées partiellement ou en totalité dans les états concernés. 

Google, puis Amazon, ont donc interdit aux applications tierces et particulièrement dans ce cas à SIGNAL d'utiliser leurs noms de domaine sans autorisation, sous peine de suspension d'accès à leurs services (et notamment pour Amazon, à AWS).

Il s'agissait (en 2018) donc d'un coup très dur porté à la liberté d'expression dans ces pays à la censure forte.    

## Pour comprendre et aller plus loin

[Domain Fronting](https://fr.wikipedia.org/wiki/Domain_fronting) : le domain fronting (utilisation de [domaine-écran](https://fr.wikipedia.org/wiki/Domain_fronting#cite_note-1), [écran de domaines](https://fr.wikipedia.org/wiki/Domain_fronting#cite_note-2) ou [façade de domaine](https://fr.wikipedia.org/wiki/Domain_fronting#cite_note-3) en français) est une technique qui permet de contourner la [censure d'Internet](https://fr.wikipedia.org/wiki/Censure_d%27Internet) en dissimulant la véritable destination d'une connexion. Fonctionnant au niveau de la [couche application](https://fr.wikipedia.org/wiki/Suite_des_protocoles_Internet#Couches_TCP/IP), cette technique permet à un utilisateur de se connecter par [HTTPS](https://fr.wikipedia.org/wiki/HyperText_Transfer_Protocol_Secure) à un service interdit, tout en paraissant communiquer avec un site différent.

[Souq.com](https://en.wikipedia.org/wiki/Souq_(company)) : la plus grande plateforme de commerce en ligne du monde arabe, rachetée par Amazon en 2017, devenue [Amazon.eg](https://www.amazon.eg).

[SIGNAL et le chiffrement](https://www.developpez.com/actu/338110/Signal-les-responsables-de-l-application-de-messagerie-affirment-qu-ils-ne-feront-aucun-compromis-sur-le-chiffrement-alors-que-de-nombreux-gouvernements-critiquent-le-chiffrement/)


# COPYLEFT

![image](https://user-images.githubusercontent.com/55149590/232904352-73a6947d-f8c7-42d0-93ae-f14c909a31b4.png)

# CONVERSION MARKDOWN

https://pandoc.org/

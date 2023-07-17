# Introduction
Le système est composé de trois fiches d'acteurs et de quatre fiches d'objets.

**Les acteurs sont :**
* [Personnage](https://github.com/Zakarik/foundry-mm3/wiki/Fran%C3%A7ais#personnage) : Les héros ou méchants.
* [Véhicule](https://github.com/Zakarik/foundry-mm3/wiki/Fran%C3%A7ais#véhicule) : Les véhicules.
* [QG](https://github.com/Zakarik/foundry-mm3/wiki/Fran%C3%A7ais#qg) : Le ou les QG des héros / méchants.

**Les objets sont :**
* [Pouvoir](https://github.com/Zakarik/foundry-mm3/wiki/Fran%C3%A7ais#pouvoirs) : Les pouvoirs.
* Modificateur : Les modificateurs des pouvoirs. (Extras / Défauts)
* Talent : Les talents des personnages.
* Équipement : Les équipements des personnages.

## Personnage
### Informations
![Informations](https://github.com/Zakarik/foundry-mm3/assets/8583530/c8912d45-e638-467b-91df-5b92644ce053)
1. Véritable nom
2. Nom de héros / méchant
3. Détails personnels
4. Si l'identité est publique ou secrète. Cliquez dessus pour passer de l'un à l'autre. Une identité secrète signifie que les personnes ayant un accès limité à la fiche ne verront que le nom de héros/méchant, et pas sa véritable identité.
5. Le niveau de puissance.
6. Le total de points de pouvoirs. Il est possible de cliquer dessus pour avoir les détails. Il y a également une sections "divers" pour ajouter des dépenses personnalisées si nécessaire. Si l'actuel (le premier chiffre) est supérieur au total que vous possédez (le second chiffre), l'actuel apparait en rouge.
7. La barre de navigation de la fiche, l'onglet actif est en surbrillance.
8. L'image du personnage.
9. La description physique du personnage. Elle est visible de ceux qui ont un accès limité à la fiche.
10. Les motivations et complications. Cliquez sur "Ajouter" pour en ajouter de nouvelles. Vous pourrez ainsi rentrer un titre et une description pour chacune d'elle.

11. Historique du personnage.

### Caractéristiques & Compétences
![Caractéristiques & Compétences](https://github.com/Zakarik/foundry-mm3/assets/8583530/df46bb7a-0a04-49af-9612-85d71ba847c0)
1. Les caractéristiques. Seul la colonne "Base" est utilisée pour le calcul des PP, la colonne "Divers" étant utilisée pour tous les autres bonus.
2. Les compétences. Les colonnes "Total" et "Carac." sont automatiquement calculées. La colonne "Rang" est celle qui sert au calcul des PP. La colonne "Autre" sert pour tous les autres bonus. Il est possible d'ajouter des compétences au "Combat au contact", "Combat à distance" et "Expertise" en cliquant sur les boutons ajouter correspondant. Voir ci-dessous pour quelques détails pour _Expertise_. Vous pouvez faire un jet en cliquant sur le nom de la compétence (ou sur le symbole du dé pour "Combat au contact", "Combat à distance", "Expertise").
3. C'est ici que vous pouvez rentrer vos PP de départ et les PP que vous gagnez au fur et à mesure, qui servent à définir vos PP totaux.
4. C'est ici que vous pouvez rentrer vos points d'héroismes restants. Chaque fois que vous prenez une blessure (un échec au jet de robustesse), vous les mettrez ici et ça s'appliquera en malus aux prochains jets de robustesses.
5. Voici vos défenses. Les colonnes "Total" et "Carac." sont auto-calculées. La colonne "Points" participe au calcul des PP. La colonne "Divers" sert pour tous les autres bonus. Les DD d'Esquive et de Parade sont auto-calculés.
6. C'est ici qu'apparaissent votre score d'initiative et vos attaques. La case du milieu vous permet d'ajouter un bonus au besoin. Vous pouvez ajouter de nouvelles attaques manuellement en utilisant le bouton "Ajouter". A noter que toutes les compétences de "Combat au contact" et "Combat à distance" ajouteront automatiquement une attaque. Voir plus bas pour plus de détails.
7. Les Stratégies et États. Lorsque vous utilisez une stratégie, c'est ici que vous rentrerez les bonus / malus que ça vous donne. Il vous suffit de rentrer une seule des deux valeurs, la seconde est alors auto-calculée. Pour les États, ça vous permet d'indiquer les éventuels malus que vous avez lorsque vous les subissez en Attaque ou pour vos Rangs d'Effets.

8. C'est ici que vous prenez quelques notes et pouvez noter les états dont vous souffrez.

***
**EXPERTISE**

![Expertise](https://github.com/Zakarik/foundry-mm3/assets/8583530/5882b4de-458f-4743-b748-15384e747110)

Il est formaté exactement comme le reste, mais avec une petite spécificité.
Vous pouvez cliquer sur l'abréviation de la caractéristique ("INT") pour changer la caractéristique liée.

**ATTAQUE**

![Attaque](https://github.com/Zakarik/foundry-mm3/assets/8583530/454d9eed-0ab1-4731-abc4-a8074c823ec0)

L'**encart rouge** vous montre à quoi ressemble une attaque ajoutée automatiquement via une compétence de combat. Vous avez le nom, le score d'Attaque (qui vient de la compétence), quel score il faut obtenir sur le dé pour faire un critique, le rang d'effet du pouvoir et enfin le jet de défense pour se défendre contre l'attaque. Il y a aussi un encart pour noter des détails utiles sur l'attaque.

Le symbole du cahier ouvre les options avancées que vous pouvez voir dans l'**encart bleu**. Dans ces options avancées, vous pouvez modifier le DD auquel l'attaque est opposé, il est également possible de régler l'attaque pour qu'elle ne fasse aucun jet d'attaque et affiche uniquement le DD de défense à battre (Esquive ou Parade). Il est aussi possible de régler le score de base du jet de défense (15 pour la robustesse et 10 pour les autres, par défaut), auquel s'ajoute le rang d'effet. **Attention **: Si vous changez la défense APRES avoir réglé la base du jet de défense, celui-ci sera remis au score par défaut pour la nouvelle défense.

L'**encart vert** est une attaque ajoutée via le bouton "Ajouter" en bas des attaques. Ca se présente de la même façon qu'une attaque de l'encart rouge, saut que l'attaque n'est pas auto-calculée, et il faut rentrer un score dans la case. La poubelle sur la droite permet de détruire ce genre d'attaque.

Le symbole du cahier ouvre un peu plus d'option sur une attaque personnalisée, comme vous pouvez le voir dans l'**encart jaune**. Vous pouvez ainsi régler, en plus de ce qui a été dit précédemment, le nom ("A définir", dans l'exemple).

**A savoir : Le système prend en charge le ciblage. C'est à dire que si vous ciblez un token ennemi sur le plateau de jeu lors du jet d'attaque, celui-ci indiquera si l'attaque touche ou non. Si l'attaque touche, le défenseur et le MJ auront un bouton au-dessous du jet pour pouvoir lancer directement le jet de défense rentré dans la fiche.**

### Pouvoirs, Talents et Équipements
![wiki_5](https://github.com/Zakarik/foundry-mm3/assets/8583530/4c6df87c-9c8a-45c3-8515-bad5a90cedd2)

1. La présentation d'un pouvoir standard. Toutes les informations sont visible, et il est possible de les envoyer dans le tchat grâce au bouton avec le symbole du dé. Cela fera aussi, automatiquement, un test d'effet. Dans les Extras et Défauts, lorsqu'il y en a, vous pouvez voir un petit symbole i à côté, qui vous donne accès à la description du modificateur lorsque vous passez votre souris dessus.

1. Il s'agit d'un pouvoir alternatif. Il dispose, en plus des informations standards, d'une liste déroulante ("Pouvoir principal : Choisir" dans l'exemple), qui vous permet de l'associer à un autre pouvoir. Ca ne fonctionnera que si le véritable coût total du pouvoir (moins l'effet alternatif, qui coûte 1) est inférieur ou égal au pouvoir principal que vous choisissez. L'effet que ça aura sur la présentation est simple : Un pouvoir alternatif sera mis directement à la suite de son pouvoir principal. Il n'y a pas de limite en nombre de pouvoir alternatif assigné a un pouvoir principal.

2. Il s'agit d'un pouvoir dynamique. Il peut être alternatif ou non, c'est à dire que vous pouvez choisir un pouvoir principal (toujours via liste déroulante, il s'agit de "Pouvoir principal" dans l'exemple), ce qui en fera un pouvoir alternatif dynamique, avec les mêmes restrictions qu'au-dessus. Si aucun autre pouvoir principal n'est choisi, cela fait du pouvoir, un pouvoir principal et des pouvoirs alternatifs peuvent lui être assignés. La spécificité est qu'il dispose aussi d'une case à droite de "Rang:" qui vous permet de faire varier son rang jusqu'à un coût maximum soit, selon si c'est un pouvoir principal ou non, équivalent à son propre coût ou équivalent au coût de son pouvoir principal.

3. Il s'agit des talents, avec leur description et leur rang.

4. Il s'agit des équipements, avec leur coût. Sur la droite, il y a un décompte des Points d'équipements utilisés qui est fait, avec l'actuel / le maximum disponible.

### Importations

![wiki_6](https://github.com/Zakarik/foundry-mm3/assets/8583530/a5ddd497-e2f0-4a40-9125-788fb54bb617)

Permet de sélectionner un fichier XML exporté depuis Hero Lab pour l'importer sur la fiche. Lisez bien l'avertissement en rouge qui est important.

Les QG et Véhicules liés seront importés, en plus d'apparaître dans les équipements, également sous forme de fiche indépendantes.

Il y a aussi quelques détails importants à noter : 

Les attaques liées aux capacités et qui n'ont pas de compétence de combat seront importées partiellement. Il sera alors nécessaire de régler la défense visée par l'attaque (Parade ou Esquive), ou si le pouvoir ne fait pas de jet d'attaque.

Il sera également nécessaire de sélectionner la défense utilisée pour le jet de défense. Par défaut, ce sera la robustesse qui sera utilisée.

Pour l'importation des véhicules et des QG : Les équipements sont rangés dans les particularités, et les "features" ne peuvent pas être importées, et doivent être ajoutées à la main.

## Véhicule

![vehicule](https://github.com/Zakarik/foundry-mm3/assets/8583530/ff45925f-ceba-452f-8c38-c8c587c8f483)

Le premier onglet est similaire, en plus simple, à celui des personnages, donc je ne vais que m'attarder sur le second onglet.

1. Le coût total du véhicule, calculé automatiquement (et dont les détails sont accessibles par un clique dessus).

2. Les caractéristiques du véhicule. Seul la colonne "Rang" sert à calculer le coût, le divers est là pour les différents bonus et la base est auto-calculée selon la taille.

3. L'endroit pour indiquer le coût de l'effet du mouvement de base.

4. La taille du véhicule, qui détermine la base des caractéristiques. Il s'agit d'une liste déroulante

5. Les particularités du véhicule, avec leur coût a rentrer en haut à gauche.

6. Si le véhicule dispose de pouvoirs. Fonctionne de la même façon que pour les personnages.

## QG

![qg](https://github.com/Zakarik/foundry-mm3/assets/8583530/82f99eed-7466-4e32-a36c-1a1fdb9da55e)

Très similaire au véhicule, à l'exception du fait qu'il n'y a que la taille (toujours une liste déroulante), la robustesse et les particularités.

Le coût est également automatiquement calculé.

## Pouvoirs

![pouvoirsstandard](https://github.com/Zakarik/foundry-mm3/assets/8583530/3be5eeb7-fde0-41bd-866e-fff9a676de6b)

1. Nom

2. Type. Il s'agit d'une liste déroulante.

3. S'il s'agit d'un pouvoir standard, alternatif ou dynamique.

4. Les descripteurs. Il est possible d'en ajouter en cliquant sur le bouton "Ajouter".

5. La description RP.

6. Les détails techniques.

7. L'image.

8. Les actions, la portée et la durée. Il s'agit à chaque fois de listes déroulantes.

9. Le coût du pouvoir. Les cases modifiables sont le Rang, la Base du PP/Rang et le Divers. Si le PP/Rang descend à 0 ou au-dessous, il devient automatiquement 1:2, 1:3, 1:4, etc. C'est à dire que, si on regarde l'exemple, 2 points de rang coûteront 1PP (voir le manuel pour le détail des règles)

10. Les Extras et Défauts (ajoutable avec le + en haut à droite de chaque encart). Il y a leur coût et deux boutons : **Fixe**, c'est un coût fixe qui s'ajoute au coût du pouvoir (ou diminue le coût du pouvoir pour les Défauts). **Par Rang**, c'est un coût qui augmente le coût Par Rang du pouvoir (ou le diminue pour les défauts). Les deux boutons peuvent être sélectionnés en même temps pour un coût **Fixe Par Rang**, cela signifie que l'Extras/le Défaut a des rangs, et qu'ils s'ajoutent en coût fixe au pouvoir. (Voir le manuel pour les détails de fonctionnement).

### Alternatif

![pouvoiralternatif](https://github.com/Zakarik/foundry-mm3/assets/8583530/491ec108-febc-4304-96e2-f92ff69ed3cc)

Un pouvoir alternatif est quasiment identique à un pouvoir standard, sauf l'encart Coût.

Vous pourrez voir un "Coût total théorique" et un "Coût total final". Le coût total théorique correspond au coût du pouvoir (intégrant le coût de l'effet alternatif, a savoir "1"), tandis que le coût total final sera de 1, car un pouvoir alternatif a toujours a un coût de "1".

### Dynamique

![pouvoirdynamique](https://github.com/Zakarik/foundry-mm3/assets/8583530/15725b13-a377-4c24-bae8-3e01711ec656)

Un pouvoir dynamique est, là encore, quasiment identique a un pouvoir standard, sauf l'encart Coût.

Vous pourrez voir un "Coût total (principal)" et un "Coût total (secondaire)". Le coût total principal correspond au coût du pouvoir s'il est un pouvoir principal, donc de base il a un modificateur de 1, correspondant donc a un pouvoir dynamique simple.

Le coût total secondaire correspond au coût du pouvoir s'il est un pouvoir alternatif d'un éventail, à savoir "2", car il s'agit alors d'un pouvoir alternatif dynamique.
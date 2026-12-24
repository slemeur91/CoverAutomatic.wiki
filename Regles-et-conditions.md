# Règles et conditions

## À quoi ça sert

Une règle dit : « **quand** ces conditions sont remplies, **ces volets** vont à **cette position** ».
Toute l'automatisation tient dans la liste des règles et dans leur ordre.

## Comment ça marche

Pour chaque volet au statut Auto ou Aération, le moteur parcourt les règles et ne garde que celles qui :

1. sont **activées** (interrupteur de la ligne) ;
2. **visent ce volet** : le volet est coché, ou sa façade est cochée, ou la règle n'a aucune cible et s'adresse alors
   à tous les volets ;
3. appartiennent au **scénario actif** et n'y sont pas désactivées ;
4. ont leurs **conditions remplies**.

Parmi celles qui restent, **la plus haute dans la liste gagne**. Le volet prend sa position cible, sauf si la règle
est en **Ne rien faire** : le volet reste alors où il est et les règles placées en dessous sont ignorées. Si aucune
règle n'est remplie, le volet ne reçoit aucun ordre et reste où il est.

Trois points à retenir :

- Une règle **sans condition mais avec une cible** est toujours remplie. Placée tout en bas, elle sert de position par
  défaut, par exemple « Fermer tout ».
- Une règle **sans condition et sans cible** est considérée comme incomplète et ne s'applique jamais.
- Une condition dont le capteur est **indisponible** n'est pas remplie, même inversée avec NON. Le moteur préfère ne
  rien faire que d'agir sur une valeur inconnue.

## La liste des règles

![Liste des règles avec filtres, priorité et conditions résumées](images/regles-liste.png)

| Élément | Rôle |
|---------|------|
| Filtres scénario, façade, volet | Réduisent la liste. L'ordre ne peut être modifié qu'une fois les filtres effacés |
| Poignée et flèches ▲▼ | Changent la priorité. La règle la plus forte est en haut de la liste |
| Pastille à gauche du nom | Verte quand la règle commande au moins un volet en ce moment |
| Pastilles grises après le nom | Scénarios de la règle (« Tous les scénarios » si elle les a tous). Un scénario barré : la règle y est désactivée depuis l'onglet Scénarios. En orange : aucun scénario |
| Badge **Sécurité** | Voir [Règle de sécurité](Regle-de-securite) |
| Position cible, ou ✋ Ne rien faire | Ce que fait la règle quand elle gagne |
| Interrupteur | Active ou désactive la règle dans tous les scénarios |
| Dupliquer | Crée une copie juste en dessous, pratique comme point de départ |
| Croix | Supprime la règle, après confirmation |

Un clic sur une règle ouvre son éditeur sous la ligne. Chaque intitulé est à gauche de son champ ; l'icône ⓘ à côté
d'un intitulé affiche son aide sur toute la largeur, sous la ligne.

En bas de l'éditeur, **Enregistrer** applique les modifications et **Annuler** les abandonne, après confirmation : la
règle revient à sa dernière version enregistrée et l'éditeur reste ouvert. Les deux boutons sont grisés tant que rien
n'a changé. Changer d'onglet ou ouvrir une autre règle demande aussi confirmation s'il reste des modifications.

## Réglages d'une règle

![Nom, position, façades et volets d'une règle](images/regle-cibles.png)

| Réglage | Effet |
|---------|-------|
| Nom | Nom affiché dans la liste, le journal et les entités |
| Scénarios | Scénarios dans lesquels la règle existe. Tous sont cochés par défaut. Voir [Scénarios](Scenarios) |
| Règle de sécurité | Voir [Règle de sécurité](Regle-de-securite) |
| Façades | La règle vise tous les volets de ces façades |
| Volets | La règle vise ces volets en particulier. Façades et volets s'additionnent : les volets d'une façade choisie apparaissent grisés, déjà inclus. Pour ne viser qu'un volet, ne choisissez pas sa façade. Tout vide : tous les volets, à condition que la règle ait une condition |
| Action › Position cible | De 0 (fermé) à 100 (entièrement ouvert) |
| Action › Inclinaison | Angle des lames, de 0 à 100. Affiché seulement si un volet de la règle sait incliner ses lames (ou si une valeur est déjà saisie). Vide : les lames ne sont pas commandées |
| Action › Ne rien faire | Cochée : quand la règle gagne, le volet n'est pas commandé et les règles de priorité inférieure, ombrage compris, sont ignorées. Un mouvement manuel ne met pas le volet en pause (il n'y a pas de position à protéger) : la règle suivante reprend la main dès que celle-ci n'est plus remplie. Les champs position et inclinaison sont vidés et grisés ; décochée, les valeurs d'avant reviennent. Une règle « Ne rien faire » ne peut pas être une règle de sécurité |

### Ne rien faire : exemple

« Pas d'ombrage quand on reçoit » : condition « Terrasse occupée est Activé », volets de la pergola, **Ne rien faire**,
placée au-dessus des règles d'ombrage. Tant que la terrasse est occupée, les stores restent où vous les avez mis, et
vous pouvez les régler à la main sans les mettre en pause ; dès que la terrasse se libère, l'ombrage reprend.

## Les conditions

![Conditions d'une règle : opérateur, condition dépliée, ajout de condition et de groupe](images/regle-conditions.png)

| Élément | Rôle |
|---------|------|
| Opérateur des conditions | **ET** : toutes doivent être remplies. **OU** : une seule suffit |
| NON | Inverse la condition |
| Depuis au moins (min) | La condition ne compte qu'après être restée remplie sans interruption pendant cette durée (voir ci-dessous) |
| remplie / non remplie | État de la condition à l'instant, avec la valeur lue. « dépend du contexte » : la réponse change d'un volet à l'autre (soleil sur la façade, température de la pièce, occupation) |
| Flèches ▲▼ | Changent l'ordre d'affichage ; l'ordre n'a pas d'effet sur le résultat |
| Ajouter une condition | Menu des conditions, classées par thème |
| Ajouter un groupe | Crée un second bloc de conditions avec son propre opérateur |

### Barres de temps

Quand une règle a une condition d'heure ou de soleil (plage horaire, aube, lever, coucher, crépuscule, soleil sur la
façade), l'éditeur affiche la journée en barres :

| Barre | Sens |
|-------|------|
| Bleue | La condition est remplie à ces heures (pâle : pour une partie des volets seulement) |
| Verte | La règle s'applique (pâle : cela dépend aussi des volets, de la température de la pièce ou des autres conditions) |
| Trait rouge | Maintenant |

Les barres suivent vos modifications avant l'enregistrement. Les heures du soleil sont celles du jour. Pour une façade
éclairée en deux fois dans la journée, seule la première période est dessinée. Les barres ne disent pas quelle règle
gagne : entre deux règles remplies en même temps, c'est la priorité qui décide.

### Durée de stabilité

Le champ **Depuis au moins (min)** évite qu'une règle réagisse à un changement bref : un nuage, une porte ouverte un
instant, une température qui oscille autour du seuil.

- La condition ne compte qu'une fois remplie **sans interruption** pendant la durée indiquée. Elle cesse de compter
  dès qu'elle n'est plus remplie. C'est le même fonctionnement que l'option `for:` des
  [conditions Home Assistant](#entités).
- Avec **NON**, la durée porte sur le résultat inversé : « NON Pièce occupée » avec 10 min veut dire « pièce libre
  depuis 10 min ».
- **0** (par défaut) : la condition compte tout de suite.
- Les conditions d'horaire, de jour de la semaine et de jour ouvré n'ont pas ce champ.
- La durée repart de zéro après un redémarrage, une modification de la condition, ou quand la règle n'a pas été
  évaluée pendant quelques minutes (hors du scénario actif, désactivée). Elle est vérifiée à chaque cycle
  de calcul (toutes les 10 secondes) et à chaque changement d'un capteur.

### Groupes

Chaque groupe a son opérateur, et un opérateur général relie les groupes entre eux. Cela permet d'écrire
`(A OU B) ET (C OU D)` ou `(A ET B) OU (C ET D)`. Un groupe vide est ignoré.

### Soleil

| Condition | Remplie quand | Paramètres |
|-----------|---------------|------------|
| Soleil sur la façade | Le soleil est dans le secteur de la façade du volet, en tenant compte de la température de la pièce si un capteur intérieur existe. Voir [Soleil et températures](Soleil-et-temperatures) | Aucun |
| Élévation solaire supérieure à | Le soleil est plus haut que la valeur | Élévation en degrés (10 par défaut) |
| Élévation solaire inférieure à | Le soleil est plus bas que la valeur | Élévation en degrés (60 par défaut) |

### Température

| Condition | Remplie quand | Paramètres |
|-----------|---------------|------------|
| Température extérieure supérieure à / inférieure à | Le capteur extérieur des Paramètres dépasse le seuil, avec l'hystérésis extérieure | Température en °C |
| Température de la pièce | La pièce du volet est dans l'état choisi, selon les consignes du profil du scénario actif. Jamais remplie pour un scénario sans profil | Trop froide, Tempérée (entre les consignes) ou Trop chaude |
| Air extérieur comparé à la pièce | L'air dehors est plus frais, ou plus chaud, que la pièce d'au moins l'écart indiqué | Sens et écart minimum en °C |

L'hystérésis extérieure place le seuil saisi au milieu d'une zone neutre : avec un seuil de 28 °C et une hystérésis
de 0,5 °C, « supérieure à » devient vraie au-dessus de 28,5 °C et ne redevient fausse qu'en dessous de 27,5 °C.

### Présence

| Condition | Remplie quand | Paramètres |
|-----------|---------------|------------|
| Pièce occupée | Le capteur d'occupation du volet est dans un des états « pièce occupée » | Aucun ; le capteur se choisit dans la fiche du volet, section Pièce |

![Section Pièce de la fiche d'un volet : consignes des profils A et B, et occupation](images/volet-piece.png)

| Réglage de la fiche | Effet |
|---------------------|-------|
| Capteur d'occupation | N'importe quelle entité : détecteur de présence, `input_select`, personne… |
| États = pièce occupée | Cliquez sur les états qui veulent dire « occupée ». Sans choix, les états reconnus sont `on`, `home`, `Présent`, `occupied`, `detected` |

Avec NON, la condition permet par exemple de n'ouvrir un volet que si la chambre est libre.

### Horaires

| Condition | Remplie | Paramètres |
|-----------|---------|------------|
| Heure comprise entre | Entre les deux heures ; la plage peut passer minuit | Heure de début, heure de fin |
| Après / avant l'aube | L'aube est le début du crépuscule civil, soleil à 6° sous l'horizon, avant le lever | Décalage en minutes |
| Après / avant le lever du soleil | | Décalage en minutes |
| Après / avant le coucher du soleil | | Décalage en minutes |
| Après / avant le crépuscule | Le crépuscule est la fin du crépuscule civil, après le coucher | Décalage en minutes |
| Jour de la semaine | Le jour courant est coché | Jours |
| Capteur jour ouvré | Le capteur jour ouvré des Paramètres est dans l'état choisi | Jour ouvré ou non ouvré |

Un décalage négatif avance l'événement : « Avant le coucher du soleil » avec `-60` s'arrête une heure avant le
coucher. L'aide sous chaque condition rappelle la plage exacte couverte et sa condition complémentaire.

### Météo

| Condition | Remplie quand | Paramètres |
|-----------|---------------|------------|
| La météo est | L'entité météo des Paramètres est dans un des états cochés | Un ou plusieurs états : ensoleillé, nuageux, pluvieux, orage… |

### Entités

Ces conditions sont évaluées par Home Assistant lui-même, au même format que la section `condition:` d'une
automatisation. Les règles réagissent aussitôt aux changements des entités qu'elles surveillent.

| Condition | Usage |
|-----------|-------|
| État d'une entité | Formulaire : entité, attribut éventuel, *est* ou *n'est pas*, un ou plusieurs états, durée minimale |
| Valeur numérique d'une entité | Formulaire : entité, attribut éventuel, *au-dessus de*, *en dessous de* ou *entre* |
| Condition Home Assistant (YAML) | N'importe quelle condition d'automatisation : modèle, zone, appareil, `and` / `or` / `not` imbriqués |

Chaque condition bascule entre **Formulaire** et **YAML**. Elle est vérifiée pendant la saisie : « Condition valide »
apparaît en vert, et une condition invalide est conservée mais n'est jamais remplie.

Une condition d'état qui teste une valeur que l'entité ne peut pas prendre est signalée par un ⚠ : sur la règle dans la
liste, sous la condition dans l'éditeur, et dans les **Réparations** de Home Assistant tant que la règle est active.
C'est le cas d'une option d'`input_select` renommée, ou d'une intégration qui a traduit ses états. Seules les entités
qui publient leurs états possibles (capteurs à liste de valeurs, `input_select`, `select`) sont vérifiées, et
`unavailable` / `unknown` sont toujours acceptés. Rien n'est bloqué : la règle s'enregistre et fonctionne comme
configurée. Le réglage [Signaler les états absents des valeurs possibles](Parametres#journal-et-mises-à-jour) désactive
cet avertissement.

> **Météo-France :** depuis Home Assistant 2026.12, l'état du capteur d'alerte vaut `green`, `yellow`, `orange` ou
> `red` (au lieu de `Vert`, `Jaune`, `Orange`, `Rouge`). CoverAutomatic convertit une fois les conditions qui testaient
> l'ancien état et l'inscrit dans le [Journal](Journal). Les attributs par risque (« Vent violent », « Orages »…)
> restent en français et ne sont pas modifiés.

```yaml
condition: state
entity_id: person.moi
state: not_home
for: "00:15:00"
```

## Exemple

Occulter la façade sud quand il fait chaud dehors, sans gêner l'ouverture du matin.

| Ordre | Règle | Cible | Conditions | Position |
|-------|-------|-------|------------|----------|
| 1 | Protection chaleur Sud | Façade Sud | Soleil sur la façade **ET** Température extérieure supérieure à 28 | 30 |
| 2 | Ouvrir le jour | Tous les volets | Après le lever du soleil **ET** Avant le coucher du soleil | 100 |
| 3 | Fermer tout | Tous les volets cochés | Aucune | 0 |

À 15 h en juillet, les volets sud remplissent les règles n° 1, n° 2 et n° 3 : n° 1 gagne, ils descendent à 30 %. Les volets
nord ne remplissent que n° 2 et n° 3 : ils restent ouverts. Le soir, n° 2 n'est plus remplie, n° 3 ferme tout.

## Voir aussi

- [Règle de sécurité](Regle-de-securite)
- [Scénarios](Scenarios)
- [Journal](Journal) pour vérifier quelle règle a agi

# Règle de sécurité

## À quoi ça sert

Certaines situations doivent passer avant le confort : ouvrir tous les volets quand un détecteur de fumée se
déclenche, fermer le store avant la grêle. Une **règle de sécurité** est une règle ordinaire qui garde la main là où
les autres s'arrêtent.

## Comment ça marche

Une règle ordinaire n'agit que sur un volet au statut Auto ou Aération. Une règle de sécurité agit aussi quand le volet
est :

| Situation | Règle ordinaire | Règle de sécurité |
|-----------|-----------------|-------------------|
| En pause après une commande manuelle | Ignorée | **Agit** |
| En mode Manuel (automatisation du volet coupée) | Ignorée | **Agit** |
| En protection vent | Ignorée | **Agit** |
| Interrupteur général « Automatisation » coupé | Ignorée | **Agit** |
| Verrouillé (fenêtre ouverte) | Ignorée | Ignorée |

Ce qu'il faut savoir :

- Elle **ne passe jamais outre une fenêtre ouverte**. Le verrouillage reste la protection la plus forte.
- La case ne change **pas la priorité**. Entre plusieurs règles remplies, c'est toujours la plus haute dans la liste
  qui gagne : placez vos règles de sécurité en haut.
- Tant qu'elle commande un volet, un mouvement manuel ne met pas ce volet en pause : au cycle suivant, la règle
  remet sa position.
- Elle s'applique sans attendre l'écart minimal de position.
- La prise en main et sa fin sont écrites dans le [Journal](Journal) : « Règle de sécurité *nom* prend la main » puis
  « terminée ».

## Réglage

![Éditeur d'une règle : scénarios et interrupteur Règle de sécurité](images/regle-securite.png)

| Réglage | Effet |
|---------|-------|
| Règle de sécurité | Activé : la règle agit dans les situations du tableau ci-dessus. Un badge rouge **Sécurité** apparaît dans la liste, dans les scénarios et sur la carte. L'interrupteur est tout à droite de la ligne Scénarios |
| Réarmement manuel | Affiché seulement sur une règle de sécurité, juste à gauche de l'interrupteur. Coché : une fois déclenchée, la règle garde les volets bloqués jusqu'à un réarmement (voir ci-dessous). Le badge devient « Sécurité · réarmement manuel » |
| Scénarios | Laissez tous les scénarios cochés : une règle de sécurité absente du scénario actif n'agit pas |

Tout le reste se règle comme pour une règle ordinaire : voir [Règles et conditions](Regles-et-conditions).

## Exemple

Ouvrir toutes les issues en cas de fumée.

1. Onglet **Règles** › **Ajouter une règle**, nom « Alarme Incendie ».
2. Activez **Règle de sécurité** et laissez tous les scénarios cochés.
3. Position cible `100`. Cochez les volets des pièces à dégager.
4. Opérateur **OU**, puis une condition « État d'une entité » par détecteur de fumée, état *Activé*.
5. Enregistrez, puis remontez la règle en `#1`.

Si un détecteur se déclenche alors que le volet du salon est en pause depuis dix minutes, le volet s'ouvre quand même.
Quand l'alarme cesse, le volet retrouve le statut qu'il avait, sauf avec le réarmement manuel.

## Réarmement manuel

Avec une alarme incendie, il vaut mieux que les volets **restent ouverts** une fois l'alarme retombée, jusqu'à ce que
quelqu'un ait vérifié la maison. Cochez **Réarmement manuel** sur la règle de sécurité :

1. L'alarme se déclenche : la règle prend la main, le volet passe au statut **Sécurité** (badge rouge).
2. L'alarme cesse : le volet **reste** à la position de la règle. Aucune autre règle ne le bouge, un mouvement manuel
   ne crée pas de pause : la règle remet sa position.
3. Une fenêtre ouverte et une règle de sécurité placée plus haut gardent la main, comme d'habitude.
4. Le blocage survit à un redémarrage de Home Assistant. Pendant le démarrage, un nouveau blocage n'est pas
   créé (états des capteurs pas encore stables).
5. **Réarmer** rend le volet à l'automatisation : statut Auto (Manuel si son automatisation est coupée), et sa règle
   normale s'applique tout de suite. Le réarmement est **refusé tant que l'alarme est active** : le bouton est grisé.
6. Le blocage est levé tout seul si la règle est supprimée, désactivée, perd l'option, ou ne vise plus ce volet.

Où réarmer :

| Où | Comment |
|----|---------|
| Onglet Volets | Bouton **Réarmer** à côté du badge Sécurité ; **Tout réarmer (n)** à droite au-dessus de la liste des volets |
| Carte du tableau de bord | Pastille « n à réarmer », bouton **Tout réarmer** et bouton **Réarmer** par volet |
| Home Assistant | Service `cover_automatic.rearm` (tous les volets, ou ceux choisis) ou bouton **Tout réarmer** |

Le capteur binaire **Sécurité à réarmer** s'allume tant qu'un volet attend : idéal pour une notification. Chaque
blocage, réarmement ou refus est écrit dans le [Journal](Journal).

## À réserver aux urgences

Une règle de sécurité défait volontairement vos choix manuels. Utilisée pour une simple règle de confort, elle rend
les volets impossibles à commander à la main. Gardez-la pour l'incendie, les alertes météo, un store fragile.

## Voir aussi

- [Fenêtres : verrouillage et aération](Fenetres)
- [Protection vent](Protection-vent)
- [Pause et commande manuelle](Pause-et-commande-manuelle)

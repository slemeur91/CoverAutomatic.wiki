# Carte et entités

## À quoi ça sert

Le panneau sert à configurer. Au quotidien, on veut voir l'état des volets sur son tableau de bord, et pouvoir
utiliser CoverAutomatic dans ses propres automatisations. C'est le rôle de la **carte** et des **entités**.

## Comment ça marche

- Pour chaque volet, chaque façade et pour l'ensemble, CoverAutomatic crée un **appareil** Home Assistant avec ses
  entités. Ils apparaissent et disparaissent tout seuls quand vous ajoutez ou retirez un volet ou une façade, sans
  redémarrage.
- La **carte** lit ces entités : elle n'a rien à configurer pour fonctionner et suit la langue de Home Assistant.
- CoverAutomatic ne crée **pas** d'entité `cover` : vos volets d'origine restent les seuls.

## La carte

![Carte CoverAutomatic sur un tableau de bord](images/carte.png)

La carte `custom:cover-automatic-card` est chargée avec l'intégration et proposée dans le sélecteur de cartes, avec
un éditeur visuel.

| Zone | Contenu |
|------|---------|
| Partie globale | Scénario actif (liste déroulante), interrupteur général, vent, nombre de volets en pause, en manuel, verrouillés, bouton **Tout reprendre** |
| Une ligne par volet | Nom (celui choisi dans la [fiche du volet](Volets-et-facades#nom-du-volet)), règle active, température de la pièce, position, statut, boutons de commande, interrupteur d'automatisation du volet |
| Bouton de reprise | Affiché à côté du temps de pause restant d'un volet en pause ; termine sa pause |
| Boutons ↑ ■ ↓ | Ouvrir, arrêter, fermer le volet (voir ci-dessous) |
| Icône bouclier | La règle qui commande le volet est une [règle de sécurité](Regle-de-securite) |
| Réarmement | Statut **Sécurité** avec un bouton **Réarmer** sur chaque volet bloqué par une règle à [réarmement manuel](Regle-de-securite#réarmement-manuel) ; pastille « n à réarmer » et bouton **Tout réarmer** dans la partie globale |

### Options de la carte

| Option | Libellé dans l'éditeur | Effet | Par défaut |
|--------|------------------------|-------|-----------|
| `title` | Titre | Titre affiché en haut de la carte | Aucun |
| `covers` | Volets (vide = tous) | Liste des volets à afficher | Tous |
| `show_header` | Afficher la partie globale | Scénario, automatisation, statuts | `true` |
| `show_rule` | Afficher la règle active | Nom de la règle sous le nom du volet | `true` |
| `show_temp` | Afficher la température de la pièce | Avec les couleurs choisies dans les Paramètres | `true` |
| `show_auto` | Afficher l'interrupteur d'automatisation et le bouton de reprise | | `true` |
| `show_commands` | Afficher les boutons Ouvrir / Arrêter / Fermer | | `true` |

### Boutons de commande

- Ils commandent l'entité `cover` elle-même (ouvrir, arrêter, fermer), comme la tuile de Home Assistant. Pour un
  volet inversé, ↑ ouvre l'appareil, même si la position affichée par CoverAutomatic va vers 0 %.
- ↑ est grisé quand le volet est déjà ouvert ou en train de s'ouvrir, ↓ quand il est déjà fermé ou en train de se
  fermer. Tous sont grisés si le volet est indisponible. Seules les commandes que le volet sait exécuter sont affichées.
- Pour un volet avec l'option **Toujours envoyer la commande**, le bouton déjà demandé est grisé mais reste cliquable.
- Comme toute commande manuelle, ils mettent le volet en pause. Voir
  [Pause et commande manuelle](Pause-et-commande-manuelle).

```yaml
type: custom:cover-automatic-card
title: Volets du rez-de-chaussée
covers:
  - cover.volet_du_salon
  - cover.volet_de_la_cuisine
show_header: false
```

## Les entités

### Par volet – appareil « CoverAutomatic *nom du volet* »

| Entité | Valeur |
|--------|--------|
| `switch` Automatisation | Active ou coupe l'automatisation du volet. Coupée, le statut devient Manuel |
| `sensor` Statut | Automatique, En pause, Manuel, Verrouillé, Aération, Protection vent ou Sécurité (bloqué jusqu'au réarmement ; attributs `safety_latched`, `rearm_blocked`) |
| `sensor` Règle active | Nom de la règle qui commande le volet. Attributs `pending_rule` et `pending_target_position` : règle et position qu'il suivrait de retour en Auto, quand il est en manuel, en pause, verrouillé ou en protection vent |
| `sensor` Position cible | Position demandée par la règle active, en % |
| `sensor` Position (échelle des règles) | Position actuelle avec 0 = fermé, y compris pour un volet inversé |
| `sensor` Mode confort | Trop froide, Tempérée ou Trop chaude, selon la température de la pièce et les consignes du profil actif ; inconnu pour un scénario sans profil |
| `sensor` Fin de pause | Heure de fin de la pause en cours. Avec « Au premier des deux », c'est l'heure limite ; vide pour une pause sans limite de durée |

Le capteur **Statut** porte en attributs la règle (`rule_name`, `rule_id`), la position cible (`target_position`) et
d'autres informations utiles à la carte. La règle est vide quand le volet est en pause, en manuel, verrouillé ou en
protection vent, sauf si une règle de sécurité le commande.

### Par façade – appareil « CoverAutomatic Façade *nom* »

| Entité | Valeur |
|--------|--------|
| `sensor` Soleil sur la façade | Oui ou Non |
| `sensor` Heure d'arrivée du soleil | Heure à laquelle le soleil atteint la façade aujourd'hui |
| `sensor` Heure de départ du soleil | Heure à laquelle il la quitte |

Les heures sont calculées sur la vraie course du soleil à votre position, avec les azimuts et l'élévation minimale de
la façade. Elles sont vides les jours où le soleil n'atteint pas la façade.

### Globales – appareil « CoverAutomatic »

| Entité | Valeur |
|--------|--------|
| `switch` CoverAutomatic | Interrupteur général. Coupé, les protections fenêtre, la protection vent et les règles de sécurité restent actives |
| `select` Scénario | Scénario actif ; le changer change de scénario |
| `number` Consigne froide A / B | Consigne froide de chaque profil, modifiable depuis Home Assistant. Doit rester inférieure à la consigne chaude |
| `number` Consigne chaude A / B | Consigne chaude de chaque profil |
| `number` Hystérésis des consignes A / B | Hystérésis de chaque profil (0,1 à 5 °C) |
| `binary_sensor` Protection vent | Activé pendant la protection ; vitesse, seuil et hystérésis en attributs |
| `binary_sensor` Sécurité à réarmer | Activé tant qu'un volet attend un [réarmement](Regle-de-securite#réarmement-manuel) ; nombre et noms des volets en attributs |
| `button` Tout réarmer | Réarme tous les volets bloqués (refusé pour ceux dont la règle est encore remplie) |
| `sensor` Volets en pause | Nombre de volets en pause, leurs noms en attribut |
| `sensor` Volets en manuel | Nombre de volets dont l'automatisation est coupée |
| `sensor` Volets verrouillés | Nombre de volets verrouillés par une fenêtre ouverte |

## Les services

| Service | Effet | Page |
|---------|-------|------|
| `cover_automatic.pause` / `resume` | Met en pause ou reprend un volet | [Pause et commande manuelle](Pause-et-commande-manuelle) |
| `cover_automatic.pause_all` / `resume_all` | Même chose pour tous les volets | [Pause et commande manuelle](Pause-et-commande-manuelle) |
| `cover_automatic.rearm` | Réarme les volets bloqués par une règle de sécurité (tous, ou ceux de `entity_id`) | [Règle de sécurité](Regle-de-securite#réarmement-manuel) |
| `cover_automatic.resend` | Renvoie la position de la règle, même si le volet semble en place (volets de `entity_id`, ou tous ceux avec l'option « Toujours envoyer la commande ») | [Pause et commande manuelle](Pause-et-commande-manuelle) |
| `cover_automatic.set_scenario` | Choisit le scénario actif | [Scénarios](Scenarios) |
| `cover_automatic.export_config` / `import_config` | Sauvegarde et restauration en YAML | [Sauvegarde](Sauvegarde) |

## Exemple

Être prévenu quand un volet reste verrouillé à la tombée de la nuit, signe d'une fenêtre oubliée :

```yaml
triggers:
  - trigger: sun
    event: sunset
conditions:
  - condition: numeric_state
    entity_id: sensor.coverautomatic_volets_verrouilles
    above: 0
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      message: >
        Fenêtre ouverte : {{ state_attr('sensor.coverautomatic_volets_verrouilles', 'covers') | join(', ') }}
```

Les identifiants exacts de vos entités sont visibles dans **Paramètres › Appareils et services › CoverAutomatic** de
Home Assistant.

## Voir aussi

- [Scénarios](Scenarios)
- [Journal](Journal)

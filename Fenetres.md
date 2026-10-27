# Fenêtres : verrouillage et aération

## À quoi ça sert

- **Verrouillage** : une fenêtre ou une porte-fenêtre ouverte est peut-être une issue, ou quelqu'un est sur la
  terrasse. Le volet ne doit pas se fermer dessus.
- **Aération** : une fenêtre basculée en oscillo-battant doit garder un passage d'air ; le volet ne descend pas plus
  bas qu'une position minimale.

## Comment ça marche

### Fenêtre ouverte → statut Verrouillé

1. Le capteur de fenêtre ouverte passe à l'état ouvert (`on`, `open`).
2. Le volet prend le statut **Verrouillé**. S'il est plus bas que la position de verrouillage, il **monte** jusqu'à
   elle. S'il est déjà plus haut, il ne bouge pas : le verrouillage ne ferme jamais un volet.
3. Tant que la fenêtre est ouverte, **aucune règle ne le commande**, pas même une [règle de sécurité](Regle-de-securite).
   Une pause en cours est annulée.
4. À la fermeture de la fenêtre, le volet repasse en Auto et rejoint tout de suite la position de sa règle, sans
   attendre le délai minimal entre deux mouvements.

Le verrouillage passe avant tout, y compris la [protection vent](Protection-vent).

### Fenêtre basculée → statut Aération

1. Le capteur de fenêtre basculée passe à l'état ouvert.
2. Le volet prend le statut **Aération**. S'il est plus bas que la position d'aération, il monte jusqu'à elle.
3. Les règles **continuent de s'appliquer**, avec un plancher : une règle qui demande 0 % obtient la position
   d'aération. Une règle qui demande plus haut est suivie normalement.
4. À la fermeture, le volet repasse en Auto et rejoint la position de sa règle.

Si les deux capteurs sont ouverts, le verrouillage l'emporte. Un volet en pause reste en pause quand la fenêtre
bascule ; il est seulement remonté à la position d'aération s'il était plus bas. Pendant une protection vent,
l'aération est ignorée.

### Capteur indisponible

Un capteur `unavailable` ou `unknown` n'est pas considéré comme fermé :

- un volet Verrouillé ou en Aération **garde son statut** jusqu'au retour du capteur ;
- un mouvement qui fermerait davantage le volet est **retenu** tant que l'état de la fenêtre est inconnu ;
- un capteur supprimé de Home Assistant est ignoré, après le délai de démarrage.

Au retour du capteur, son état est comparé au dernier état connu avant la coupure. S'il est identique
(reconnexion Zigbee par exemple), rien ne se passe et une pause en cours continue. Si la fenêtre a été ouverte ou
fermée pendant la coupure, le changement est pris en compte tout de suite.

Chaque cas est écrit dans le [Journal](Journal).

## Réglages

Les capteurs se choisissent volet par volet, dans la section **Fenêtre** de la fiche.

![Section Fenêtre de la fiche d'un volet](images/volet-fenetre.png)

| Réglage | Effet | Vide |
|---------|-------|------|
| Capteur de fenêtre ouverte | Capteur d'ouverture qui déclenche le verrouillage | Pas de verrouillage |
| Garder la position actuelle à l'ouverture de la fenêtre | Activé : le volet reste exactement où il est, verrouillé, sans aucune commande. Désactivé : il monte à la position de verrouillage s'il est plus bas | |
| Position de verrouillage | Position minimale quand la fenêtre est ouverte | Valeur des Paramètres (100) |
| Inclinaison de verrouillage | Angle des lames envoyé avec la position, pour les volets à lames | Valeur des Paramètres |
| Capteur de fenêtre basculée | Capteur d'oscillo-battant qui déclenche l'aération | Pas d'aération |
| Position d'aération | Position minimale quand la fenêtre est basculée | Valeur des Paramètres (30) |
| Inclinaison d'aération | Angle des lames envoyé quand le volet est remonté | Valeur des Paramètres |

Les valeurs par défaut communes à tous les volets sont dans **Paramètres › Automatisation › Positions de fenêtre**.

![Positions de fenêtre par défaut dans les Paramètres](images/parametres-automatisation-fenetre.png)

| Réglage | Par défaut | Plage |
|---------|-----------|-------|
| Position de verrouillage par défaut | 100 | 0 à 100 |
| Position d'aération par défaut | 30 | 0 à 100 |
| Inclinaison de verrouillage par défaut | vide : lames non commandées | 0 à 100 |
| Inclinaison d'aération par défaut | vide : lames non commandées | 0 à 100 |

## Exemple

Une porte-fenêtre de salon avec un contact d'ouverture et un contact d'oscillo-battant, volet fermé le soir par la
règle « Fermer la nuit ».

| Heure | Événement | Statut | Position |
|-------|-----------|--------|----------|
| 21:00 | « Fermer la nuit » s'applique | Auto | 0 % |
| 21:30 | La fenêtre est basculée | Aération | monte à 30 % |
| 22:00 | La fenêtre est refermée | Auto | redescend à 0 % |
| 22:15 | La porte-fenêtre est ouverte en grand | Verrouillé | monte à 100 % |
| 22:20 | La porte-fenêtre est refermée | Auto | redescend à 0 % |

Si vous préférez que le volet ne remonte pas en grand le soir quand vous ouvrez la porte-fenêtre déjà dégagée,
activez « Garder la position actuelle » : le volet reste où il est et n'est simplement plus commandé.

## Voir aussi

- [Règle de sécurité](Regle-de-securite)
- [Protection vent](Protection-vent)
- [Dépannage](Depannage#un-volet-reste-verrouillé-ou-en-aération)

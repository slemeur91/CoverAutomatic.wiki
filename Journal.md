# Journal

## À quoi ça sert

Répondre à la question « **pourquoi ce volet a-t-il bougé ?** », ou « pourquoi n'a-t-il pas bougé ? ». Le journal
garde la trace de chaque décision de CoverAutomatic.

## Comment ça marche

- Chaque mouvement commandé, changement de statut, changement de règle, événement de vent et changement de scénario
  est enregistré avec son heure.
- Les entrées sont conservées **3 jours**, puis effacées automatiquement.
- Le journal du panneau est indépendant du journal de bord de Home Assistant. L'option « Écrire dans le journal de
  bord » y recopie les événements principaux : voir [Paramètres › Automatisation](Parametres#journal-et-mises-à-jour).

## L'onglet Journal

![Onglet Journal : filtres par type et par volet, liste des événements](images/journal.png)

| Élément | Rôle |
|---------|------|
| Tout, Position, Statut, Règle, Vent, Scénario | Filtre par type d'événement |
| Volet | Filtre sur un volet. Les événements globaux (vent, scénario) restent affichés |
| Vider le journal | Efface les entrées, après confirmation |
| Heure, Événement, Volet, Détails | Les entrées, la plus récente en haut |

Le bouton **Voir le journal de ce volet**, en bas de la fiche d'un volet, ouvre le journal déjà filtré.

## Lire les événements

| Type | Détails affichés | Signification |
|------|------------------|---------------|
| **Règle** | `Fermer tout → 0 %` | Une nouvelle règle commande le volet, avec sa position cible |
| **Règle** | `Pas d'ombrage quand on reçoit → ne rien faire` | Une règle « Ne rien faire » gagne : le volet reste où il est |
| **Position** | `0 % → 100 %` | CoverAutomatic a envoyé un ordre de mouvement |
| **Position** | `0 % (commande renvoyée)` | L'ordre a été envoyé à un volet qui semblait déjà en place (option « Toujours envoyer la commande », bouton ou service `resend`) |
| **Statut** | `Auto → En pause : attendu 100 %, lu 0 % ; première position annoncée 100 % 2 s après le dernier ordre` | Commande manuelle détectée. Le détail donne la position attendue, la position lue, et la première position annoncée par le volet après le dernier ordre de CoverAutomatic, avec son délai (positions telles que le volet les rapporte). Une position annoncée quelques secondes seulement après l'ordre, alors que le volet met bien plus longtemps à bouger, signale une passerelle qui annonce la cible avant le mouvement |
| **Statut** | `En pause → Auto` | Fin de la pause |
| **Statut** | `Auto → Verrouillé` | Fenêtre ouverte |
| **Statut** | `Verrouillé → Déverrouillé` | Fenêtre refermée, le volet retourne à sa règle |
| **Statut** | `Auto → Aération` | Fenêtre basculée |
| **Statut** | `Règle de sécurité … prend la main` / `terminée` | Début et fin de l'action d'une [règle de sécurité](Regle-de-securite) |
| **Règle** | `Bloqué par … jusqu'au réarmement` | Une règle de sécurité à réarmement manuel a pris le volet |
| **Statut** | `Réarmé (…)` / `Réarmement refusé : … encore active` | Réarmement accepté, ou refusé tant que la règle est remplie |
| **Statut** | `Verrouillé conservé : capteur … indisponible` | Le capteur de fenêtre ne répond plus, le statut est gardé par précaution |
| **Statut** | `Mouvement vers … % retenu : état de la fenêtre inconnu` | Un ordre de fermeture a été bloqué faute de connaître l'état de la fenêtre |
| **Statut** | `Capteur de fenêtre … introuvable : ignoré` | Le capteur configuré n'existe plus dans Home Assistant |
| **Statut** | `Aucun mouvement après la commande : rechargement de l'intégration … demandé` | Le volet n'a pas réagi à une commande, son intégration va être rechargée (option de la fiche du volet, voir [Pause et commande manuelle](Pause-et-commande-manuelle)) |
| **Statut** | `Intégration … rechargée (2 volets : commandes renvoyées) — demandé par …` | Rechargement effectué, les volets de l'intégration reçoivent de nouveau leur position. En cas d'échec : `Échec du rechargement de l'intégration …` |
| **Statut** | `Arrêt de Home Assistant : commandes des volets suspendues jusqu'au redémarrage` | Home Assistant s'arrête : plus aucun volet n'est commandé, les faux états annoncés par les intégrations qui se déconnectent sont ignorés |
| **Vent** | `Activée (72 ≥ 70)` / `Désactivée (64 ≤ 65)` | Début et fin de la [protection vent](Protection-vent) |
| **Scénario** | `Quotidien → Hiver` | Changement du scénario actif. Voir [Scénarios](Scenarios) |

## Quand un volet ne bouge pas

Un mouvement différé n'est pas écrit dans le journal. Il est signalé par un petit badge ↕ à côté de la position, dans
l'onglet **Volets** ; l'explication s'affiche au survol :

| Indication | Signification |
|------------|---------------|
| Changement de position trop faible | L'écart avec la cible est inférieur à la variation de position minimale |
| Trop tôt depuis le dernier changement | Le délai minimal entre deux mouvements n'est pas écoulé ; le mouvement aura lieu ensuite |

## Exemple

Ce matin, le volet de la chambre s'est ouvert à 8 h 22 alors que vous dormiez encore. Filtrez sur ce volet :

| Heure | Événement | Détails |
|-------|-----------|---------|
| 08:22:22 | Règle | Ouvrir le Jour en Été → 100 % |
| 08:22:19 | Statut | Verrouillé → Déverrouillé |
| 23:10:04 | Statut | Auto → Verrouillé |

Lecture de bas en haut : la fenêtre a été ouverte la veille à 23 h 10, ce qui a verrouillé le volet. Elle a été
refermée à 8 h 22 ; le volet, de nouveau en Auto, a rejoint aussitôt la position de la règle du jour. Pour l'éviter,
ajoutez à la règle une condition « Pièce occupée » inversée avec NON.

## Voir aussi

- [Dépannage](Depannage)
- [Pause et commande manuelle](Pause-et-commande-manuelle)

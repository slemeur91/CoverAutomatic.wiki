# Pause et commande manuelle

## À quoi ça sert

Quand vous bougez un volet à la main, c'est que vous le voulez là. CoverAutomatic le remarque, **met ce volet en
pause** et vous laisse tranquille un moment, au lieu de le remettre en place une minute plus tard.

## Comment ça marche

### Détection d'une commande manuelle

CoverAutomatic retient la position qu'il a demandée à chaque volet. Si le volet se retrouve ailleurs, de 2 % ou plus
en position ou en inclinaison, sans que CoverAutomatic l'ait commandé, c'est une commande manuelle : interrupteur
mural, télécommande, autre automatisation, interface de Home Assistant, boutons ↑ ■ ↓ du panneau ou de la carte.

Un volet qui passe de fermé à ouvert, ou d'ouvert à fermé, sans commande de CoverAutomatic est aussi une commande
manuelle, quelle que soit la première position annoncée. C'est utile avec les passerelles qui annoncent d'abord une
position très faible pendant que le volet s'ouvre (passerelle Velux KLF 200, par exemple).

Pour ne pas confondre avec son propre mouvement, il attend la fin de la course avant de juger :

- le volet n'est pas examiné tant qu'il annonce `opening` ou `closing` ;
- après chacune de ses commandes, il patiente la **durée de course du volet + 5 s**, et au moins **30 s**. Chaque
  position annoncée plus proche de la cible relance cette attente : un volet plus lent que d'habitude (commandes mises
  en file par une passerelle) n'est pas pris pour une commande manuelle ;
- si le volet n'a pas réagi du tout, la commande est considérée comme perdue et renvoyée, deux fois au plus.

Pas de pause quand une règle **Ne rien faire** commande le volet : elle n'a pas de position à protéger. La nouvelle
position est simplement retenue, et la règle suivante reprend la main dès que la règle « Ne rien faire » n'est plus
remplie. Voir [Règles et conditions](Regles-et-conditions).

### Volet qui ne réagit plus : rechargement de l'intégration

Certaines intégrations cessent d'exécuter les commandes sans signaler d'erreur : le volet ne bouge plus et son état
ne change pas, jusqu'à ce que l'intégration soit rechargée. Pour ces volets, activez **Recharger l'intégration si le
volet ne réagit pas** dans la section Automatisation de la fiche.

Dès la première commande sans aucune réaction, au lieu de la renvoyer, CoverAutomatic :

1. attend 20 s, pour regrouper les autres volets de la même intégration qui ne réagissent pas non plus ;
2. recharge l'intégration **une seule fois** pour tous ces volets ;
3. attend que les volets de cette intégration soient de nouveau disponibles (60 s au plus), relit leur position, puis
   renvoie à chacun la position de sa règle, sans attendre l'écart minimum entre deux mouvements.

Pendant l'attente et le rechargement, ces volets ne reçoivent aucune commande et ne peuvent pas passer en pause : leur
position n'a pas bougé et les passages par « indisponible » ne comptent pas. Un volet que quelqu'un bouge pendant
l'attente sort de la demande et suit la détection manuelle habituelle. Si tous les volets concernés ont bougé, le
rechargement n'a pas lieu.

Une même intégration est rechargée au plus une fois toutes les 30 minutes. Au-delà, ou si l'intégration ne peut pas
être rechargée (configurée en YAML par exemple), la commande est simplement renvoyée. Chaque demande et chaque
rechargement sont écrits dans le [Journal](Journal).

Il ne renvoie jamais non plus d'ordre à un volet qui vient de bouger sans lui : tant que sa position a changé depuis
moins que sa durée d'attente sans revenir là où CoverAutomatic l'a laissé, il attend. Les positions suivantes
montrent soit une commande manuelle (le volet passe en pause), soit l'arrivée d'un mouvement lent. Les règles de
sécurité n'attendent pas.

### Volet qui n'indique pas sa position réelle

Certains volets ne renvoient pas leur position : Home Assistant affiche la dernière position qu'il a demandée. Après une
manœuvre à la télécommande, cette position est fausse, et un volet qui semble déjà en place ne recevrait aucune
commande. Pour ces volets, activez **Toujours envoyer la commande (position réelle inconnue)** dans la section
Automatisation de la fiche. La position est alors envoyée une fois, même si le volet semble en place :

- à chaque changement de règle gagnante ou de position demandée ;
- à la fin d'une pause, d'un verrouillage fenêtre, d'une aération ou de la protection vent.

Entre deux changements, rien n'est renvoyé : une manœuvre à la télécommande est donc respectée jusqu'au suivant. Un
redémarrage de Home Assistant ou l'activation de l'option ne fait pas bouger les volets.

Pour ces volets, 0 % et 100 % sont envoyés avec les commandes fermer et ouvrir : certaines intégrations ignorent une
position qu'elles croient déjà atteinte. Dans la liste et sur la carte, le bouton Ouvrir ou Fermer déjà demandé reste
grisé, mais il est cliquable et envoie la commande. Dans ce cas la position affichée ne change pas : le volet ne passe
pas en pause et suit la règle suivante.

Pour renvoyer la position à un autre moment, utilisez le bouton **Renvoyer la position maintenant** de la fiche, le
bouton **Renvoyer les positions** à droite au-dessus de la liste (tous les volets avec l'option) ou le service `cover_automatic.resend`, par exemple dans une automatisation à 23 h. Sans `entity_id`, il concerne tous les
volets avec l'option. Un volet en pause, en manuel, verrouillé, en
protection vent ou indisponible n'est pas commandé, et la demande n'est pas gardée pour plus tard.

Limites :

- une manœuvre à la télécommande reste invisible : elle ne met pas le volet en pause ;
- à l'ouverture d'une fenêtre, un volet que Home Assistant croit déjà assez ouvert n'est pas remonté ;
- une position intermédiaire peut être ignorée si l'intégration la croit déjà atteinte, ou être fausse si elle la calcule
  avec le temps de course. Les positions
  0 % et 100 % sont les plus fiables.

### Pendant la pause

- Le statut passe à **En pause**. La fin dépend du réglage **Fin de la pause** du volet ou des Paramètres.
- Les règles ordinaires ne le commandent plus. Les [règles de sécurité](Regle-de-securite), le
  [verrouillage fenêtre](Fenetres) et la [protection vent](Protection-vent) gardent la main.
- Vous pouvez continuer à bouger le volet à la main : la fin de la pause ne change pas.

### Fin de la pause

| Fin | Détail |
|-----|--------|
| Durée écoulée | Avec « Après une durée » ou « Au premier des deux » : le volet repasse en Auto et rejoint la position de sa règle |
| Changement de règle | Avec « Au prochain changement de règle » ou « Au premier des deux » : le volet repasse en Auto (ou en Aération) dès que le changement est constaté |
| Position conforme à la règle | Option « Reprendre quand la position correspond à la règle » : la pause s'arrête dès que le volet est à la position demandée par sa règle |
| Reprise manuelle | Bouton de reprise du panneau ou de la carte, « Tout reprendre », services `resume` et `resume_all` |
| Fenêtre ouverte | Le verrouillage annule la pause |

La reprise sur position conforme couvre deux cas : vous avez remis le volet en place vous-même, ou la règle a changé
et demande maintenant la position où vous l'avez laissé. Elle n'est vérifiée qu'une fois le volet immobile depuis
30 s, au moins 1 minute après le début de la pause, et ne s'applique pas aux pauses demandées par un service.

### Choisir la fin de la pause

Une durée fixe convient mal à des règles du matin et du soir : trop courte, elle annule votre choix ; trop longue,
elle fait manquer la règle suivante. Le réglage **Fin de la pause** propose trois choix :

| Choix | La pause finit |
|-------|----------------|
| Après une durée | Au bout de la durée de pause |
| Au prochain changement de règle | Quand la règle gagnante n'est plus celle du début de la pause, sans limite de durée. Le champ de durée est masqué |
| Au premier des deux | Au changement de règle, ou au plus tard à la fin de la durée : choisissez plusieurs heures |

- CoverAutomatic compare les **règles**, pas leurs positions. « Plus aucune règle gagnante » compte comme un
  changement. Les [règles de sécurité](Regle-de-securite) ne comptent pas.
- **Tout** changement compte, pas seulement les horaires : un nuage, une pièce qui se vide, un capteur brièvement
  indisponible, un changement de scénario ou une règle modifiée, s'ils changent la règle gagnante.
- Si le volet bouge au moment du changement, la pause finit une fois qu'il est immobile depuis 30 s, au calcul suivant.
- Si la règle gagnante ne change jamais, une pause sans limite dure jusqu'à une autre cause de reprise, par exemple
  le bouton.
- Une pause garde le mode et l'heure limite de son début : un changement de réglage s'applique à la suivante.
  Rappeler le service `pause` pendant une pause la fait repartir avec la règle et les réglages du moment.
- La pause survit à un redémarrage. Les durées « Depuis au moins » et `for:` repartent alors de zéro : les règles ne
  sont comparées qu'après la période de démarrage et la plus longue de ces durées parmi les règles du volet (un
  `for:` écrit avec un modèle n'est pas pris en compte). La durée maximum continue de s'écouler.
- Le temps restant n'est affiché que s'il y a une durée. Avec « Au premier des deux », c'est le temps **maximum**.

### Pause, Manuel, interrupteur général : trois choses différentes

| | Déclenchement | Durée | Ce qui agit encore |
|---|---------------|-------|--------------------|
| **En pause** | Commande manuelle, ou service `pause` | Temporaire | Sécurité, fenêtre, vent |
| **Manuel** | « Automatisation activée » coupée sur le volet | Jusqu'à réactivation | Sécurité, fenêtre, vent |
| **Interrupteur général** coupé | Interrupteur « Automatisation » de l'en-tête | Jusqu'à réactivation | Sécurité, fenêtre, vent |

## Réglages

### Paramètres › Automatisation › Pause après une commande manuelle

![Pause après une commande manuelle](images/parametres-automatisation-pause.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Fin de la pause | Après une durée, au prochain changement de règle, ou au premier des deux. Voir [Choisir la fin de la pause](#choisir-la-fin-de-la-pause). Modifiable par volet | Après une durée |
| Durée de pause par défaut (min) | Durée de la pause après une commande manuelle | 10 (1 à 1440) |
| Reprendre quand la position correspond à la règle | Termine la pause dès que le volet est revenu à la position de sa règle. La durée de pause, s'il y en a une, reste le maximum | Cochée |

### Paramètres › Automatisation › Mouvements

Ces réglages limitent les mouvements inutiles ; ils n'ont rien à voir avec la pause mais expliquent souvent pourquoi
un volet ne bouge pas tout de suite.

![Mouvements](images/parametres-automatisation-mouvements.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Variation de position min. par défaut (%) | Un écart plus petit entre position actuelle et cible n'est pas exécuté. Les fins de course 0 et 100 le sont toujours | 5 (1 à 50) |
| Délai min. entre changements par défaut (s) | Temps minimal entre deux mouvements d'un même volet, pour ménager le moteur. Ignoré au retour d'un verrouillage, d'une aération ou d'une protection vent | 300 (60 à 3600) |
| Délai entre commandes (s) | Attente entre deux volets quand plusieurs bougent ensemble. 0,3 à 0,5 recommandé en Z-Wave ou Zigbee | 0 (0 à 2) |
| Durée de course par défaut (s) | Durée de course des volets sans valeur saisie et pas encore mesurés | Vide : attente de 30 s |

### Fiche du volet › Automatisation

![Section Automatisation de la fiche d'un volet](images/volet-automatisation.png)

| Réglage | Effet | Vide |
|---------|-------|------|
| Fin de la pause | Global, ou un choix propre à ce volet | |
| Durée de pause (min) | Durée de pause propre à ce volet | Valeur des Paramètres |
| Reprendre quand la position correspond à la règle | Global, Activé ou Désactivé | |
| Variation de position min. (%) | Écart minimal propre à ce volet | Valeur des Paramètres |
| Délai min. entre changements (s) | Délai propre à ce volet | Valeur des Paramètres |
| Durée de course (s) | Temps d'une course complète de 0 à 100 % | Valeur mesurée, sinon défaut des Paramètres |

Sous la durée de course, deux lignes indiquent la valeur **mesurée** automatiquement lors des déplacements du volet
et la valeur réellement **utilisée**, avec l'attente qui en découle avant de détecter une commande manuelle.
**Réinitialiser** efface la mesure. Ordre retenu : valeur saisie, puis mesurée, puis défaut des Paramètres.

## Services

| Service | Effet |
|---------|-------|
| `cover_automatic.pause` | Met un volet en pause, selon son réglage **Fin de la pause**. Ignoré si le volet est Verrouillé, en Protection vent ou en Manuel |
| `cover_automatic.resume` | Termine la pause d'un volet |
| `cover_automatic.pause_all` | Met tous les volets en pause |
| `cover_automatic.resume_all` | Termine toutes les pauses |

```yaml
action: cover_automatic.pause
data:
  entity_id: cover.volet_du_salon
```

## Exemple

Volet du salon, fin de la pause « Après une durée », durée de pause 90 min, règle active « Ouvrir le jour » à 100 %.

| Heure | Événement | Statut |
|-------|-----------|--------|
| 14:00 | Vous descendez le volet à 40 % à l'interrupteur | En pause jusqu'à 15:30 |
| 14:05 | Le soleil arrive, « Fermer en été » demande 0 % | En pause, le volet reste à 40 % |
| 14:20 | Vous descendez le volet à 0 % | En pause, toujours jusqu'à 15:30 |
| 14:21 | Volet immobile, à la position de sa règle | **Auto** : reprise automatique |

Sans l'option de reprise, le volet serait resté en pause jusqu'à 15:30 et n'aurait pas suivi la règle suivante avant cette heure.

## Voir aussi

- [Dépannage](Depannage#un-volet-passe-soudain-en-pause)
- [Carte et entités](Carte-et-entites) pour le capteur « Fin de pause »

# Protection vent

## À quoi ça sert

Au-delà d'une certaine vitesse de vent, un store banne, un brise-soleil ou des lames orientables peuvent s'abîmer.
La protection vent place **tous les volets** sur une position sûre et les y maintient tant que le vent souffle.

## Comment ça marche

1. Le capteur de vent atteint le **seuil d'activation**.
2. Tous les volets prennent le statut **Protection vent** et vont à la **position de protection**. Les commandes
   partent l'une après l'autre si un délai entre commandes est réglé.
3. Tant que la protection dure : les règles ordinaires sont suspendues, un mouvement manuel ne crée pas de pause, et
   seules les [règles de sécurité](Regle-de-securite) peuvent encore commander un volet.
4. Le vent redescend à **seuil − hystérésis** : la protection est levée. Chaque volet repasse en Auto et rejoint tout
   de suite la position de sa règle. Un volet dont l'automatisation est coupée repasse en Manuel.

Cas particuliers :

- Une **fenêtre ouverte** l'emporte sur le vent : le volet concerné est [verrouillé](Fenetres) au lieu d'être mis en
  protection. Si la fenêtre se referme pendant le coup de vent, le volet rejoint la position de protection.
- Si le **capteur de vent devient indisponible** pendant la protection, elle est conservée : dans le doute, les
  volets restent à l'abri.
- La protection survit à un redémarrage de Home Assistant. Si le capteur n'existe plus au retour, elle est
  abandonnée et le journal l'indique.
- La fonction est **inactive** tant qu'aucun capteur n'est choisi ou que le seuil vaut 0.

## Réglages

Paramètres › **Protection contre le vent**.

![Protection contre le vent](images/parametres-vent.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur de vitesse du vent | Capteur numérique : anémomètre, ou vitesse du vent d'une intégration météo. La valeur actuelle et l'unité sont affichées dessous | Aucun |
| Seuil d'activation | Vitesse à partir de laquelle la protection s'active, dans l'unité du capteur | 0 : fonction inactive |
| Hystérésis – levée de la protection | La protection n'est levée qu'une fois le vent redescendu de cette valeur sous le seuil. Doit rester inférieure au seuil | 0 |
| Position de protection vent | Position prise par tous les volets. `100` = ouverts, pour protéger stores et lames ; `0` = fermés, pour protéger les vitres | 100 |

Le bloc **Comment ça marche ? – hystérésis du vent** affiche les valeurs d'activation et de levée calculées avec vos
réglages.

La position est la même pour tous les volets. Pour protéger un seul store, utilisez plutôt une
[règle de sécurité](Regle-de-securite) avec une condition « Valeur numérique d'une entité » sur le capteur de vent.

## Suivre la protection

| Où | Quoi |
|----|------|
| Onglet Volets | Statut « Protection vent » sur chaque volet |
| [Carte](Carte-et-entites) | Pastille « Vent » avec la vitesse actuelle, mise en évidence pendant la protection |
| Entité | `binary_sensor` **Protection vent**, avec la vitesse, le seuil et l'hystérésis en attributs |
| [Journal](Journal) | Événements de type **Vent** : « Activée (72 ≥ 70) », « Désactivée (64 ≤ 65) » |

## Exemple

Un store de pergola et des volets roulants, capteur en km/h, seuil `70`, hystérésis `5`, position `100`.

| Vent | Protection | Volets |
|------|------------|--------|
| 55 km/h | Inactive | Suivent leurs règles |
| 72 km/h | **Activée** | Tous montent à 100 % |
| 68 km/h | Reste activée | Restent à 100 % |
| 64 km/h | **Levée** (≤ 65) | Reprennent la position de leur règle |

Sans hystérésis, la rafale à 68 km/h aurait fait redescendre les volets pour les remonter aussitôt.

## Voir aussi

- [Fenêtres : verrouillage et aération](Fenetres)
- [Paramètres › Protection contre le vent](Parametres#protection-contre-le-vent)

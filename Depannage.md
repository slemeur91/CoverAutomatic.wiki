# Dépannage

## À quoi ça sert

La plupart des comportements surprenants sont une protection qui fait son travail. Cette page part du **symptôme** et
vous mène au réglage concerné.

## Comment s'y prendre

Trois endroits répondent à presque toutes les questions :

1. **Onglet Volets** – le statut du volet et la règle qui le commande.
2. **[Journal](Journal)** – ce qui s'est passé, dans l'ordre.
3. **Éditeur de règle** – chaque condition affiche « remplie » ou « non remplie » avec la valeur lue.

![En-tête du panneau : valeurs lues en direct, scénario actif, interrupteur général](images/entete.png)

L'en-tête affiche les valeurs que le moteur utilise en ce moment : position du soleil, température extérieure, météo,
ensoleillement, scénario actif et interrupteur général.

---

## Les volets ne bougent pas après un redémarrage

C'est voulu. Pendant **120 secondes** après le démarrage de Home Assistant, aucun ordre n'est envoyé et aucune
commande manuelle n'est détectée : les capteurs et les passerelles radio n'ont pas encore tous répondu.

## Un volet a bougé pendant un redémarrage

Depuis la 2.1.11, dès que Home Assistant commence à s'arrêter, CoverAutomatic ne réagit plus à aucun changement d'état
et n'envoie plus aucun ordre : pendant l'arrêt, les intégrations se déconnectent et annoncent de faux états (un lecteur
multimédia « off » alors qu'il est en lecture), qui faisaient changer de règle. Le [Journal](Journal) l'indique par
l'entrée « Arrêt de Home Assistant ». Au redémarrage, les règles s'appliquent après le délai de démarrage.

## Un volet passe soudain en pause

Le volet a été déplacé par autre chose que CoverAutomatic : interrupteur, télécommande, autre automatisation,
assistant vocal.

| Cause | Solution |
|-------|----------|
| Vous l'avez bougé | Rien à faire : la pause se termine seule. Pour reprendre tout de suite, utilisez le bouton de reprise |
| Une autre automatisation commande ce volet | Désactivez-la, ou coupez l'automatisation CoverAutomatic de ce volet |
| Le volet est lent et passe en pause juste après un ordre de CoverAutomatic | Saisissez une **Durée de course** un peu supérieure à la réalité dans la fiche du volet, section Automatisation |

Détail : [Pause et commande manuelle](Pause-et-commande-manuelle).

## Une règle est remplie mais le volet ne bouge pas

Vérifiez dans cet ordre.

| Vérification | Où regarder |
|--------------|-------------|
| Le statut du volet est-il Auto ? Verrouillé, Protection vent, En pause et Manuel passent avant les règles | Onglet Volets, colonne Statut |
| L'interrupteur général et l'automatisation du volet sont-ils activés ? | En-tête ; fiche du volet, section Général |
| La règle appartient-elle au scénario actif, sans y être désactivée ? | [Scénarios](Scenarios) |
| La règle vise-t-elle ce volet ou sa façade ? | Éditeur de règle, Façades et Volets |
| Une règle plus haute dans la liste est-elle remplie elle aussi ? | Onglet Volets, colonne Règle |
| L'écart de position est-il sous la variation minimale, ou le délai minimal est-il en cours ? | Badge ↕ à côté de la position |
| La fenêtre est-elle basculée ? La position ne descend pas sous la position d'aération | Statut Aération |

## Une règle de soleil n'occulte pas

Dans l'éditeur, la condition « Soleil sur la façade » indique « dépend du contexte » : sa réponse varie d'un volet à
l'autre.

| Cause | Solution |
|-------|----------|
| Le soleil n'est pas dans le secteur de la façade | Comparez l'azimut de l'en-tête aux azimuts de la façade ; vérifiez l'élévation minimale |
| Le volet n'a pas de façade | Fiche du volet, section Général |
| La pièce est trop froide et la case « Action sur consigne de température froide » est cochée | Comportement voulu ; décochez la case pour fermer quand même |
| La pièce est tempérée et le choix est « Jamais » | Choisissez « Dès que le soleil est sur la façade » |
| Le scénario actif n'est sur aucun profil | Normal : seule la position du soleil compte. Ajoutez le scénario à un profil dans Paramètres › Capteurs |
| La règle **ouvre** au soleil et la case froide est cochée | La case fait répondre « pas de soleil » en pièce trop froide : décochez-la pour le profil de ce scénario |
| Le choix est « Seulement en cas de fort ensoleillement » sans capteur, ou avec un seuil à 0 | Paramètres › Exposition au soleil › Ensoleillement |
| Le capteur de température intérieure est indisponible depuis plus de 15 minutes | Vérifiez le capteur |

Le tableau **Comment ça marche ?** de chaque profil surligne la ligne qui s'applique. Détail :
[Soleil et températures](Soleil-et-temperatures).

## Un volet reste verrouillé ou en aération

Le statut suit le capteur de fenêtre.

| Cause | Solution |
|-------|----------|
| La fenêtre est réellement ouverte ou basculée | Comportement voulu |
| Le capteur est `unavailable` ou `unknown` | Le statut est conservé par précaution ; le journal l'indique. Vérifiez la pile ou la liaison radio du capteur |
| Le mauvais capteur est choisi, ou sa logique est inversée | Fiche du volet, section Fenêtre : la ligne « Actuel » montre l'état lu |

Détail : [Fenêtres : verrouillage et aération](Fenetres).

## Tous les volets se sont ouverts ou fermés d'un coup

| Cause | Indice |
|-------|--------|
| [Protection vent](Protection-vent) | Statut « Protection vent », événement Vent dans le journal |
| [Règle de sécurité](Regle-de-securite) | « Règle de sécurité … prend la main » dans le journal |
| Changement de [scénario](Scenarios) | Badge de l'en-tête |
| Redémarrage de Home Assistant | Les règles s'appliquent 120 secondes après le démarrage |

## Les volets bougent trop souvent

| Cause | Solution |
|-------|----------|
| Une température oscille autour d'un seuil | Augmentez l'hystérésis correspondante : [Paramètres › Capteurs](Parametres#capteurs) |
| Des nuages font varier le capteur d'ensoleillement | Augmentez l'hystérésis d'ensoleillement |
| Petits ajustements répétés | Augmentez la variation de position minimale ou le délai minimal entre changements |

## Plusieurs volets radio ne réagissent pas ensemble

Les ordres envoyés au même instant saturent le réseau. Réglez **Délai entre commandes** entre 0,3 et 0,5 s dans
[Paramètres › Automatisation › Mouvements](Parametres#mouvements).

## Le panneau semble cassé ou ancien après une mise à jour

Le navigateur a gardé l'ancienne version en mémoire. Forcez le rechargement avec Ctrl+Maj+R, ou Cmd+Maj+R sur Mac.
Dans l'application mobile Home Assistant, videz le cache depuis ses réglages de débogage.

## Une entité CoverAutomatic est restée après la suppression d'un volet

Les appareils et entités sont normalement supprimés tout seuls. Un appareil resté orphelin se supprime depuis sa page
dans **Paramètres › Appareils et services** de Home Assistant.

---

## Signaler une anomalie

1. Dans Home Assistant : **Paramètres › Appareils et services › CoverAutomatic**, menu à trois points,
   **Activer la journalisation de débogage**.
2. Reproduisez le problème.
3. Désactivez la journalisation de la même façon : Home Assistant propose le fichier en téléchargement.
4. Exportez votre configuration : voir [Sauvegarde](Sauvegarde).
5. Ouvrez un ticket sur [GitHub](https://github.com/slemeur91/CoverAutomatic/issues) avec ces deux fichiers, la
   version affichée à côté du titre du panneau et l'heure du problème.

## Voir aussi

- [Journal](Journal)
- [README du dépôt](https://github.com/slemeur91/CoverAutomatic#readme) pour l'installation et les prérequis

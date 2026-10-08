# Paramètres

## À quoi ça sert

L'onglet **Paramètres** regroupe ce qui vaut pour toute la maison : les capteurs communs, les consignes, les seuils
et les valeurs par défaut que chaque volet reprend quand son propre champ est vide.

## Comment ça marche

- Le menu de gauche contient **six items**. Chacun a sa page de réglages et son bouton **Enregistrer** : rien n'est
  appliqué avant l'enregistrement, et le panneau vous prévient si vous quittez un item modifié.
- Une valeur réglée ici est une **valeur par défaut**. Les champs « Modifiable par volet » peuvent être redéfinis dans
  la fiche du volet ; un champ laissé vide dans la fiche reprend la valeur d'ici.
- L'icône ⓘ sous un champ déplie son aide. Les blocs **Comment ça marche ?** montrent le résultat calculé avec vos
  propres valeurs.

![Menu de l'onglet Paramètres](images/parametres-menu.png)

| Item | Contenu | Détail |
|------|---------|--------|
| [Maison](#maison) | Rotation de la maison et boussole | Ci-dessous |
| [Capteurs](#capteurs) | Température intérieure et consignes, température extérieure, météo, jour ouvré | Ci-dessous |
| [Exposition au soleil](#exposition-au-soleil) | Comportement de « Soleil sur la façade », capteur d'ensoleillement | [Soleil et températures](Soleil-et-temperatures) |
| [Protection contre le vent](#protection-contre-le-vent) | Capteur, seuil, hystérésis, position de protection | [Protection vent](Protection-vent) |
| [Automatisation](#automatisation) | Pause, positions de fenêtre, mouvements, journal et mises à jour | Ci-dessous |
| [Sauvegarde](#sauvegarde) | Export et import de la configuration | [Sauvegarde](Sauvegarde) |

---

## Maison

Indique comment la maison est tournée par rapport au nord, pour préremplir correctement les azimuts des façades.

![Paramètres › Maison](images/parametres-maison.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Rotation de la maison (degrés) | Décalage par rapport au nord géographique, de −180 à 180, positif dans le sens horaire. Une maison dont la façade « sud » regarde en réalité le sud-ouest a une rotation de 45 | 0 |
| Boutons −45°, −5°, +5°, +45°, Réinitialiser | Ajustent la rotation sans saisie | |
| Boussole | Faites glisser la maison pour la tourner ; maintenez Maj pour avancer par pas de 45°. Le sud est en haut | |
| Mettre à jour les azimuts des façades existantes | Cochée : changer la rotation décale d'autant les azimuts des façades déjà créées. Décochée : ils ne changent pas. Dans les deux cas, une nouvelle façade tient compte de la rotation | Cochée |

La boussole affiche aussi la position actuelle du soleil et son élévation, le secteur que le soleil balaie à votre
latitude, et les quatre côtés de la maison avec leurs azimuts en légende.

**Exemple.** Votre baie vitrée « sud » pointe à 215° sur une application boussole. Rotation = 215 − 180 = `35`. Les
façades Sud créées ensuite seront proposées autour de 215° au lieu de 180°.

---

## Capteurs

Trois blocs : la température intérieure et ses consignes, la température extérieure, les autres capteurs.

### Consignes de température intérieure

![Paramètres › Capteurs › Consignes de température intérieure](images/parametres-capteurs-consignes.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur de température intérieure (global) (°C) | Sert aux volets sans capteur propre, pour les consignes et « Soleil sur la façade » | Aucun |
| Consigne de température froide (°C) | Jusqu'à cette valeur, la pièce est froide | 21 |
| Consigne de température chaude (°C) | À partir de cette valeur, la pièce est chaude. Doit être supérieure à la consigne froide | 25 |
| ou entité | La consigne suit la valeur d'une entité. Le champ numérique, grisé, sert de secours si l'entité est indisponible | Aucune |
| Hystérésis – entre les consignes (°C) | Une pièce froide ne redevient confortable qu'une fois remontée de cette valeur au-dessus de la consigne froide ; même chose en descendant depuis la consigne chaude | 1 (0,1 à 5) |
| Couleurs de la température (liste des volets) | **Selon l'action à faire** : pièce froide en rouge (à chauffer), chaude en bleu (à refroidir). **Selon la température** : froide en bleu, chaude en rouge | Selon l'action à faire |

![Comment ça marche ? – hystérésis entre les consignes](images/parametres-capteurs-hysteresis.png)

### Température extérieure

![Paramètres › Capteurs › Température extérieure](images/parametres-capteurs-exterieur.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur de température extérieure | Lu par les conditions « Température extérieure supérieure / inférieure à » et « Air extérieur comparé à la pièce » | Aucun |
| Hystérésis – sur température extérieure dans les règles (°C) | Zone neutre autour du seuil saisi dans la règle : la condition devient vraie à seuil + hystérésis et redevient fausse à seuil − hystérésis. `0` : pas d'hystérésis. Sans effet sur les consignes intérieures | 0,5 (0 à 5) |

Le bloc **Comment ça marche ?** prend en exemple une de vos règles quand l'une d'elles utilise cette condition.

### Autres capteurs

![Paramètres › Capteurs › Autres capteurs](images/parametres-capteurs-autres.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Entité météo | Entité `weather` lue par la condition « La météo est » | Aucune |
| Capteur jour ouvré | Capteur binaire, par exemple celui de l'intégration Workday, lu par la condition « Capteur jour ouvré » | Aucun |

---

## Exposition au soleil

Règle la réponse de la condition « Soleil sur la façade » selon la température de la pièce. Le fonctionnement
complet, avec un exemple, est dans [Soleil et températures](Soleil-et-temperatures).

### Soleil sur la façade – selon la température intérieure

![Paramètres › Exposition au soleil › Soleil sur la façade](images/parametres-soleil-facade.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Action sur consigne de température froide : laisser le soleil chauffer | Pièce froide : la condition répond « pas de soleil », les règles de fermeture au soleil ne ferment pas | Cochée |
| Action entre les consignes : **Dès que le soleil est sur la façade** | Pièce confortable : la condition est vraie dès que le soleil est là | |
| Action entre les consignes : **Jamais** | Pièce confortable : « pas de soleil » ; le volet ne ferme que lorsque la pièce devient chaude | |
| Action entre les consignes : **Seulement en cas de fort ensoleillement** | Pièce confortable : « soleil » dès que le capteur d'ensoleillement dépasse son seuil | Sélectionné |

La ligne en gras du haut rappelle le capteur global et les consignes en vigueur. Chaque volet peut redéfinir ces deux
actions dans sa fiche, section Exposition au soleil.

### Ensoleillement

![Paramètres › Exposition au soleil › Ensoleillement](images/parametres-soleil-ensoleillement.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur d'ensoleillement | Capteur numérique : lux, W, W/m², indice UV. Le nombre de volets qui l'utilisent est rappelé au-dessus | Aucun |
| Fort ensoleillement au-dessus de | Seuil, dans l'unité du capteur | 0 |
| ou entité | Le seuil suit une entité ; le nombre saisi sert de secours | Aucune |
| Hystérésis – seuil d'ensoleillement | Zone neutre autour du seuil. Doit rester inférieure au seuil. `0` : pas d'hystérésis | 0 |

### Comment ça marche ?

![Paramètres › Exposition au soleil › Comment ça marche ?](images/parametres-soleil-explication.png)

Les lignes correspondant à vos réglages actuels sont surlignées dans le panneau.

---

## Protection contre le vent

Fonction de sécurité décrite dans [Protection vent](Protection-vent).

![Paramètres › Protection contre le vent](images/parametres-vent.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur de vitesse du vent | Sans capteur, la fonction est inactive | Aucun |
| Seuil d'activation | Vitesse qui déclenche la protection, dans l'unité du capteur | 0 : inactive |
| Hystérésis – levée de la protection | La protection est levée à seuil − hystérésis. Doit rester inférieure au seuil | 0 |
| Position de protection vent | Position de tous les volets pendant la protection : `100` ouverts, `0` fermés | 100 |

---

## Automatisation

Quatre blocs de valeurs par défaut.

### Pause après une commande manuelle

![Paramètres › Automatisation › Pause après une commande manuelle](images/parametres-automatisation-pause.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Durée de pause par défaut (min) | Durée pendant laquelle un volet bougé à la main n'est plus commandé. Modifiable par volet | 10 (1 à 480) |
| Reprendre quand la position correspond à la règle | Termine la pause dès que le volet est revenu à la position de sa règle. Modifiable par volet | Cochée |

Détail dans [Pause et commande manuelle](Pause-et-commande-manuelle).

### Positions de fenêtre

![Paramètres › Automatisation › Positions de fenêtre](images/parametres-automatisation-fenetre.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Position de verrouillage par défaut | Position minimale quand la fenêtre est ouverte. Modifiable par volet | 100 |
| Position d'aération par défaut | Position minimale quand la fenêtre est basculée. Modifiable par volet | 30 |
| Inclinaison de verrouillage par défaut | Angle des lames fenêtre ouverte. Vide : les lames ne sont pas commandées | Vide |
| Inclinaison d'aération par défaut | Angle des lames fenêtre basculée. Vide : les lames ne sont pas commandées | Vide |

Détail dans [Fenêtres : verrouillage et aération](Fenetres).

### Mouvements

![Paramètres › Automatisation › Mouvements](images/parametres-automatisation-mouvements.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Variation de position min. par défaut (%) | Écart minimal entre position actuelle et cible pour envoyer une commande. Modifiable par volet | 5 (1 à 50) |
| Délai min. entre changements par défaut (s) | Temps minimal entre deux mouvements d'un même volet. Modifiable par volet | 300 (60 à 3600) |
| Délai entre commandes (s) | Attente entre deux volets commandés en même temps. Évite de saturer un réseau radio | 0 (0 à 2) |
| Durée de course par défaut (s) | Durée d'une course complète pour les volets sans valeur saisie et pas encore mesurés. Vide : attente fixe de 30 s | Vide (1 à 300) |

### Journal et mises à jour

![Paramètres › Automatisation › Journal et mises à jour](images/parametres-automatisation-journal.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Écrire dans le journal de bord | Inscrit mouvements, verrouillages, pauses, reprises et protection vent dans le journal de bord de Home Assistant, en plus du [Journal](Journal) du panneau | Cochée |
| Vérifier les mises à jour | À l'ouverture du panneau, interroge une fois l'API publique de GitHub pour afficher un avis de nouvelle version. Décochée : aucune requête sortante | Cochée |

---

## Sauvegarde

![Paramètres › Sauvegarde](images/parametres-sauvegarde.png)

| Bouton | Effet |
|--------|-------|
| Exporter la configuration | Télécharge un fichier JSON avec les paramètres, volets, façades, règles et scénarios |
| Importer la configuration | Remplace **toute** la configuration par le contenu d'un fichier exporté, après confirmation |

Détail et bonnes pratiques dans [Sauvegarde](Sauvegarde).

---

## Sur téléphone

Le menu devient une barre horizontale au-dessus des réglages, à faire défiler ; les items et leur contenu sont
identiques.

![Paramètres sur téléphone](images/mobile-parametres.png)

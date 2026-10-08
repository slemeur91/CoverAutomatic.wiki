# Soleil et températures

## À quoi ça sert

Fermer un volet dès que le soleil touche la façade est rarement ce qu'on veut : en hiver ce soleil chauffe
gratuitement, en été il faut l'arrêter avant que la pièce ne monte. CoverAutomatic fait dépendre la condition
**« Soleil sur la façade »** de la température de la pièce, pour ne fermer que lorsque c'est utile.

## Comment ça marche

### 1. Le soleil est-il sur la façade ?

Oui si son azimut est dans le secteur de la façade et son élévation au-dessus du minimum
(voir [Volets et façades](Volets-et-facades)). Sinon la condition répond « pas de soleil » et tout s'arrête là.

### 2. Quel est l'état de la pièce ?

Si le volet a un capteur de température intérieure, le sien ou le capteur global, la pièce est classée :

| État | Quand | Nom dans les entités |
|------|-------|----------------------|
| **Froide** | Température ≤ consigne froide | Froid |
| **Confortable** | Entre les deux consignes | Confort |
| **Chaude** | Température ≥ consigne chaude | Chaud |

Sans capteur intérieur, seule la position du soleil compte.

### 3. Quelle réponse donne la condition ?

![Tableau « Comment ça marche ? » des Paramètres, calculé avec vos réglages](images/parametres-soleil-explication.png)

Ce tableau est affiché dans **Paramètres › Exposition au soleil › Comment ça marche ?** avec vos propres consignes.

- Pièce **froide** : selon la case « laisser le soleil chauffer ».
- Pièce **confortable** : selon le choix « Action entre les consignes ».
- Pièce **chaude** : toujours « soleil ».

Ces réglages ne font que changer la réponse de la condition. Ils n'ouvrent ni ne ferment rien par eux-mêmes : il
faut une règle « fermer si soleil » pour que le volet bouge. À l'inverse, si une de vos règles **ouvre** les volets
quand il y a du soleil, laissez tout désactivé, sinon elle ne s'appliquerait plus quand la pièce est froide.

### Capteur intérieur indisponible

Le dernier état connu est conservé 15 minutes. Au-delà, la condition répond « pas de soleil » en attendant une
mesure fiable.

## Réglages globaux

### Consignes de température – Paramètres › Capteurs

![Consignes de température intérieure](images/parametres-capteurs-consignes.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur de température intérieure (global) | Utilisé pour les volets qui n'ont pas leur propre capteur | Aucun |
| Consigne de température froide | En dessous : pièce froide | 21 °C |
| Consigne de température chaude | Au-dessus : pièce chaude. Doit être supérieure à la consigne froide | 25 °C |
| ou entité | La consigne suit une entité (`input_number`, capteur…). Le nombre saisi sert de secours si l'entité est indisponible | Aucune |
| Hystérésis – entre les consignes | Évite qu'une pièce proche d'une consigne change d'état à chaque mesure | 1 °C (0,1 à 5) |
| Couleurs de la température | Couleurs de la colonne Temp. : selon l'action à faire (froid en rouge, à chauffer) ou selon la température (froid en bleu) | Selon l'action à faire |

L'hystérésis ne déplace pas les consignes, elle n'agit qu'au retour :

![Hystérésis entre les consignes, avec vos valeurs](images/parametres-capteurs-hysteresis.png)

### Soleil sur la façade – Paramètres › Exposition au soleil

![Réglages Soleil sur la façade](images/parametres-soleil-facade.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Action sur consigne de température froide : laisser le soleil chauffer | Cochée : pièce froide, la condition répond « pas de soleil », les règles de fermeture ne ferment pas | Cochée |
| Dès que le soleil est sur la façade | Pièce confortable : « soleil » dès que le soleil est là. Le volet ferme comme si la pièce était chaude | |
| Jamais (attendre que la pièce devienne trop chaude) | Pièce confortable : « pas de soleil ». Le volet ne ferme qu'une fois la consigne chaude atteinte | |
| Seulement en cas de fort ensoleillement | Pièce confortable : « soleil » seulement si le capteur d'ensoleillement dépasse son seuil. Le volet ferme avant que la pièce ne chauffe | Sélectionné |

### Ensoleillement – Paramètres › Exposition au soleil

Ce bloc ne sert qu'à l'option « Seulement en cas de fort ensoleillement ».

![Capteur d'ensoleillement, seuil et hystérésis](images/parametres-soleil-ensoleillement.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur d'ensoleillement | Luminosité en lux, production solaire en W, irradiance en W/m², indice UV… L'unité affichée est celle du capteur | Aucun |
| Fort ensoleillement au-dessus de | Seuil du fort ensoleillement | 0 |
| ou entité | Le seuil suit une entité ; le nombre saisi sert de secours | Aucune |
| Hystérésis – seuil d'ensoleillement | Le seuil devient le milieu d'une zone neutre : le fort ensoleillement commence au-dessus de seuil + hystérésis et s'arrête en dessous de seuil − hystérésis. Un nuage passager ne rouvre pas les volets. Doit rester inférieure au seuil | 0 |

Sans capteur d'ensoleillement, l'option « Seulement en cas de fort ensoleillement » se comporte comme « Jamais ».

## Réglages par volet

Chaque volet peut avoir son capteur, ses consignes et son comportement, dans sa fiche.

![Section Exposition au soleil de la fiche d'un volet](images/volet-soleil.png)

| Section | Réglage | Effet |
|---------|---------|-------|
| Pièce | Capteur de température intérieure | Capteur de la pièce ; remplace le capteur global |
| Pièce | Consignes froide et chaude, nombre ou entité | Propres à la pièce ; vide = valeurs des Paramètres |
| Exposition au soleil | Action sur consigne froide | Global, Activé ou Désactivé |
| Exposition au soleil | Action entre les consignes | Global, ou l'un des trois comportements |

« Global » suit la valeur des Paramètres, rappelée entre parenthèses.

## Exemple

Un salon au sud, consignes 21 °C et 25 °C, règle « Fermer en été » : *Soleil sur la façade* → 0 %. Réglages : case
« laisser le soleil chauffer » cochée, option « Seulement en cas de fort ensoleillement », seuil à 40 000 lux.

| Situation | Pièce | Réponse de la condition | Volet |
|-----------|-------|-------------------------|-------|
| Matin de mars, 19 °C, plein soleil | Froide | pas de soleil | Reste ouvert, le soleil chauffe |
| Mai, 23 °C, soleil voilé à 15 000 lux | Confortable | pas de soleil | Reste ouvert |
| Mai, 23 °C, plein soleil à 60 000 lux | Confortable | soleil | Ferme avant que la pièce ne chauffe |
| Juillet, 26 °C, soleil voilé | Chaude | soleil | Ferme |

## Autres conditions liées à la température

Les conditions « Température de la pièce », « Température extérieure » et « Air extérieur comparé à la pièce »
utilisent les mêmes capteurs et consignes : voir [Règles et conditions](Regles-et-conditions#température).

## Voir aussi

- [Paramètres › Capteurs](Parametres#capteurs) et [Paramètres › Exposition au soleil](Parametres#exposition-au-soleil)
- [Dépannage](Depannage#une-règle-de-soleil-nocculte-pas)

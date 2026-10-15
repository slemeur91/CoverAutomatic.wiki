# Soleil et températures

## À quoi ça sert

Fermer un volet dès que le soleil touche la façade est rarement ce qu'on veut : en hiver ce soleil chauffe
gratuitement, en été il faut l'arrêter avant que la pièce ne monte. CoverAutomatic fait dépendre la condition
**« Soleil sur la façade »** de la température de la pièce, et permet deux comportements différents grâce aux
**profils A et B** : par exemple un pour l'été, un pour l'hiver.

## Comment ça marche

Ces réglages ne commandent aucun volet. Ils changent seulement la réponse de la condition « Soleil sur la façade »
(« soleil » ou « pas de soleil »), quand une règle l'utilise. C'est la règle qui actionne le volet.

Ils ne s'appliquent que lorsque le capteur de température intérieure, global ou spécifique au volet, est défini.
Pour les autres volets, seule la position du soleil est prise en compte.

### Les trois informations utilisées

| Information | Rôle |
|-------------|------|
| **Position du soleil** | Le soleil est-il sur la façade (azimut et hauteur, voir [Volets et façades](Volets-et-facades)) ? S'il n'y est pas, la réponse est toujours « pas de soleil » et le reste n'est pas regardé |
| **Température actuelle de la pièce** | Comparée aux consignes du profil du scénario actif |
| **Ensoleillement** | Capteur de luminosité, de rayonnement ou d'UV. Il ne sert qu'à l'option « Seulement en cas de fort ensoleillement » |

### Les profils A et B

- Chaque scénario utilise le **profil A**, le **profil B** ou **aucun profil**. La répartition se choisit dans
  **Paramètres › Capteurs**.
- Chaque profil a ses consignes froide et chaude, son hystérésis et ses deux réglages « Soleil sur la façade ».
- Le profil du scénario actif s'applique. En changeant de scénario, les consignes changent aussitôt et l'état de
  chaque pièce est recalculé.
- Pour un scénario qui n'est sur aucun profil, il n'y a pas de consignes : « Température de la pièce » n'est jamais
  remplie et « Soleil sur la façade » ne suit que la position du soleil.

### L'état de la pièce

| État | Quand | Nom dans l'entité « Mode confort » |
|------|-------|-------------------------------------|
| **Trop froide** | Température ≤ consigne froide | Trop froide |
| **Tempérée** | Entre les deux consignes | Tempérée |
| **Trop chaude** | Température ≥ consigne chaude | Trop chaude |

L'hystérésis évite qu'une pièce proche d'une consigne change d'état à chaque mesure : une pièce trop froide ne
redevient tempérée qu'une fois remontée de cette valeur au-dessus de la consigne froide, et de même en descendant
depuis la consigne chaude.

### La réponse quand le soleil est sur la façade

| Pièce | Réponse |
|-------|---------|
| **Trop froide** | Case « Action sur consigne de température froide » cochée : « pas de soleil ». Décochée : « soleil » |
| **Tempérée** | Selon le choix « Action en pièce tempérée » : « Dès que le soleil est sur la façade » → « soleil » ; « Jamais » → « pas de soleil » ; « Seulement en cas de fort ensoleillement » → « soleil » si le capteur d'ensoleillement dépasse son seuil |
| **Trop chaude** | Toujours « soleil » |

![Tableau « Comment ça marche ? » des Paramètres, calculé avec vos réglages](images/parametres-soleil-explication.png)

### Selon vos règles

- Règle qui **ferme** au soleil : ces réglages évitent de fermer quand ce n'est pas utile (pièce trop froide, ou
  tempérée).
- Règle qui **ouvre** au soleil (en hiver par exemple) : laissez la case décochée et choisissez « Dès que le soleil
  est sur la façade ». Sinon, la règle ne s'appliquera pas dans une pièce trop froide ou tempérée.

### Capteur intérieur indisponible

Le dernier état connu est conservé 15 minutes. Au-delà, la condition répond « pas de soleil » en attendant une
mesure fiable.

## Réglages globaux

### Consignes de température – Paramètres › Capteurs

Le capteur intérieur global est commun aux deux profils. Les consignes se règlent dans deux colonnes, profil A à
gauche et profil B à droite.

![Consignes de température intérieure](images/parametres-capteurs-consignes.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur de température intérieure (global) | Utilisé pour les volets qui n'ont pas leur propre capteur | Aucun |
| Scénarios (par profil) | Un clic ajoute le scénario au profil (il quitte l'autre) ou l'en retire. Une ligne liste les scénarios sans profil. Un nouveau scénario rejoint le profil A | Tous en A |
| Consigne de température froide | Jusqu'à cette valeur : pièce trop froide | A : 21 °C · B : 22 °C |
| Consigne de température chaude | À partir de cette valeur : pièce trop chaude. Doit être supérieure à la consigne froide | A : 23 °C · B : 24 °C |
| Hystérésis – entre les consignes | Voir « L'état de la pièce » ci-dessus | 1 °C (0,1 à 5) |
| Couleurs de la température | Commun aux deux profils. Selon l'action à faire (trop froide en rouge, à chauffer) ou selon la température (trop froide en bleu) | Selon l'action à faire |

Une colonne sans scénario est grisée : ses valeurs sont conservées mais inactives.

Les consignes et l'hystérésis de chaque profil existent aussi comme entités `number` : voir
[Carte et entités](Carte-et-entites).

![Hystérésis entre les consignes, avec vos valeurs](images/parametres-capteurs-hysteresis.png)

### Soleil sur la façade – Paramètres › Exposition au soleil

Un encadré d'aide reprend le fonctionnement décrit ci-dessus. Les deux réglages se font ensuite dans deux colonnes,
une par profil ; les scénarios de chaque profil y sont rappelés en lecture seule.

![Réglages Soleil sur la façade](images/parametres-soleil-facade.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Action sur consigne de température froide | Pièce trop froide. Cochée : réponse « pas de soleil ». Décochée : selon la position du soleil | Cochée |
| Action en pièce tempérée : **Dès que le soleil est sur la façade** | Réponse « soleil » dès que le soleil est sur la façade | |
| Action en pièce tempérée : **Jamais (attendre que la pièce devienne trop chaude)** | Réponse « pas de soleil » tant que la pièce n'est pas trop chaude | |
| Action en pièce tempérée : **Seulement en cas de fort ensoleillement** | Réponse « soleil » si le capteur d'ensoleillement dépasse son seuil | Sélectionné |

### Ensoleillement – Paramètres › Exposition au soleil

Ce bloc, commun aux deux profils, ne sert qu'à l'option « Seulement en cas de fort ensoleillement ».

![Capteur d'ensoleillement, seuil et hystérésis](images/parametres-soleil-ensoleillement.png)

| Réglage | Effet | Par défaut |
|---------|-------|-----------|
| Capteur d'ensoleillement | Luminosité en lux, production solaire en W, irradiance en W/m², indice UV… L'unité affichée est celle du capteur | Aucun |
| Fort ensoleillement au-dessus de | Seuil du fort ensoleillement | 0 |
| ou entité | Le seuil suit une entité ; le nombre saisi sert de secours | Aucune |
| Hystérésis – seuil d'ensoleillement | Le seuil devient le milieu d'une zone neutre : le fort ensoleillement commence au-dessus de seuil + hystérésis et s'arrête en dessous de seuil − hystérésis. Doit rester inférieure au seuil | 0 |

Sans capteur d'ensoleillement, l'option « Seulement en cas de fort ensoleillement » se comporte comme « Jamais ».

## Réglages par volet

Dans la fiche d'un volet, section **Pièce** :

| Réglage | Effet |
|---------|-------|
| Capteur de température intérieure | Capteur de la pièce ; remplace le capteur global |
| Profil A : consignes froide et chaude, hystérésis | Propres à la pièce ; vide = valeur globale du profil A |
| Profil B : consignes froide et chaude, hystérésis | Propres à la pièce ; vide = valeur globale du profil B |

Si une consigne propre au volet devient incohérente avec une valeur générale modifiée ensuite (froide ≥ chaude), un
avertissement s'affiche dans le bloc du profil et les consignes générales du profil s'appliquent. Corrigez ou videz
les champs.

Les réglages « Soleil sur la façade » sont uniquement globaux, par profil.

## Exemple

Une maison avec un scénario Été en profil A et un scénario Hiver en profil B.

| | Profil A – Été | Profil B – Hiver |
|---|---|---|
| Consignes | 21 / 23 °C | 22 / 24 °C |
| Action sur consigne de température froide | Cochée | Décochée |
| Action en pièce tempérée | Jamais | Dès que le soleil est sur la façade |
| Règle utilisée | « Fermer en été » : *Soleil sur la façade* → 0 % | « Ouvrir en hiver » : *Soleil sur la façade* → 100 % |

| Situation | Pièce | Réponse | Volet |
|-----------|-------|---------|-------|
| Été, 20 °C, plein soleil | Trop froide | pas de soleil | Ne ferme pas |
| Été, 22 °C, plein soleil | Tempérée | pas de soleil | Ne ferme pas encore |
| Été, 23,5 °C, plein soleil | Trop chaude | soleil | Ferme |
| Hiver, 19 °C, plein soleil | Trop froide | soleil | S'ouvre, le soleil chauffe |
| Hiver, 23 °C, plein soleil | Tempérée | soleil | S'ouvre |

En hiver, une pièce trop chaude répond aussi « soleil » : pour ne pas ouvrir une pièce qui surchauffe, ajoutez à la
règle d'hiver la condition « Température de la pièce : Trop chaude » inversée avec **NON**.

## Autres conditions liées à la température

Les conditions « Température de la pièce », « Température extérieure » et « Air extérieur comparé à la pièce »
utilisent les mêmes capteurs ; la première suit aussi les consignes du profil actif. Voir
[Règles et conditions](Regles-et-conditions#température).

## Voir aussi

- [Paramètres › Capteurs](Parametres#capteurs) et [Paramètres › Exposition au soleil](Parametres#exposition-au-soleil)
- [Scénarios](Scenarios)
- [Dépannage](Depannage#une-règle-de-soleil-nocculte-pas)

# Volets et façades

## À quoi ça sert

Les **volets** sont les entités `cover` que CoverAutomatic a le droit de piloter. Les **façades** décrivent
l'orientation de la maison : elles servent à savoir quand le soleil frappe un volet, et à adresser une règle à tout
un côté de la maison d'un coup.

## Comment ça marche

- CoverAutomatic commande directement vos entités `cover` ; il n'en crée pas de nouvelles.
- Dans les règles, **0 = fermé** et **100 = entièrement ouvert**, pour tous les volets. Un volet dont le moteur
  compte à l'envers se corrige une fois pour toutes dans sa fiche (« Inverser le sens »).
- Un volet appartient à **une** façade au plus. Sans façade, il ne reçoit que les règles qui le visent par son nom
  et les règles sans cible.
- Le soleil est « sur la façade » quand son azimut est entre **Azimut début** et **Azimut fin** et que son élévation
  atteint **Élévation min.** Sous l'horizon, la réponse est toujours non.

## L'onglet Volets

![Liste des volets : façade, statut, température, position, commandes, règle active, dernier changement](images/volets-liste.png)

| Colonne | Contenu |
|---------|---------|
| Façade | Façade du volet ; un soleil indique qu'elle est ensoleillée en ce moment |
| Statut | Interrupteur d'automatisation du volet (voir ci-dessous), puis Auto, En pause, Manuel, Verrouillé, Aération ou Protection vent ; **Sécurité** avec un bouton **Réarmer** pour un volet bloqué par une [règle à réarmement manuel](Regle-de-securite#réarmement-manuel) |
| Temp. | Température de la pièce, colorée selon les consignes |
| Position | Position actuelle dans l'échelle des règles, et la cible si elle diffère |
| Commandes | Boutons ↑ ■ ↓ : ouvrir, arrêter, fermer le volet. Mêmes règles que sur la [carte](Carte-et-entites#boutons-de-commande) ; ils mettent le volet en pause |
| Règle | Règle qui commande le volet ; un clic l'ouvre dans l'onglet Règles. Pour un volet en manuel, en pause, verrouillé ou en protection vent : la règle qu'il suivrait de retour en Auto, en gris avec une icône pause et sa position cible à droite (voir ci-dessous) |
| Changé il y a | Temps écoulé depuis le dernier mouvement |

**Règle en attente.** Un volet que l'automatisation ne commande pas affiche en gris, précédée d'une icône ⏸, la règle
qu'il suivrait s'il repassait en Auto, avec la position qu'elle demanderait dans une petite étiquette en pointillé.
Elle ne s'applique pas : aucun ordre n'est envoyé. Le survol donne le détail, par exemple « Ne s'applique pas
(statut : Manuel). En Auto : Fermer la Nuit → 0 % ». Un nom trop long est raccourci pour rester sur une ligne.

**Interrupteur d'automatisation.** C'est le même réglage que « Automatisation activée » dans la fiche du volet.
Éteint, le volet passe en **Manuel** ; rallumé, il repasse en Auto et sa règle s'applique tout de suite. Le clic
n'ouvre pas la fiche, et l'interrupteur s'utilise aussi au clavier (Espace). Un volet verrouillé, en aération, en
pause ou en protection vent garde son interrupteur allumé : il reste automatisé.

**Tout réarmer (n)**, à droite au-dessus de la liste des volets (avant « Renvoyer les positions »), n'apparaît que si des volets attendent un réarmement.

**Ajouter des volets** ouvre la liste des entités `cover` de Home Assistant. Un clic sur une ligne ouvre la fiche du
volet. Un volet en pause affiche un bouton **Reprendre**.

## La fiche d'un volet

La fiche s'ouvre à droite, en sections repliables. Un champ laissé vide reprend la valeur par défaut des
[Paramètres](Parametres) ; la valeur reprise est rappelée sous le champ.

**Champs d'entité** (capteurs de fenêtre, d'aération, de température et d'occupation, et ceux des Paramètres) :
tapez une partie du nom ou de l'identifiant pour filtrer les suggestions, ou collez directement un identifiant comme
`binary_sensor.fenetre_salon`. Le nom exact d'une entité est aussi accepté. Sous le champ s'affichent le nom de
l'entité et sa valeur actuelle. Une entité inconnue, ou d'un autre type que celui attendu, est refusée avec la
raison : dans la fiche, la valeur enregistrée est conservée ; dans les Paramètres, l'enregistrement attend la
correction. Un champ vidé retire le capteur.

![Fiche d'un volet, sections repliées avec leur résumé](images/volet-fiche.png)

### Nom du volet

Le crayon à côté du nom, en haut de la fiche, permet de le renommer : **Entrée** valide, **Échap** annule.

- Le nom sert partout : onglet Volets, [carte](Carte-et-entites), journal et appareil « CoverAutomatic *nom* » de
  Home Assistant. Les identifiants des entités (`sensor.…`, `switch.…`) ne changent pas : vos automatisations et
  tableaux de bord continuent de fonctionner.
- Un nom vide, ou le lien **Revenir au nom Home Assistant**, rend au volet le nom de son entité `cover`. Ce nom est
  alors suivi : si vous renommez l'entité dans Home Assistant, CoverAutomatic suit.
- Un nom déjà pris par un autre volet est accepté, avec un avertissement.
- Si vous avez renommé vous-même l'appareil dans Home Assistant, c'est votre nom d'appareil qui reste affiché.

### Général

![Section Général](images/volet-general.png)

| Réglage | Effet |
|---------|-------|
| Automatisation activée | Coupée, le volet passe au statut **Manuel** : plus aucune règle ordinaire ne le bouge. Les protections fenêtre et les règles de sécurité restent actives |
| Façade | Détermine quelles règles de façade s'appliquent et quel secteur de soleil est utilisé |
| Inverser le sens ouverture/fermeture | À activer si, pour ce moteur, 100 % veut dire fermé |
| Inclinaison inversée | Même chose pour les lames ; visible seulement si le volet sait incliner ses lames |

### Fenêtre, Pièce, Automatisation

Ces sections sont décrites dans la page de la fonction concernée :

| Section | Page |
|---------|------|
| Fenêtre | [Fenêtres : verrouillage et aération](Fenetres) |
| Pièce | [Soleil et températures](Soleil-et-temperatures#réglages-par-volet) pour le capteur et les consignes des profils A et B ; [Règles et conditions](Regles-et-conditions#présence) pour l'occupation |
| Automatisation | [Pause et commande manuelle](Pause-et-commande-manuelle) ; option **Protection contre le vent** : voir [Protection vent](Protection-vent#volets-protégés) |

En bas de la fiche, **Voir le journal de ce volet** ouvre le [Journal](Journal) filtré sur ce volet, et
**Retirer le volet** l'enlève de CoverAutomatic sans toucher à l'entité `cover`.

## L'onglet Façades

![Liste des façades](images/facades-liste.png)

Chaque carte rappelle l'orientation, les azimuts, l'élévation minimale et les volets rattachés. À côté de chaque
azimut figure l'heure du jour à laquelle le soleil arrive sur la façade (azimut début) et la quitte (azimut fin),
calculée sur la vraie course du soleil chez vous ; « pas de soleil aujourd'hui » s'affiche quand il ne l'atteint pas.
Le soleil à côté du nom indique que la façade est ensoleillée en ce moment.

![Une façade](images/facade-carte.png)

### Réglages d'une façade

![Formulaire d'une façade](images/facade-edition.png)

| Réglage | Effet |
|---------|-------|
| Nom | Nom affiché ; il sert aussi à nommer l'appareil « CoverAutomatic Façade *nom* » |
| Orientation | Nord, Est, Sud ou Ouest. Sur une nouvelle façade, ce choix préremplit les azimuts : 90° de chaque côté de l'orientation, décalés de la rotation de la maison, sans le secteur où le soleil ne passe jamais à votre latitude |
| Azimut début / Azimut fin | Relèvements réels, à la boussole, où le soleil arrive sur la façade et la quitte. Début = fin : cercle complet |
| Élévation min. | Hauteur minimale du soleil pour que la façade compte comme ensoleillée. Utile quand un bâtiment, une haie ou un relief masque le soleil bas |
| Volets associés | Volets de cette façade. Le nom entre crochets est la façade actuelle du volet : le cocher ici le déplace |

Vous pouvez créer une façade par orientation, ou une par pièce si les masques diffèrent d'une fenêtre à l'autre :
c'est ce qui permet de régler les azimuts au plus juste.

## Exemple

Une chambre au sud avec un volet roulant et une fenêtre de toit. Un avant-toit cache le soleil du matin jusqu'à 95°,
et le voisin à l'ouest le cache à partir de 290°.

1. Onglet **Façades** › **Ajouter une façade** : nom « Chambre », orientation Sud.
2. Corrigez les azimuts proposés : début `95`, fin `290`. Laissez l'élévation à `0`.
3. Cochez « Volet de la Chambre » et « Velux de la Chambre », puis **Enregistrer**.
4. Dans une règle, la condition « Soleil sur la façade » sera vraie pour ces deux volets entre 95° et 290° d'azimut.

Les heures d'arrivée et de départ du soleil calculées pour la façade sont disponibles comme entités : voir
[Carte et entités](Carte-et-entites).

## Sur téléphone

![Onglet Volets sur téléphone](images/mobile-volets.png)

## Voir aussi

- [Règles et conditions](Regles-et-conditions)
- [Paramètres › Maison](Parametres#maison) pour la rotation de la maison

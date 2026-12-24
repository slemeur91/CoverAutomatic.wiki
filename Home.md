# CoverAutomatic – documentation

CoverAutomatic pilote vos volets, stores et fenêtres de toit dans Home Assistant à partir de **règles** que vous
écrivez dans un panneau dédié : soleil sur la façade, température, heure, météo, présence, ou n'importe quelle entité.
Des protections passent avant les règles : fenêtre ouverte, aération, vent, commande manuelle.

Cette documentation décrit la version **2.9.0**.

> **Installation** : elle n'est pas reprise ici. Suivez le
> [README du dépôt](https://github.com/slemeur91/CoverAutomatic#installation), puis revenez à cette page.

![En-tête du panneau : soleil, température extérieure, météo, ensoleillement, scénario actif et interrupteur général](images/entete.png)

## Sommaire

| Page | Ce que vous y trouvez |
|------|-----------------------|
| [Volets et façades](Volets-et-facades) | Ajouter les volets, remplir leur fiche, décrire les façades de la maison |
| [Règles et conditions](Regles-et-conditions) | Écrire une règle, comprendre la priorité, toutes les conditions disponibles |
| [Règle de sécurité](Regle-de-securite) | Les règles qui agissent même en pause ou en manuel (alarme incendie…) |
| [Scénarios](Scenarios) | Changer de jeu de règles d'un geste : Été, Hiver, Vacances… |
| [Fenêtres : verrouillage et aération](Fenetres) | Ne jamais fermer un volet sur une fenêtre ouverte, garder un passage d'air |
| [Soleil et températures](Soleil-et-temperatures) | « Soleil sur la façade », profils A et B (été / hiver), consignes froide et chaude, fort ensoleillement |
| [Protection vent](Protection-vent) | Mettre tous les volets à l'abri au-delà d'un seuil de vent |
| [Pause et commande manuelle](Pause-et-commande-manuelle) | Ce qui se passe quand vous bougez un volet à la main |
| [Paramètres](Parametres) | Le menu Paramètres, item par item |
| [Carte et entités](Carte-et-entites) | La carte de tableau de bord, les entités créées, les services |
| [Journal](Journal) | Savoir pourquoi un volet a bougé, ou pas |
| [Sauvegarde](Sauvegarde) | Exporter et importer toute la configuration |
| [Dépannage](Depannage) | Les situations courantes, symptôme par symptôme |

## Premiers pas

1. **Volets** – ajoutez vos entités `cover`. → [Volets et façades](Volets-et-facades)
2. **Façades** – créez une façade par orientation et rattachez-y les volets.
3. **Paramètres › Capteurs** – choisissez au moins le capteur de température extérieure. → [Paramètres](Parametres)
4. **Règles** – commencez par deux règles : « ouvrir le jour » et, tout en bas, « fermer » sans condition horaire
   pour la nuit. → [Règles et conditions](Regles-et-conditions)
5. Regardez le **Journal** pendant une journée, puis affinez. → [Journal](Journal)

## Comment le moteur décide

À chaque cycle (toutes les 10 secondes, tout de suite quand une entité surveillée change, et à l'heure exacte où une
condition horaire, le changement de jour ou une durée de stabilité peut changer), CoverAutomatic regarde
chaque volet dans cet ordre. Le premier cas qui s'applique l'emporte.

| Ordre | Statut du volet | Ce qui se passe |
|-------|-----------------|-----------------|
| 1 | **Verrouillé** | Fenêtre ouverte : aucune règle ne bouge le volet, pas même une règle de sécurité |
| 2 | **Protection vent** | Vent au-dessus du seuil : position de protection ; seules les règles de sécurité agissent |
| 3 | **Aération** | Fenêtre basculée : les règles s'appliquent, mais jamais plus bas que la position d'aération |
| 4 | **En pause** | Commande manuelle récente : seules les règles de sécurité agissent |
| 5 | **Auto** | La règle remplie la plus haute dans la liste donne la position |
| 6 | **Manuel** | Automatisation du volet coupée : seules les règles de sécurité agissent |

Dans les 120 secondes qui suivent le démarrage de Home Assistant, aucun volet n'est commandé : les capteurs n'ont pas
encore tous remonté leurs valeurs. De même, dès que Home Assistant commence à s'arrêter, plus aucun volet n'est commandé.

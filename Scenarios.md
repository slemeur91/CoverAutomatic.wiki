# Scénarios

## À quoi ça sert

Un scénario est un **jeu de règles**. En changer d'un geste remplace tout le comportement de la maison : on ne veut
pas les mêmes règles en été, en hiver, en vacances ou pendant un film.

## Comment ça marche

- **Un seul scénario est actif** à la fois. Il est affiché dans l'en-tête du panneau.
- Une règle n'est évaluée que si elle **appartient** au scénario actif et n'y est **pas désactivée**.
- L'appartenance se règle dans l'éditeur de la règle (case « Scénarios »). Une nouvelle règle appartient à tous les
  scénarios.
- L'interrupteur de l'onglet Scénarios est un réglage plus léger : il coupe une règle **dans ce scénario seulement**,
  sans toucher à son appartenance.
- L'ordre de priorité est le même dans tous les scénarios : c'est celui de l'onglet Règles.

À la première installation, six scénarios sont créés : **Quotidien** (actif), **Été**, **Hiver**, **Vacances**,
**Cinéma** et **Manuel**. Ils sont vides de sens tant que vous n'avez pas réparti vos règles ; vous pouvez les
renommer, les supprimer ou en créer d'autres.

## L'onglet Scénarios

![Onglet Scénarios : une carte par scénario avec ses règles](images/scenarios.png)

| Élément | Rôle |
|---------|------|
| Cadre vert et badge **Actif** | Scénario en cours |
| Activer | Rend ce scénario actif tout de suite |
| Modifier | Change le nom et l'icône |
| Supprimer | Supprime le scénario ; les règles ne sont pas supprimées |
| Liste des règles | Règles qui appartiennent au scénario, dans l'ordre de priorité |
| Barres de temps | Heures du jour où s'applique chaque règle qui a une condition d'heure ou de soleil. Barre pâle : cela dépend aussi des volets ou des autres conditions. Barre hachurée : règle désactivée. Trait rouge : maintenant |
| Interrupteur d'une règle | Coupe la règle dans ce scénario uniquement |
| « désactivée dans Règles » | La règle est coupée dans l'onglet Règles : elle ne s'applique nulle part, quel que soit l'interrupteur |

## Réglages d'un scénario

| Réglage | Effet |
|---------|-------|
| Nom | Nom affiché dans le panneau, la carte et l'entité de sélection |
| Icône | Icône proposée, ou **Icône MDI personnalisée** : un nom du type `mdi:lightbulb` |

## Changer de scénario

| Moyen | Détail |
|-------|--------|
| Panneau | Bouton **Activer** de l'onglet Scénarios. Le badge de l'en-tête rappelle le scénario actif |
| Carte | Liste déroulante « Scénario » de la [carte](Carte-et-entites) |
| Entité | `select` **Scénario** de l'appareil CoverAutomatic |
| Service | `cover_automatic.set_scenario` avec l'identifiant du scénario |

```yaml
action: cover_automatic.set_scenario
data:
  scenario: summer
```

Les identifiants des scénarios d'origine sont `everyday`, `summer`, `winter`, `vacation`, `cinema` et `manual`.

## Exemple

Passer seul de l'hiver à l'été, avec trois règles réparties ainsi :

| Règle | Quotidien | Été | Hiver |
|-------|-----------|-----|-------|
| Fermer en été bas (soleil sur la façade → 0 %) | | ✔ | |
| Ouvrir en hiver si soleil (soleil sur la façade → 100 %) | | | ✔ |
| Fermer la nuit | ✔ | ✔ | ✔ |

Une automatisation Home Assistant choisit ensuite le scénario :

```yaml
triggers:
  - trigger: numeric_state
    entity_id: sensor.temperature_exterieure_moyenne_3_jours
    above: 20
actions:
  - action: cover_automatic.set_scenario
    data:
      scenario: summer
```

Le scénario **Cinéma** de l'exemple peut ne contenir qu'une règle « fermer le salon », et **Manuel** aucune règle
ordinaire : les volets ne bougent alors plus que par vos commandes et par les règles de sécurité.

## Scénarios et profils de consignes

Chaque scénario peut aussi être rattaché au **profil A**, au **profil B** ou à aucun profil, dans
**Paramètres › Capteurs**. Le profil fixe les consignes de température et le comportement de « Soleil sur la façade »
pendant ce scénario : par exemple un comportement pour l'été, un autre pour l'hiver. Un scénario sans profil n'a pas
de consignes. Voir [Soleil et températures](Soleil-et-temperatures#les-profils-a-et-b).

## Voir aussi

- [Règles et conditions](Regles-et-conditions)
- [Règle de sécurité](Regle-de-securite)
- [Soleil et températures](Soleil-et-temperatures)

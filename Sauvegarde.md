# Sauvegarde

## À quoi ça sert

Garder une copie de toute votre configuration avant une modification importante, la restaurer après une erreur, ou
la transférer vers une autre installation de Home Assistant.

## Comment ça marche

Une sauvegarde contient **tout** : paramètres, volets, façades, règles et scénarios. Deux moyens existent, avec deux
formats différents.

| Moyen | Format | Où va le fichier | Usage |
|-------|--------|------------------|-------|
| Panneau, Paramètres › Sauvegarde | JSON | Téléchargé par votre navigateur | Sauvegarde manuelle |
| Services `export_config` / `import_config` | YAML | Dossier de configuration de Home Assistant | Sauvegarde automatisée |

L'import **remplace** la configuration entière ; il ne fusionne pas. Les appareils et entités sont recréés ou
supprimés pour correspondre au fichier importé, sans redémarrage.

Les sauvegardes complètes de Home Assistant contiennent déjà la configuration de CoverAutomatic. Ces exports
servent à revenir en arrière sur CoverAutomatic seul.

## Depuis le panneau

![Paramètres › Sauvegarde](images/parametres-sauvegarde.png)

| Bouton | Effet |
|--------|-------|
| Exporter la configuration | Télécharge la configuration en JSON. Si des réglages ont été modifiés sans être enregistrés, le panneau propose **Enregistrer et exporter** : sinon ils ne seraient pas dans le fichier |
| Importer la configuration | Demande un fichier JSON, puis une confirmation : « La configuration entière va être remplacée » |

Un fichier illisible ou trop volumineux est refusé avec un message, et la configuration actuelle n'est pas modifiée.

## Par les services

Les deux services demandent un compte **administrateur**.

| Service | Champ | Règle |
|---------|-------|-------|
| `cover_automatic.export_config` | `path`, facultatif | Fichier `.yaml` ou `.yml` placé dans le dossier `cover_automatic` du répertoire de configuration. Un chemin relatif y est résolu. Sans chemin : `cover_automatic/cover_automatic_backup.yaml` |
| `cover_automatic.import_config` | `path` | Fichier situé dans le répertoire de configuration de Home Assistant |

Ces limites sont volontaires : le service ne peut ni écraser un fichier de Home Assistant comme
`configuration.yaml`, ni lire un fichier hors du dossier de configuration.

## Exemple

Une sauvegarde chaque dimanche à 3 h, avec la date dans le nom du fichier :

```yaml
triggers:
  - trigger: time
    at: "03:00:00"
conditions:
  - condition: time
    weekday:
      - sun
actions:
  - action: cover_automatic.export_config
    data:
      path: "sauvegarde_{{ now().strftime('%Y-%m-%d') }}.yaml"
```

Les fichiers arrivent dans `/config/cover_automatic/`. Pour restaurer :

```yaml
action: cover_automatic.import_config
data:
  path: /config/cover_automatic/sauvegarde_2026-10-04.yaml
```

## Bonnes pratiques

- Exportez **avant** de réorganiser vos règles ou de changer la rotation de la maison.
- Joignez un export à tout signalement d'anomalie : voir [Dépannage](Depannage#signaler-une-anomalie).
- Un export contient les identifiants de vos entités et les noms de vos pièces. Relisez-le avant de le publier.

## Voir aussi

- [Paramètres › Sauvegarde](Parametres#sauvegarde)

# studio-videos

Plugin Claude Code pour créer des vidéos dans le style de ma chaîne.

## Installation

```
/plugin marketplace add sfalloudiene/studio-videos
/plugin install studio-videos@sfalloudiene-plugins
```

## Contenu

| Dossier | Rôle |
|---|---|
| `.claude-plugin/` | Manifeste du plugin + marketplace |
| `skills/` | Skills (ex. `creer-video`) |
| `commands/` | Commandes slash (ex. `/nouvelle-video <sujet>`) |
| `agents/` | Sous-agents (à venir) |
| `hooks/hooks.json` | Hooks (à venir) |
| `scripts/` | Scripts appelés par les hooks (à venir) |

## Feuille de route
- [ ] Décrire précisément le style de la chaîne dans `skills/creer-video`
- [ ] Skills : script, titres, miniatures, montage, publication
- [ ] Hooks
- [ ] Agents spécialisés

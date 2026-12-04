# Traduction par IA

Markdown Preview Enhanced peut afficher l'aperçu d'une note traduite en chinois par le fournisseur d'IA de votre choix. La traduction prend la place du texte original dans l'aperçu ; le fichier lui-même n'est pas modifié.

## Mise en place

1. Définissez les paramètres `aiTranslationProvider` et `aiTranslationModel`, par exemple `openai` et `gpt-4o-mini`. Le fournisseur est un identifiant de la liste des fournisseurs de [`@earendil-works/pi-ai`](https://www.npmjs.com/package/@earendil-works/pi-ai), par exemple `openai`, `anthropic`, `deepseek`, `minimax-cn`, `google`, `groq`, `mistral`, `openrouter`, `xai` ou `zai`.
2. Exécutez `Markdown Preview Enhanced: Set AI Translation API Key` et saisissez la clé de ce fournisseur. La clé est conservée dans le stockage des secrets de VS Code, pas dans un fichier.

Rien n'est envoyé au fournisseur tant que vous ne traduisez pas une note.

## Traduire une note

Ouvrez l'aperçu d'une note, puis exécutez `Markdown Preview Enhanced: Translate Current Preview`, ou cliquez avec le bouton droit sur l'aperçu et choisissez `Translate`.

- La première traduction d'une note envoie tout le document en une seule requête. L'aperçu affiche la traduction pendant qu'elle arrive.
- Une traduction ultérieure n'envoie que les blocs qui ont changé depuis la précédente. Les blocs traduits sont mis en cache dans le dossier `ai-translation-cache/blocks` du [dossier de configuration global](config.md), pour le fournisseur et le modèle qui les ont traduits.
- La table des matières de l'aperçu est celle du document traduit. Les [exportations](html.md) écrivent le fichier original qui est sur le disque ; la traduction n'est pas exportée.
- Les requêtes sont écrites dans le canal de sortie `MPE AI Translation`.

Lorsque le paramètre `aiTranslationAutoUpdate` est activé, les blocs qui ont changé sont de nouveau traduits 3 secondes après l'arrêt de la frappe, pendant que l'aperçu affiche une traduction. Il est désactivé par défaut, afin qu'aucune requête ne soit faite sans votre action.

## Afficher l'original

Exécutez `Markdown Preview Enhanced: Show Original Translation`, ou cliquez avec le bouton droit sur l'aperçu et choisissez `Show Original`. Le bouton qui actualise l'aperçu met aussi fin à une traduction.

> La langue de la traduction est le chinois. Elle ne peut pas être modifiée.
>
> L'élément `Translate` du menu n'est pas affiché dans VS Code pour le Web.

[➔ Paramètres](settings.md)

# Mots d'expert

Un modèle de langage répond dans le registre où on lui parle. Avant une tâche dans un domaine que tu ne connais pas, Mots d'expert va chercher les mots, l'ordre de travail et les critères d'un professionnel, puis te rend ta demande réécrite, prête à coller dans une nouvelle conversation. Il ne fait pas la tâche à ta place : il prépare la demande.

Tu obtiens, en un écran :

- le nom que le métier donne à ce que tu veux ;
- cinq à sept mots qui changent la réponse, en face des tiens ;
- l'ordre de travail d'un professionnel, et où tu te situes ;
- ta demande réécrite ;
- ce qu'il te reste à décider.

Le skill est écrit en français et répond en français.

## Installer

Pour l'avoir dans tous tes projets :

```bash
npx skills add gaelcado/skills --skill mots-d-expert -g
```

Il faut Node.js. Tu peux aussi le demander à ton agent : « installe le skill mots-d-expert depuis gaelcado/skills avec skills.sh, en global ». Relance ensuite l'application pour qu'elle le voie.

## S'en servir

Appelle-le par son nom, puis dis ce que tu veux avec tes mots à toi. La façon de l'appeler dépend de l'agent (`$mots-d-expert` dans Codex et ChatGPT, `/mots-d-expert` dans Claude Code) :

```text
$mots-d-expert Je veux une petite vidéo de présentation de mon activité pour LinkedIn, un truc dynamique et pro. Je n'y connais rien en vidéo.
```

Ouvre ensuite une nouvelle conversation et colle la demande réécrite : la recherche et l'exécution ne se font pas dans la même conversation.

## Le déclencher sans le nommer

Codex ne montre à l'agent que le nom et l'emplacement des skills installés, pas leur description : sur une demande vague, le skill ne se déclenche donc pas de façon fiable tout seul. Pour qu'il passe en premier sans que tu y penses, ajoute cette ligne à ton `AGENTS.md` :

```markdown
- Avant une tâche dans un domaine que je ne connais pas (je le dis, ou j'emploie des mots vagues), utilise le skill `mots-d-expert` avant toute autre action.
```

Quand le dossier ouvert contient un `AGENTS.md`, le skill enregistre aussi chaque fiche dans `vocabulaire/<domaine>.md`, pour que tu la retrouves plus tard.

## Ce qu'il ne fait pas

- Il ne réalise pas la tâche, même si elle paraît simple une fois bien formulée.
- Il ne déroule pas de fiche quand ta demande emploie déjà les termes du métier.
- Il ne tranche pas une question de droit : il cite la source officielle.

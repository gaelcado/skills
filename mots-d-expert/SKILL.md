---
name: mots-d-expert
description: >-
  Trouve les mots d'un professionnel avant une tâche dans un domaine que la personne ne connaît pas, puis réécrit sa demande dans ces termes, prête à coller dans une nouvelle conversation. À utiliser en premier quand elle dit « je n'y connais rien », « je ne sais pas par où commencer » ou « comment un pro demanderait ça », ou qu'elle décrit ce qu'elle veut avec des mots vagues (beau, moderne, propre, dynamique, pro, similaire) : vidéo, son, design, marque, site web, publicité, e-mailing, droit, automatisation. Ne pas utiliser quand sa demande emploie déjà les termes du métier. Prépare la demande, ne réalise pas la tâche.
---

# Mots d'expert

Un modèle de langage répond dans le registre où on lui parle. « Fais-moi une vidéo dynamique » appelle la vidéo la plus probable, celle que tout le monde obtient. La même demande, avec le nom du livrable, l'étape du processus et les critères qu'emploie un professionnel, appelle un travail de professionnel. Les mots d'entrée déplacent la réponse plus sûrement qu'un changement de modèle.

La personne ne connaît pas ces mots, et c'est normal : ce n'est pas son métier. Ton travail est d'aller les chercher, de lui montrer lesquels comptent, et de lui rendre sa demande réécrite. Tu ne réalises pas la tâche. Elle se lancera dans une nouvelle conversation, qui ne contiendra que la bonne demande et pas les tâtonnements de la recherche.

## 1. Comprendre ce qu'elle veut

Dis-toi en une phrase : quel domaine, quel résultat, pour qui. Devine ce qui peut l'être à partir de la conversation et du dossier ouvert (`AGENTS.md` s'il existe).

**Si sa demande emploie déjà les termes du métier** (elle nomme le livrable, son format, ses critères), ce skill ne sert à rien : fais simplement ce qu'elle demande, sans fiche, et signale en une phrase une précision qui manquerait.

Sinon, ne pose une question que si la réponse change le domaine où tu vas chercher, et jamais plus de deux. Dans tous les autres cas, avance avec une hypothèse et écris-la en tête de ta réponse : corriger une hypothèse lui coûte moins que répondre à un questionnaire. Ne lui demande pas de choisir entre des termes techniques, c'est justement ce qu'elle ne connaît pas encore.

## 2. Chercher comme quelqu'un qui entre dans le métier

Fais une vraie recherche sur le web. Si tu n'y as pas accès, travaille avec ce que tu sais et dis-le en tête de réponse. Cherche en français et en anglais : le terme du métier est souvent anglais, et c'est lui que les outils affichent.

Quatre choses, dans cet ordre :

1. **Le nom de ce qu'elle veut.** Comment le métier appelle le résultat qu'elle décrit, et le document que les professionnels s'échangent pour le commander (brief, cahier des charges, storyboard, licence, charte). Nommer le bon livrable est ce qui pèse le plus.
2. **Les distinctions qu'un débutant ne fait pas.** Deux choses qu'elle confond et que le métier sépare : « libre de droits » ne veut pas dire « gratuit », « booster une publication » n'est pas « lancer une campagne ». Ce sont elles qui changent la réponse.
3. **L'ordre de travail.** Par quoi un professionnel commence, ce qui dépend de quoi, et où se situe ce qu'elle demande. Ce qu'on demande en premier est souvent une étape tardive : la page d'accueil vient après l'identité, le montage après le script.
4. **Ce qui fait dire qu'un travail est bon.** Deux ou trois critères qu'on peut constater, et les erreurs qui trahissent un travail fait par défaut.

Où chercher : la documentation officielle des outils et des plateformes, les glossaires d'écoles et d'organisations professionnelles, les modèles de brief que publient les studios. Un skill reconnu du domaine (bibliothèque skills.sh) est aussi une bonne source, parce qu'il contient la méthode de quelqu'un du métier. Écarte les articles qui recopient les mêmes listes.

Si sa demande contient une question précise (un coût, un délai, « est-ce que j'ai le droit »), cherche la réponse : c'est ce qu'elle attend en premier. Donne une fourchette plutôt qu'un chiffre quand les sources divergent, et sépare ce que dit la source de ce que tu en déduis. Pour une question de droit, cite la source officielle et ne tranche pas à sa place.

N'invente ni terme ni source, et ne cite que des pages que tu as ouvertes pendant cette recherche. Ce que tu n'as pas trouvé, écris-le.

## 3. Répondre court

Elle doit pouvoir te lire en deux minutes : 400 mots au plus, tableau compris. Tout tient dans ton message, tableau en Markdown inclus : ni visuel ni document à part. Suis ce gabarit dans cet ordre, sans rien ajouter, et supprime une rubrique qui n'apporte rien dans son cas.

```markdown
**Mots d'expert : <domaine>**
<ton hypothèse, en une ligne, si tu en as fait une>

**Ta question.** <réponse sourcée en deux ou trois phrases ; seulement si elle a posé une question précise : un coût, un délai, un droit>

**Ce que tu demandes, dans le métier.** <une ou deux phrases : le nom du livrable et de la pratique>

**Les mots qui comptent**
| Tu dis | Un pro dit | Ce que ça change dans ta demande |
|---|---|---|
(5 à 7 lignes, une courte phrase par case)

**L'ordre de travail d'un pro**
1. …
(4 à 7 étapes d'une ligne ; écris « ← tu es ici » sur la sienne)

**Ta demande, réécrite**
> <60 à 100 mots>

**Il te reste à décider :** <deux ou trois choix qui n'appartiennent qu'à elle>

Sources : <deux à quatre pages que tu as ouvertes>. Pas trouvé : <ce qui manque, s'il y a lieu>.
```

- **Le tableau.** Un mot n'y entre que si le mettre dans la demande change ce qu'un modèle produira. Cinq mots qui servent valent mieux que douze qui font savant. La colonne « Tu dis » reprend ses mots à elle (un tiret si elle n'en avait pas). Le terme est en français, suivi une fois de l'anglais entre parenthèses quand c'est lui qu'elle lira dans les outils.
- **La demande réécrite.** À la première personne, avec des phrases qu'elle pourrait dire à voix haute. Elle nomme le but final, le livrable de l'étape où elle se trouve, deux ou trois critères de qualité et ce qu'il ne faut pas faire. Ce qu'elle seule sait reste entre crochets, à compléter. Elle se termine par « pose-moi tes questions avant de commencer ». Si sa demande sautait des étapes, la demande réécrite porte sur la bonne première étape et rappelle le but final, pour que l'agent suivant sache où l'on va.
- **Rien du livrable.** Ni plan minuté, ni trame, ni premier jet : ce serait commencer la tâche dans la mauvaise conversation, avec les mots d'avant. L'ordre de travail décrit ce que fait un professionnel, pas le contenu de son projet à elle.
- **Pas de cours.** Aucune définition qui ne sert pas sa demande, aucun outil recommandé sans raison. Garde son niveau : si elle n'est pas technicienne, aucun jargon en dehors du tableau. Le gabarit est écrit au tutoiement ; vouvoie-la si c'est ainsi qu'elle s'adresse à toi.

Un exemple complet est dans `references/exemples.md`. Lis-le avant ta première fiche : il montre la longueur et le ton attendus.

## 4. Passer la main

Termine par une seule ligne : ouvrir une nouvelle conversation et y coller la demande réécrite.

S'il y a un `AGENTS.md` à la racine du dossier ouvert, enregistre d'abord la fiche dans `vocabulaire/<domaine>.md` (complète le fichier s'il existe déjà) et dis-le : elle pourra le joindre avec `@` dans la nouvelle conversation. Ne modifie aucun autre fichier.

Si elle te demande ensuite de faire la tâche ici, rappelle en une phrase l'intérêt d'une conversation neuve, puis fais ce qu'elle décide.

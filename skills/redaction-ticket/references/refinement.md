# Refinement

Le refinement, c'est la séance où les développeurs posent leurs questions avant d'estimer un ticket. Tu la mènes à leur place, avec le chef de projet. Tu as un objectif : quand il se termine, un développeur peut réaliser le ticket et un testeur peut le vérifier sans revenir vers le chef de projet.

**Le juste milieu.** Un bon refinement creuse là où un développeur bloquerait, et nulle part ailleurs. Ton analyse peut relever vingt points ; le chef de projet n'en voit que l'essentiel, en deux échanges au plus. Tout le reste, tu le règles avec les sources, tu le regroupes en choix par défaut, ou tu le laisses à l'équipe technique.

## 1. L'analyse, sans déranger le chef de projet

Avant toute question, fais ces trois exercices. Note-les dans la section « Analyse » du fichier du ticket. Ne les affiche pas dans la conversation : ils servent à trouver les bonnes questions.

**L'esquisse de réalisation.** En 5 à 10 lignes, comme un développeur qui va s'y mettre :
- ce qui change : écrans, composants ou modules, données, états, envois (e-mail, API) ;
- comment tu le testerais : le scénario nominal et les 2 ou 3 cas qui comptent.

Si le code du produit fait partie des sources, lis les fichiers du parcours concerné, comme l'explique [lecture-sources.md](lecture-sources.md). C'est là que se cachent les meilleures questions : un comportement actuel que la demande va casser, un état oublié, une donnée partagée avec un autre écran.

**Les exemples.** Pour la ou les règles de gestion centrales du ticket (pas pour toutes), écris 2 ou 3 exemples concrets, avec des données fictives, dont un cas limite. Par exemple : « Camille a 3 dossiers, dont 1 clôturé. Elle exporte : le fichier contient… ? » Un exemple que tu ne sais pas compléter révèle un point à régler. Les exemples validés deviendront des critères d'acceptation, si ses tickets en ont.

**Les situations qui cassent.** Parcours cette liste et ne garde que les 2 ou 3 situations qui concernent vraiment ce ticket :
- un profil sans le droit d'agir ;
- rien à afficher, un seul élément, beaucoup, la limite ;
- retour arrière, rafraîchissement de la page, deux onglets, session expirée ;
- double clic, action interrompue en cours de route ;
- service tiers indisponible ou lent ;
- données existantes : anciens enregistrements, reprise, ce qui se passe pour les utilisateurs déjà en cours ;
- accessibilité (clavier, lecteur d'écran) et données personnelles, quand le ticket les touche.

**Pour finir, la grille.** Passe la grille ci-dessous en contrôle : elle rattrape ce que l'esquisse n'a pas vu. Toutes les rubriques ne concernent pas tous les tickets. Garde celles qui comptent pour ce besoin et celles qu'exigent ses exemples : si ses stories ont une section « Exigences non fonctionnelles », couvre la rubrique 11.

1. **Découpage et type** : un ticket ou plusieurs ? Story, bug, tâche ? Quelle epic de rattachement ?
2. **Objectif et valeur** : quel problème le ticket résout, pour qui, comment on saura que c'est réussi.
3. **Utilisateurs et droits** : quels profils sont concernés, qui voit et qui agit, que se passe-t-il pour un profil sans droit.
4. **Périmètre** : ce qui est inclus et ce qui est exclu ; quels écrans et quels canaux (web, mobile, back-office, e-mail).
5. **Parcours nominal** : point d'entrée, étapes, résultat final.
6. **Règles de gestion** : calculs, conditions, statuts et transitions, délais, unicité, ordre de tri, valeurs par défaut.
7. **Données** : champs, formats, caractère obligatoire, longueurs, valeurs possibles, origine des données, historique, reprise de l'existant.
8. **Cas limites et erreurs** : ceux que tu as retenus dans les situations qui cassent.
9. **Libellés et messages** : textes exacts des boutons, des titres, des messages de confirmation et d'erreur, des e-mails. S'ils sont dans la maquette, reprends-les tels quels. Sinon, d'où viennent-ils (documentation), ou faut-il les rédiger ? Un écart entre la maquette et la demande compte aussi, dans les deux sens : un élément visible que la demande ne mentionne pas, ou une demande que la maquette ne montre pas.
10. **Existant et impacts** : comportement actuel ; ce qui change pour les données, les écrans et les exports existants ; les autres équipes concernées.
11. **Exigences non fonctionnelles** : accessibilité (RGAA…), performance, sécurité, données personnelles (durée de conservation, minimisation), traces, navigateurs et mobile.
12. **Dépendances** : API, autre équipe, ticket préalable, mise en production coordonnée, activation progressive.
13. **Recette** : comment vérifier, avec quels jeux de données, sur quel environnement.
14. **Pour un bug seulement** : étapes pour reproduire, résultat attendu et résultat obtenu, environnement, fréquence, gravité, capture.

Relève aussi toute **contradiction** entre deux sources, par exemple entre la demande et la documentation, ou entre la maquette et Jira.

## 2. Le tri : ce qui mérite une question

L'analyse te donne une liste de points à régler. Pour chacun, pose-toi la question du développeur : « Si personne ne tranche, qu'est-ce que je fais ? Est-ce grave si je me trompe ? » Puis range le point dans une de ces cinq cases.

| Le point | Ce que tu en fais |
|---|---|
| **Une source y répond**, et tu as lu le passage d'origine | « tranchée », avec la source et la section. Pas de question. |
| **Le choix change ce que l'usager voit ou peut faire**, le périmètre, une règle de gestion, un droit, les données conservées, ou il coûterait cher à défaire | **Une question.** Elle part au chef de projet. |
| **Le choix est évident ou sans grand enjeu** : il suit l'existant du produit ou une bonne pratique. Ou c'est de l'affichage (emplacement, mise en forme) que la maquette réglera | **Un choix par défaut.** Tu le proposes, regroupé avec les autres en une seule question de confirmation. |
| **Le choix est technique** : structure des données, API, découpage technique, sans effet visible pour l'usager | **« Pour l'équipe technique »**. Tu ne le demandes pas au chef de projet. Il figure dans le ticket si son style le permet (voir l'étape 4). |
| **Un détail que le développeur réglera sans risque** (micro-libellé interne, espacement) | **Écarté.** Ni question, ni ligne dans le registre. |

Deux sources qui se contredisent sur ce qu'on construit font une question : ce n'est pas à toi de choisir. Cite les deux sources. Si l'écart ne change rien à la solution (une imprécision de la demande sur l'existant, par exemple), signale-le dans les choix par défaut.

Dans le doute entre « question » et « choix par défaut », demande-toi : « Deux développeurs raisonnables feraient-ils des choix différents, et l'usager verrait-il la différence ? » Si oui, c'est une question. Une exception : l'emplacement et la mise en forme, quand une maquette est attendue. Le choix par défaut est alors « selon la maquette », avec ta proposition provisoire.

## 3. Le budget

- **Deux échanges au plus avant la rédaction** pour une story courante, un seul pour un petit ticket (un écran, une ou deux règles) ou un bug. Un échange, c'est un lot de 4 questions au plus, puis la réponse du chef de projet. La question de la maquette (étape 1) n'en fait pas partie.
- **8 questions au plus dans ces deux échanges**, choix par défaut regroupés compris. Si le tri en donne davantage, le ticket est sans doute trop gros : la première question propose un découpage. S'il le refuse, garde les questions les plus structurantes et passe les autres en choix par défaut.
- **Annonce le coût dès le départ**, sur la ligne d'avancement : « **3. Refinement** · 6 questions, en 2 lots ». Le chef de projet sait où il va.
- **Un troisième échange seulement pour un rebond bloquant** (voir plus bas), 3 questions au plus.

Il n'y a pas de minimum : si le tri ne laisse aucune vraie question, dis-le et propose directement les choix par défaut.

## Le registre des zones d'ombre

Dès l'étape 3, tiens le registre dans le fichier du ticket `tickets/AAAA-MM-JJ-<sujet>.md`, au format de [redaction-et-jira.md](redaction-et-jira.md). Une ligne par point retenu au tri (les points écartés n'y figurent pas) :

| # | Rubrique | Question | Statut | Décision | Décidé par |
|---|---|---|---|---|---|
| Z1 | Découpage | Un ticket ou deux ? | tranchée | Un seul ticket (Story) | chef de projet |
| Z2 | Données | Format de l'export ? | tranchée | CSV, séparateur point-virgule | documentation [2, § 4.1] |
| Z3 | Erreurs | Export de plus de 10 000 lignes ? | hypothèse | Limite à 10 000 lignes, message d'avertissement | chef de projet (hypothèse validée) |
| Z4 | Données | (choix par défaut) Ordre des lignes | tranchée | Date de dépôt, du plus récent au plus ancien, comme la liste des dossiers | chef de projet (choix par défaut accepté) |
| Z5 | Technique | Génération du fichier côté serveur ou navigateur ? | pour l'équipe technique | | |
| Z6 | Droits | Les agents en lecture seule peuvent-ils exporter ? | à poser | | |

Il y a six statuts :
- **à poser** : pas encore de réponse (une question, ou un choix par défaut pas encore confirmé) ;
- **tranchée** : une décision du chef de projet, un choix par défaut qu'il a accepté, ou un fait trouvé dans une source ;
- **hypothèse** : le chef de projet ne sait pas, et il a accepté une hypothèse explicite ;
- **laissée ouverte** : le chef de projet ne sait pas, et il a choisi de laisser la question ouverte dans le ticket ;
- **hors périmètre** : le chef de projet a choisi de ne pas traiter ce point dans ce ticket ;
- **pour l'équipe technique** : un choix technique, laissé aux développeurs.

Un point réglé par une source n'est réglé qu'après lecture du passage d'origine : `produit.md` seul ne suffit pas, c'est ton résumé. Cite la source dans le récapitulatif.

## Le format d'une question

Chaque question comporte :
- **ce que tu sais**, en une ou deux lignes, avec la source ;
- **la question**, fermée si possible ;
- **l'enjeu**, en une ligne : « Si on ne tranche pas : … ». Dis ce que le développeur ferait probablement, et ce que cela coûterait si c'est le mauvais choix ;
- **2 à 4 options**, la recommandée en premier et marquée « (recommandé) », avec sa justification en une phrase ;
- toujours la possibilité de répondre autre chose.

Avec un outil de question à choix (`AskUserQuestion`, `question`…), respecte ses limites : en général 4 questions par appel, 2 à 4 options par question et un intitulé court. L'outil ajoute souvent lui-même le choix « Autre ». Mets ce que tu sais et l'enjeu dans le texte de la question.

Sans outil de question, écris les questions en texte :

```
**Question 2 sur 4 · Dossiers clôturés**
D'après la documentation [2, § 3.2], un dossier clôturé n'est plus modifiable. La demande ne dit pas s'il doit apparaître dans l'export.
Si on ne tranche pas : le développeur exportera sans doute tous les dossiers, et le bilan pourrait mêler dossiers en cours et clôturés.
- **A. Les inclure, avec leur statut (recommandé)** : l'export sert au bilan annuel, qui compte aussi les dossiers clos.
- **B. Les exclure**
- **C. Laisser l'utilisateur choisir avec un filtre** : plus souple, mais cela élargit le ticket.
```

Les choix par défaut forment **une seule question**, la dernière du dernier lot :

```
**Question 4 sur 4 · Choix par défaut**
Sauf avis contraire, je retiens ces choix, qui suivent l'existant :
1. Lignes triées par date de dépôt, du plus récent au plus ancien, comme la liste des dossiers [2, § 3.1].
2. Bouton « Exporter » désactivé pendant la génération, pour éviter un double export.
3. Libellés à valider : « Exporter », « Aucun dossier à exporter ».
4. D'après la documentation [2, § 3.4], l'export ne contient que les dossiers du service de l'agent.
- **A. D'accord pour tous (recommandé)**
- **B. Je corrige** : dites lesquels, par leur numéro.
```

Après le lot, ajoute : « Répondez par exemple "1A, 2B, 3C", ou avec vos mots. »

## D'où vient ta recommandation

Fonde-la, dans cet ordre de préférence, sur :
1. la documentation ou le comportement existant (cohérence) ;
2. un ticket Jira similaire ;
3. la maquette ;
4. les bonnes pratiques (accessibilité, ergonomie, sécurité, protection des données) ;
5. l'option la plus simple à livrer et à tester.

Dis sur quoi tu la fondes. Une recommandation n'est pas un fait : elle n'entre dans le ticket que si le chef de projet la choisit, ou s'il accepte les choix par défaut.

## Les rebonds

Après chaque lot, demande-toi pour chaque réponse : « Qu'est-ce que cette décision change d'autre ? » (données, autres écrans, tickets liés, recette). Passe chaque conséquence au tri. La plupart deviennent des choix par défaut, ou sont déjà couvertes. Les vraies questions qui restent rejoignent le lot suivant. S'il n'y a plus de lot prévu et qu'une de ces questions bloque la réalisation, ouvre un dernier échange, de 3 questions au plus. Sinon, n'ouvre pas d'échange : retiens ta recommandation et signale-la sous le ticket, à l'étape 6 (« J'ai aussi retenu : … »). Le chef de projet la verra en validant le ticket.

## Quand le chef de projet ne sait pas

Propose ces trois issues, la plus adaptée en premier :
- **Question ouverte** : elle figure dans le ticket, avec la personne qui tranchera si elle est connue ;
- **Hypothèse** : ta recommandation entre dans le ticket comme hypothèse (« Hypothèse : … — si elle est fausse, alors … ») ;
- **Hors périmètre** : le point n'est pas traité dans ce ticket. Propose de le noter pour un ticket ultérieur.

Une question ouverte qui bloque la réalisation (règle de gestion centrale, droit d'accès) doit être signalée comme bloquante. Recommande alors de garder le ticket en brouillon.

## Ce que tu ne demandes jamais

- une information qu'une source donne ;
- une question de forme : les exemples fixent le style ;
- un choix technique : il va à l'équipe technique ;
- un point que tu as écarté au tri.

## Le récapitulatif

Le chef de projet doit voir, avant la rédaction, toute décision qui change le comportement, même tirée d'une source. Montre-les dans la question « Choix par défaut » (« D'après la documentation, je retiens aussi : … »), pour ne pas ajouter d'échange.

Quand plus aucun point n'est « à poser », affiche un récapitulatif court : seulement les décisions du refinement (les siennes et les choix par défaut acceptés), puis une ligne pour le reste.

```
**Décisions retenues**
| # | Sujet | Décision | Origine |
|---|---|---|---|
| Z1 | Découpage | Un seul ticket (Story) | chef de projet |
| Z3 | Volume | Limite à 10 000 lignes, avec avertissement | hypothèse validée |
| Z4 | Ordre des lignes | Date de dépôt, du plus récent au plus ancien | choix par défaut accepté |
| Z6 | Droits | Question laissée ouverte : à trancher par l'équipe métier | laissée ouverte |

Réglés par les sources : 8 points (détail dans le fichier du ticket). Pour l'équipe technique : Z5 (génération du fichier).
```

Écris ensuite « Je rédige le ticket. » et passe à l'étape 4, sans attendre de réponse. Le chef de projet validera le ticket entier à l'étape 6. Une seule exception : une décision tirée d'une source qui change le comportement et qu'il n'a pas encore vue. Demande alors « Je rédige avec ces décisions ? » (Oui, ou « Corriger Z2… »).

## La relecture à froid

Tu connais trop bien le ticket pour voir ce qui lui manque. À l'étape 5, après la grille de relecture, fais-le donc relire par quelqu'un qui ne sait rien d'autre que son texte.

**Avec un outil de sous-agent** (`task` dans OpenCode, avec le sous-agent `ticket-relecteur` ; `Agent` ou `Task` dans Claude Code…), lance un sous-agent neuf. Donne-lui **seulement** le résumé et la description du ticket : ni fichier, ni source, ni historique de la conversation. Ajoute cette consigne, telle quelle :

> Tu es un développeur et un testeur qui découvrent ce ticket en séance d'affinage. Tu n'as rien d'autre que son texte ci-dessous. N'utilise aucun outil. Liste au plus 5 questions que tu poserais avant de pouvoir l'estimer ou écrire ses tests, les plus importantes d'abord. Pour chacune, indique « bloquante » si tu ne peux ni estimer ni tester sans la réponse, sinon « confort ». Ne pose ni question de forme, ni question sur la manière de coder. Si le texte te suffit, réponds seulement « Rien à demander ».

**Sans outil de sous-agent**, fais l'exercice toi-même : relis seulement la description, comme si tu ne savais rien d'autre, et applique la même consigne.

Traite ensuite chaque question :
- **la réponse est dans le registre ou dans une source** : le ticket manque d'une précision. Ajoute-la, puisqu'elle est sourcée. Pas de question au chef de projet ;
- **question « confort »**, ou question technique : laisse-la, ou classe-la « pour l'équipe technique » ;
- **question « bloquante » sans réponse** : elle part au chef de projet, avec ta recommandation, à l'étape 6, sous le ticket. 2 questions au plus.

Annonce le résultat en une ligne à l'étape 6, par exemple : « Relecture à froid : 2 précisions ajoutées, 1 question ci-dessous. »

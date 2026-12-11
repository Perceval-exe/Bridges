# Journal des versions

Une version est publiée chaque lundi à 7 h. Chaque version est signée « Developer ID » et notarisée par Apple ; l'application
propose elle-même son installation.

## 0.33.6 — 11 décembre 2026

- **Arrivée sur une PR, sur une colonne** : le ticket, la maquette (un point vert quand elle est liée) et le brief, écrit seul à l'ouverture puis gardé. Un seul bouton, « Commencer la review ».
- **Liste des reviews, simplifiée** : une demande de review par ligne, avec seulement ce que GitHub sait.
- **Pendant la review** : un chargement dit ce qui se fait, étape par étape.
- **Le commentaire de review est le résultat** : toujours à jour à droite, il s'ajuste en discutant avec Claude à gauche. Le brief reste dans son onglet, régénérable.
- **Précédents retours** : rappelés sur un fond coloré quand la PR a déjà été relue.
- **Envoi** : « Envoyer sur GitHub » ouvre la PR avec le commentaire rempli, à relire et à envoyer ; l'état de l'envoi reste visible. « Relancer la review » demande confirmation.
- **Finitions** : alignements, espacement entre les parties du commentaire, numéros alignés, captures cadrées à leurs proportions.

## 0.33.5 — 29 novembre 2026

- **Revue design, d'une seule conversation** : « Commencer la review » résume le ticket, teste dans le navigateur et rend un retour complet, sans étapes ni boutons entre les deux. Les retours s'ajustent en répondant.
- **GitHub rempli à la fin** : « on est bon » ouvre la page de la PR avec le commentaire de review rempli, à relire et à envoyer. Bridges n'envoie rien.
- **Retours plus utiles** : bloquant, écarts par carte (l'attendu, puis l'actuel), états, mobile, comportement, textes ; les tours précédents et les réponses du dev sont pris en compte.
- **Arrivée sur une PR** : chaque ligne dit son contenu (titre du ticket, écran Figma, adresse de test, dernier message).
- **Notes** : celles prises pendant les tests entrent toujours dans le retour.
- **Textes de Claude** : le gras et le code s'affichent.

## 0.33.4 — 29 novembre 2026

- **Plusieurs comptes GitHub** : un clic sur le nom, en bas à gauche, passe d'un compte à l'autre (aussi dans les réglages et avec ⌘K). Chaque compte garde ses listes, ses notifications et son équipe ; le compte du Terminal ne change pas.
- **Ajouter un compte** : la connexion se fait dans le navigateur, puis Bridges passe au nouveau compte.
- **Claude** : ses lectures et les reviews en attente passent par le compte choisi, jamais par un autre.

## 0.33.3 — 29 novembre 2026

- **Adresses trouvées seules** : la version de test et son back office viennent de la PR (tableau du robot de déploiement compris) ou du ticket. Plus rien à coller pour commencer ; sans adresse, Claude la cherche en lisant le ticket.
- **Back office** : Claude peut l'ouvrir pendant la revue. Y regarder est permis ; il a pour consigne de demander avant d'y modifier quoi que ce soit.
- **Maquette** : elle est aussi cherchée dans le ticket lié, même absent des listes. Quand aucune n'est citée, Claude le dit et contrôle d'après le ticket.
- **Dernier commentaire** : le texte seul, sans balises ni images.
- **Version de test endormie** : Claude a pour consigne d'attendre et de recharger avant de conclure.
- **Champs** : les textes d'exemple sont en gris.

## 0.33.2 — 29 novembre 2026

- **Arrivée sur une PR, allégée** : le contexte devient une liste de lignes à ouvrir (ticket, maquette, review précédente, dernier commentaire), et « Commencer la revue » est le seul bouton. Le texte du ticket n'est plus répété : Claude le résume au premier temps.
- **Revue en direct** : la conversation occupe toute la largeur.

## 0.33.1 — 29 novembre 2026

- **Arrivée sur une PR** : la même structure que la revue en direct. Le ticket se lit à droite, son contexte à gauche (ticket, maquette, review précédente, dernier commentaire), et « Commencer la revue » est au même endroit que les gestes suivants. Les reviews précédentes restent accessibles avec « Consulter ».

## 0.33.0 — 29 novembre 2026

- **Revue en direct** : une seule conversation, du ticket à la review. Claude résume le ticket, conduit la version de test dans le navigateur (Chrome ou Brave, avec l'extension Claude in Chrome) en disant ce qu'il voit, fait le bilan, puis prépare la review. Les contrôles restent affichés à gauche.
- **Connexion nécessaire** : quand la version de test est protégée, Claude s'arrête et la revue reprend une fois la connexion faite dans le navigateur.
- **Notes à la volée** : écrites ou dictées pendant le test, elles attendent le bilan.
- **Largeurs réelles** : Bridges règle la fenêtre du navigateur, jusqu'à 390 px, et lui rend sa taille à la fin. macOS demande une fois l'autorisation.
- **Rien n'est publié** : Claude reste sur la version de test, et le texte de la review se colle et s'envoie sur GitHub.
- **Figma et GitHub** : Linear est retiré, ainsi que GitLab et Jira, qui étaient annoncés.
- **Mes issues** : « Attendent ma réponse » remplace « À moi de jouer ».

## 0.32.0 — 22 novembre 2026

- **Nouveaux noms de sections** : « Mes issues » remplace « Mes demandes », « Anomalies » remplace « Maquettes manquantes », « Fusion de branche » remplace « Branches de travail ».
- **Traductions** : deux libellés manquaient en anglais.

## 0.31.0 — 22 novembre 2026

- **Une hiérarchie claire sur tous les écrans** : comme la revue design, la colonne de gauche commence par la carte « En bref » (une phrase, « Actualiser le contexte »), puis les liens principaux en boutons, puis des faits étiquetés (une ligne en gras, une ligne de détail), et enfin le texte détaillé et le fil.
- **Branches de travail** remplace « Branches » et « Branches Figma ».
- **Noms identiques partout** : la branche Figma à créer reprend exactement le titre du ticket (« #131 Vue salle : maquette des filtres combinés »), dans À livrer comme dans Maquettes manquantes.
- **Agents** a sa propre entrée dans la barre latérale, sous Claude.
- **Réglages** : Accessibilité passe en lignes alignées sur les autres onglets (menus pour le contraste et la taille du texte) ; Données tient en trois lignes et renvoie à l'aide du site pour le détail.

## 0.30.0 — 22 novembre 2026

- **Même mise en page partout** : comme la revue design, le contexte occupe un tiers à gauche et l'action deux tiers à droite, séparation réglable (double-clic pour revenir au tiers). « Ce qu'on attend de moi » passe en tête de la colonne d'action, au-dessus de la rédaction.
- **À livrer** : la demande, ce qui s'est dit, les écrans Figma touchés et ce qui reste à clarifier ; à droite, ma livraison à cocher, la branche Figma (copier son nom, puis « Modifier avec Claude » une fois créée) et un commentaire au demandeur.
- **Maquettes manquantes** : ce qui se construit, ce qui le montre et l'urgence ; à droite, « Faut-il une maquette ? » (choix en vigueur coché, « Remettre à trier »), ce qu'il faut maquetter, la branche Figma et un message au dev. La liste tient en trois groupes, le reste replié dans « Sans doute pas besoin de maquette ».
- **Branches Figma** : le verdict, ce qui a bougé sur le principal, ce qui change et les points d'attention ; à droite, avant de merger : le périmètre, ce qu'il faut regarder, « Valider le design » et « Merger dans Figma », puis un message au dev.
- **Mode démo** : un vrai fil et une réponse à vérifier pour chaque exemple (#131, #160, branche #120) ; seules les conversations d'exemple s'affichent, jamais les vraies.
- **Wording** : notifications « me mentionne dans », « me confie », « demande une revue design sur » ; « Revue design » dans les discussions de Claude.

## 0.29.0 — 22 novembre 2026

- **Mentions repensées** : la mention en grand, puis trois résumés de Claude dans l'ordre de lecture : le sujet du ticket, ce qui s'est dit, ce qu'on attend de moi (questions, décisions, échéance). À droite, la réponse : dictée, vérifiée par Claude face au fil, puis « Copier et ouvrir GitHub » (le ticket s'ouvre sur le commentaire, à coller et publier). Statuts « À répondre », « Réponse en cours », « Copiée, à publier », « Répondu ».
- **« Mes demandes »** remplace « Créés par moi » : les tickets rédigés, groupés par qui doit agir. « À moi de jouer » en tête (PR à relire, commentaire sans réponse), puis en cours et pas démarrées ; « Sans nouvelles depuis N j » quand rien ne bouge. Le détail montre les étapes, le planning, la PR qui attend ma revue design (« Ouvrir la revue design »), où en est le ticket, ce qui a bougé, ce qu'on attend de moi, et un commentaire à rédiger sur le même principe que les mentions.
- **« À livrer »** remplace « Assignés à moi ».
- **Réglages épurés** : une ligne par réglage, nom et aide d'une ligne à gauche, contrôle à droite. Menus déroulants pour l'apparence, la langue, la synchronisation et les outils ; jetons Figma et Linear repliés une fois enregistrés (« Retirer », « Remplacer ») ; textes raccourcis ; « Relancer l'accueil » reste dans la palette de commandes.

## 0.28.0 — 22 novembre 2026

- **Figma ne bouge plus au clic** : choisir « Code » sur un écart consigne seulement la décision. La maquette se met à jour depuis la synthèse, avec « Mettre la maquette à jour », en une seule fois pour tous les écarts concernés. Claude travaille dans une branche et demande confirmation avant de toucher le fichier principal. « Arrêter » interrompt la mise à jour.
- **Écarts tranchés repliés** : un écart consigné se réduit à une ligne (nom et décision), sous les écarts à traiter. « Revoir » le déplie, « Replier » le referme.
- **Comparer en grand** : la maquette et la version de test s'ouvrent en grand, côte à côte ou superposées, avec un curseur pour passer de l'une à l'autre.
- **Relevé allégé** : les valeurs « maquette » et « PR » passent en légende sous chaque aperçu. Le mode d'emploi ne s'affiche que tant que rien n'est tranché, puis reste dans l'infobulle du titre. Les raccourcis ⌥⌘F, ⌥⌘C et ⌥⌘X sont rappelés dans les infobulles plutôt que sur la carte.
- **Liste par avancement** : « Revue entamée », « À relire », puis « Envoyées ».
- **Décisions appliquées d'office** : un écart qui suit une décision prise en amont est conforme, sans rien à trancher. La colonne de contexte ne garde que les décisions qui n'expliquent aucun écart.
- **Mode démo** : les composants d'exemple sont redessinés comme une vraie interface sombre (tuile avec tendance de la dernière heure, légende graduée, état d'erreur complet). La pastille « Retenue » passe sous l'aperçu.

## 0.27.0 — 22 novembre 2026

- **Re-review après correction** : une nouvelle review repart de la précédente. « Depuis la review du 21 nov. » résume ce qui a changé (corrigés, nouveaux, restants). Les écarts corrigés par le dev apparaissent barrés avec « Corrigé », les nouveaux portent la pastille « Nouveau », et les décisions déjà prises sont gardées. La synthèse ajoute « Corrigé depuis la review précédente ».
- **Après « Envoyer »** : la synthèse et la liste indiquent « Envoyée, à valider sur GitHub », puis « Review publiée » une fois validée, puis « Modifiée depuis ma review » quand la PR bouge ensuite.
- **La liste à grande échelle** : chaque PR montre où en est sa revue design (« 3 écarts à traiter », « Synthèse prête »…). Le menu « Affichage » filtre par dépôt et peut faire passer en premier ce qui n'attend plus que le design pour être fusionné.
- **Trancher vite** : l'écart à traiter suivant est souligné. ⌥⌘F l'aligne sur Figma, ⌥⌘C sur le code, ⌥⌘X l'ignore, et l'écart suivant vient sous les yeux. Pas de raccourci à une seule touche : une lettre tapée hors d'un champ ne tranche jamais rien. « Aligner les N restants sur Figma » traite d'un coup tous les écarts restants, avec « Annuler ».
- **États manquants illustrés** : un état dessiné dans la maquette et absent de la PR montre l'écran Figma de cet état face à « Absent de la PR ».
- **Version retenue** : une pastille verte « Retenue » marque la version conservée une fois l'écart tranché. Le bouton des captures est centré sur l'en-tête du relevé.

## 0.26.0 — 22 novembre 2026

- **« Revue design »** remplace « Demandes de relecture » dans la barre latérale, la page et la palette de commandes, comme sur le site.
- **Comparaison des écarts** : la maquette et la version de test occupent toute la largeur de la carte, sans bordure, sur un canevas plus sombre tramé de points fins, comme dans Figma. Leurs noms passent dessous, centrés.
- **Relevé plus aéré** : plus d'espace entre les onglets et le relevé, entre l'en-tête et les écarts, et dans chaque carte.
- **Mode démo** : les composants d'exemple passent en vrai mode sombre, avec des surfaces presque noires et un seul accent ambre, à la place du dégradé de couleurs.

## 0.25.0 — 22 novembre 2026

- **Composant contre composant** : chaque écart vu sur la version de test montre côte à côte le calque Figma de l'élément et le gros plan de l'élément dans la PR, à la même échelle. Claude indique désormais le calque Figma de chaque écart. Bridges en demande le rendu à Figma et recadre lui-même la capture, sans jeton Claude de plus pour les images. Un clic ouvre la capture entière, annotée, ou le calque dans Figma.
- **« En bref » séparé de la review** : il ne vient plus que de « Actualiser le contexte » ; lancer la review ne le modifie plus.
- **Estimations en part de la session Claude** plutôt qu'en jetons, sous « Lancer la review », pendant l'analyse et dans l'alerte d'analyse coûteuse.
- **Mode démo : un seul cas complet par section.** La PR #214 couvre tous les états (écarts à traiter, consigné, aligné sur le code, ignoré, état absent, décision, issue). Elle cite le ticket Linear SUP-133 avec sa description, ses commentaires et son parent. Chaque écart a sa paire de composants d'exemple.

## 0.24.1 — 22 novembre 2026

- **Mode démo** : les autres remarques de la synthèse sont pré-remplies pour chaque PR d'exemple, si bien que « Vérifier » fonctionne partout. Les points relevés par Claude sont propres à chaque PR : ticket Linear ou GitHub contredit, règle du design system, personne à prévenir.

## 0.24.0 — 22 novembre 2026

- **Mode démo à l'échelle d'une grande équipe** : 12 demandes de relecture réparties sur quatre dépôts (app web, app mobile, design system, site), avec une dizaine de personnes (produit, dev, QA, sécurité). Chaque PR a ses commentaires et son résumé.
- **Linear dans la démo** : trois équipes Linear (Supervision, Design system, Mobile) à côté des tickets GitHub. Les PR qui citent un ticket Linear affichent « Voir le ticket DS-48 », avec sa description, ses commentaires, son lien Figma et son ticket parent, et leurs décisions citent le ticket Linear comme source.

## 0.23.0 — 22 novembre 2026

- **« Vérifier » remplace « Réagir »** : dans la synthèse, Claude confronte les autres remarques au ticket, à la maquette et aux PR en cours. Ses points s'affichent sous le texte, jamais dedans, avec deux décisions au plus : « Corriger ma remarque », qui montre la phrase réécrite à côté de l'ancienne barrée avant « Accepter » ou « Refuser », et « Ignorer ». « Créer une issue » s'y ajoute quand le point dépasse la PR. Plus de discussion dans les cartes : « Discuter » ouvre la conversation habituelle. Seul le texte écrit part.
- **Barre de la synthèse** : « Dicter » devient un vrai bouton, à gauche ; « Vérifier » puis « Envoyer » (anciennement « Préparer sur GitHub ») à droite.
- **Mode démo plus complet** : les PR d'exemple couvrent désormais chaque état. Le tableau des alertes a tout à trancher, avec une décision prise en route ; le bouton a des écarts consignés, dont un ignoré parce qu'il suit une décision ; la jauge n'a aucun écart ; le brouillon attend sa review. Chaque PR a ses commentaires.

## 0.22.0 — 22 novembre 2026

- **Claude simulé en mode démo** : chaque action de Claude fonctionne désormais en démo, avec ses étapes de chargement et un résultat vraisemblable, sans rien consommer ni rien envoyer. Cela couvre la review d'une PR, y compris celles qui n'en avaient pas, les cartes « Réagir », les réponses et « Intégrer au paragraphe », les issues détaillées, « Aligner sur le code », les aides sur les notes, les avis d'agents et les conversations, dont la réponse s'écrit mot à mot. Rien n'est enregistré : les vraies analyses reviennent à la sortie du mode démo.

## 0.21.1 — 22 novembre 2026

- **Correctif** : le haut de Réglages › À propos (icône, nom, version) est centré sur toute la largeur du panneau.

## 0.21.0 — 22 novembre 2026

- **Écarts à trancher** : plus aucun écart n'est aligné d'office sur Figma. Chacun démarre « À traiter » ; choisir Figma ou Code le passe à « Consigné », la carte s'efface et descend sous ceux qui restent. Un message confirme chaque décision, avec « Annuler ». Les onglets ne comptent plus que ce qui reste à traiter.
- **Synthèse** (anciennement « Relecture ») : les décisions sont mises en page d'elles-mêmes, écarts à corriger, écarts validés tels quels, suggestions retenues et issues à créer, chacune avec « Modifier ». Les autres remarques s'écrivent dessous, et « Préparer sur GitHub » envoie le tout.
- **Issues détaillées** : « Créer une issue » fait rédiger par Claude une issue complète (contexte, constat, proposition, parcours à valider, effets de bord, critères d'acceptation, questions ouvertes, liens), à relire dans la synthèse avant de l'ouvrir. Ce qui manque est noté « À préciser ».

## 0.20.2 — 21 novembre 2026

- **Correctif** : un retour à suivre s’ouvre désormais dans Linear quand la PR cite un ticket Linear, et dans GitHub sinon. Toujours pré-rempli, et rien n’est créé avant validation.

## 0.20.1 — 21 novembre 2026

- **Décisions relevées dans les commentaires** : Claude repère les arbitrages pris en route dans le ticket (GitHub ou Linear), son ticket parent et la PR, en ignorant les robots. Ils apparaissent dans un bloc « Décisions » de la colonne de contexte, avec leur auteur, leur date et leur source. Un écart qui suit une décision est marqué comme tel et n’est plus ajouté d’office à la relecture.
- « Voir le ticket » et « Voir la maquette » ne sont plus tronqués : ils passent l’un sous l’autre quand la place manque.

## 0.20.0 — 21 novembre 2026

- **Instrument Sans partout** : l’app adopte la police du site et du design system Figma. Elle est embarquée (licence libre OFL), et le réglage de taille du texte suit toujours.
- **Linear comme contexte des relectures** : dans Réglages › Outils, un nouveau bloc « Linear » accepte une clé en lecture seule. Quand une PR cite un ticket Linear (par exemple BRI-12 dans son titre ou sa branche), Bridges lit ce ticket, ses commentaires, ses liens et son ticket parent, et les donne à Claude pour préparer la relecture. La colonne de contexte propose « Voir le ticket BRI-12 », et « Voir la maquette » trouve aussi le lien Figma dans le ticket Linear. Bridges n’écrit jamais dans Linear.

## 0.19.0 — 21 novembre 2026

- **Outils au choix** : à la configuration, Bridges demande d'abord les outils de l'équipe (code sur GitHub, tickets sur GitHub, Figma, Claude), et chacun peut être passé. GitLab, Jira et Linear sont annoncés. Seules les étapes des outils retenus restent.
- **Réglages › Outils** (anciennement « Comptes ») : chaque outil s'ajoute ou se retire à tout moment. Ses sections disparaissent et la synchro ne l'interroge plus, sans toucher à ses connexions. Figma fonctionne même sans GitHub.
- **Sans Claude**, la relecture d'une PR s'écrit directement.

## 0.18.4 — 21 novembre 2026

- **Chrome au choix, à chaque review** : « Lancer la review » propose « Regarder la version de test dans Chrome », coché d'office seulement quand la PR publie une version de test. Les autres analyses (tickets, mentions, réactions de Claude dans la relecture) n'ouvrent plus jamais Chrome, qui ajoute environ 12 000 jetons à chaque étape. Sans Chrome, les captures annotées restent prises par Bridges. L'estimation affichée sous le bouton distingue les reviews avec et sans Chrome. Dans Réglages › Connecteurs, « Dans les analyses » devient « Dans les reviews ».

## 0.18.3 — 21 novembre 2026

- **Claude coûte 4 à 5 fois moins** : chaque appel ne charge plus que les outils dont Bridges se sert (lecture de GitHub, de Figma et des images), au lieu des vingt outils de Claude Code, dont les descriptions étaient renvoyées à chaque tour. Bridges lit lui-même la PR, ses commentaires, son diff, ses vérifications et le ticket avant d'appeler Claude, qui n'y passe plus un tour par lecture ; il est aussi invité à grouper ses lectures. Sur une préparation de relecture mesurée : 25 000 jetons au lieu de 123 000. Les estimations affichées avant de lancer une analyse repartent de zéro.

## 0.18.2 — 20 novembre 2026

- **Se déconnecter** : chaque compte Claude a son bouton « Se déconnecter », compte principal compris (avec confirmation : ce compte-là déconnecte aussi Claude Code dans le Terminal). La carte du compte indique s'il est connecté. « Retirer ce compte » déconnecte avant de retirer. Si le compte actif est déconnecté, Bridges passe sur un autre compte connecté.

## 0.18.1 — 20 novembre 2026

- **Écarts plus lisibles** : chaque écart respire davantage, et la maquette et la PR sont sur deux lignes étiquetées au lieu d'une longue phrase barrée. Même traitement pour les suggestions.
- **Plus de robots** : les commentaires des applications (déploiement, couverture, dépendances…) n'apparaissent plus dans « Dernier commentaire » ni dans « Ce qui a été dit », même quand leur nom ne porte pas « [bot] ».
- **Captures** : la version de test publiée par un robot de déploiement (Railway, Vercel, Netlify…) est transmise à Claude, et un écart lu dans le code peut désormais avoir sa capture. Quand il n'y en a pas, l'onglet Écarts dit pourquoi : pas de version de test, page protégée par une connexion, ou Claude in Chrome non autorisé dans les analyses.

## 0.18.0 — 20 novembre 2026

- **Relecture repensée** : un tiers pour le contexte, deux tiers pour la relecture (séparation réglable, double-clic pour revenir). À gauche, le résumé de Claude dans une carte avec « Actualiser le contexte », « Voir le ticket », « Voir la maquette » et le dernier commentaire d'un humain.
- **Lancer la review** : rien ne part sans le designer. Pendant que Claude relit, ses étapes réelles s'affichent (PR, ticket, maquette, écrans regardés), avec le temps et les jetons consommés, et « Arrêter » coupe tout de suite. « Rédiger sans Claude » reste possible.
- **Trois onglets** : Écarts, Suggestions, Relecture. La relecture est pré-remplie avec les écarts.
- **Aligner sur Figma ou sur le code** : chaque écart est dans la relecture (Figma fait référence). « Code » l'en retire et Claude met la maquette à jour dans Figma, dans une branche si possible, avec « Arrêter ».
- **Captures annotées** : un écart vu sur la version de test a sa capture, l'élément encadré et l'écart noté. « Captures de la PR » ouvre le dossier de la PR, supprimé quand elle est fusionnée ou fermée.
- **Cartes de Claude** : de vraies cartes sous les paragraphes, avec un champ pour échanger avec Claude. « Intégrer au paragraphe » propose le paragraphe réécrit, à accepter ou non. « Réagir » s'arrête à tout moment.
- **Issues** : une suggestion ou une carte qui dépasse la PR devient une issue à créer ; « Préparer sur GitHub » l'ouvre pré-remplie, à valider sur GitHub.
- **Préparer sur GitHub** : Claude met la relecture en forme dans la langue de l'équipe sur le dépôt, puis la review en attente est créée, avec les commentaires de ligne. Le menu « ··· » disparaît.

## 0.17.0 — 20 novembre 2026

- **Relecture avec Claude** : une PR se relit en deux moitiés. La séparation se fait glisser ; un double-clic revient au 50/50. À gauche, le contexte, qui défile seul : en bref, le ticket, les avis, ce qui a été dit (en entier), la maquette, ce qui se passe autour. À droite, deux onglets : « Écarts » (une liste à trier, aussi longue soit-elle) et « Ma relecture », sur toute la hauteur.
- **Écarts avec la maquette** : Claude relève seulement ce qui se vérifie (une taille, un espacement, un token, une variante, un état). Il précise si l'écart a été vu sur la version de test ou lu dans le code. Chaque écart se garde (il entre dans la relecture, marqué d'un point vert) ou s'écarte. Le relevé se lance à la main, comme la synchro ; la pastille passe à l'orange quand la PR a changé depuis.
- **Réagir** : Claude met en contexte ce qui est écrit ou dicté, en cartes sous les paragraphes. Exemples : une PR déjà en cours sur le même sujet et la personne à qui en parler, ou une remarque qui contredit le ticket ou la maquette, avec ce que changer d'avis impliquerait. « Adapter la maquette dans Figma » lui fait modifier le fichier. La relecture reste écrite par le designer.
- **Idées de Claude** : alternatives et conseils, repliés sous la relecture, à lire une fois les écarts triés. Chaque idée s'ajoute à la relecture d'un clic.
- **Préparer sur GitHub** : un écart gardé lu dans le code devient un commentaire sur sa ligne dans la review en attente. La mise en forme pour GitHub suit la langue de l'équipe sur le dépôt (anglais ou français), quelle que soit celle des notes.
- **Relevé automatique** (facultatif, Réglages › Claude) : à la première ouverture du matin (ou à 10 h si Bridges est déjà ouvert), puis à 14 h 30. Il concerne les PR qui attendent un avis et ont changé depuis le dernier relevé.
- **Maquettes en liens** : plus d'aperçu d'image, qui montrait souvent la couverture du fichier. À la place : le nom de l'écran et « Ouvrir dans Figma ».
- **Claude mieux rangé ailleurs** : sur un ticket, une mention ou une branche, la colonne de gauche sert à comprendre (Contexte, Analyse), celle de droite à agir (notes, Claude). Une seule entrée Claude dans la barre latérale (Discussions, Agents), et un seul libellé dans les menus : « Demander à Claude ».

## 0.16.1 — 20 novembre 2026

- **Nouvelle numérotation** : Bridges passe en 0.x. La version 1.0 viendra quand l'application sera aboutie ; d'ici là, chaque version avance d'un cran (0.17, 0.18…). Les versions précédentes sont renumérotées : la 1.16 devient la 0.16, et ainsi de suite.
- **Une installation en 1.x ne propose pas cette mise à jour** (elle croit avoir une version plus récente) : télécharger Bridges une seule fois depuis bridges.works. Les mises à jour suivantes redeviennent automatiques ; réglages, notes et comptes sont conservés.

## 0.16.0 — 20 novembre 2026

- **Bridges en anglais** : l'application parle français ou anglais (Réglages › Général › Langue, sinon celle de macOS). Claude répond dans la langue choisie, la démo existe dans les deux langues et les liens d'aide mènent au centre d'aide de la langue. Le journal des versions existe aussi en anglais.
- **Bridges agit** : dans une conversation, Claude copie un texte mis en forme dans le presse-papiers, ouvre un fichier ou un écran dans l'app Figma, remplit les notes « Ma relecture » et prépare une review en attente sur GitHub (résumé et commentaires de lignes). Rien n'est publié : la review reste visible du seul designer jusqu'à sa validation sur GitHub.
- **Modifier Figma** : avec le connecteur Figma de Claude Code, Claude modifie les fichiers à la demande dans toutes les conversations, de préférence dans une branche, et demande confirmation avant de toucher un fichier principal.
- **Relecture** : « Préparer sur GitHub » transforme les notes en review en attente ; « Copier et ouvrir la PR » reste dans le menu du bouton. Chaque réponse de Claude se copie d'un clic, et les liens Figma s'ouvrent dans l'app Figma.
- **Maquettes manquantes** (anciennement « Anomalies ») : les groupes disent ce qu'il y a à faire (Construit sans maquette, Maquette attendue, À trancher…). Sur chaque ticket à trancher, « Pas besoin de maquette » ou « Maquette nécessaire » ; la décision se reprend à tout moment. Les tickets sans aucun indice attendent à part.
- **Branches Figma** : plus d'aperçu ; le bouton Merger reste à droite, l'alerte « Mise à jour du principal » à sa gauche, et l'âge de la branche est dit dans sa description.
- **Listes** : la durée affichée sans légende passe dans la ligne de repères, avec ce qu'elle mesure (« mis à jour il y a 51 j », « demandée il y a 5 h »).

## 0.15.1 — 20 novembre 2026

- **Mode démo** : les données fictives suivent la refonte d'une application de supervision de data centers (carte thermique, tableau des alertes, jauges, tokens et composants du design system), comme les visuels de bridges.works.

## 0.15.0 — 20 novembre 2026

- **Ouverture** : l'application s'ouvre sur les demandes de relecture.

## 0.14.1 — 20 novembre 2026

- **Correctif** : ajustements d'affichage.

## 0.14.0 — 20 novembre 2026

- **Agents** : un agent porte l'étoile de Claude, dans la barre latérale, la palette, l'écran Agents et les analyses.
- **Correctif** : deux tickets dont la description avait la même longueur ne partagent plus leurs liens Figma.

## 0.13.0 — 20 novembre 2026

- **Anomalies plus justes** : la maquette d'un ticket est cherchée partout, et plus seulement dans le ticket : ses commentaires anciens, son ticket parent, la description, les commentaires et les avis de sa PR, les branches Figma dont le nom cite le ticket et les liens posés en mode Dev (avec l'autorisation « file_dev_resources:read » du jeton Figma). Les liens Figma écrits sans « https:// » ou sur embed.figma.com sont reconnus.
- **Seule l'interface nouvelle compte** : un ticket est une anomalie quand sa PR crée des écrans ou des composants, ou quand le ticket l'annonce (libellé de design, « nouvel écran », « ajouter un onglet », refonte). Un mot d'interface isolé passe en « À vérifier », une PR qui retouche l'existant en « Retouches de l'existant ». Une barre de recherche filtre l'écran.
- **États en toutes lettres** : dans les listes, les icônes d'état laissent place à un point de couleur suivi du mot (« PR ouverte », « En cours », « À démarrer », « Changements demandés », « Brouillon »). Vert, orange et rouge sont communs à toute l'application.
- **Barre latérale** : le bouton de repli passe à droite de « Bridges », en icône seule. La synchronisation montre une pastille verte, orange ou rouge, et la ligne pulse pendant la mise à jour. Les notifications affichent le nombre seul.
- **Listes plus lisibles** : l'intitulé d'un groupe colle à son contenu, les groupes se détachent nettement, et un filet ne sépare que les lignes d'un même groupe.
- **Correctif** : la bulle « Besoin d'aide ? » s'ouvre au-dessus du bouton ; sa pointe n'est plus tordue.

## 0.12.0 — 20 novembre 2026

- **Aide** : un centre d'aide en ligne, bridges.works/aide, s'ouvre depuis le menu Aide (⌘?), la palette de commandes, Réglages › À propos ou l'icône « ? » à côté des réglages, en bas de la barre latérale. Les retours s'y envoient sans inscription ; « Copier et écrire à l'assistance » joint le diagnostic à un e-mail prêt à compléter.
- **Accessibilité** : « Réduire la transparence » et « Différencier sans couleur » suivent macOS et se règlent dans Réglages › Accessibilité ; les pastilles d'état prennent alors une forme distincte (urgent, à traiter, prêt). Avec VoiceOver, les branches, les conversations et les résultats de la palette se lisent d'un bloc, les en-têtes de groupe sont des titres repliables, la séparation entre le contexte et les notes se règle aux flèches, et les messages de confirmation sont annoncés.
- **Textes** : les demandes d'accès au micro et à la dictée adoptent la formulation impersonnelle du reste de l'application.

## 0.11.0 — 19 novembre 2026

- **Correctif** : ajustements d'affichage.

## 0.10.0 — 19 novembre 2026

- **Textes sans tutoiement** : toute l'application adopte une formulation impersonnelle et professionnelle, sans « tu » ni
  « vous » : l'infinitif pour les actions (« Écrire à Claude… », « Se connecter »), des tournures nominales pour les états
  (« Notes enregistrées sur ce Mac à chaque frappe », « dev-alex attend un avis »). Les libellés à la première personne
  (« Ma relecture », « Assignés à moi ») sont conservés.
- **Claude** : les analyses, les conversations et l'aide sur les notes répondent dans le même registre. Les analyses déjà
  enregistrées gardent leur formulation jusqu'à leur prochaine relance.

## 0.9.0 — 19 novembre 2026

- **Barre latérale** : plus de compteurs à côté des entrées (le nombre reste dans l'infobulle). L'état de la
  synchronisation devient une ligne, entre « Usage » et « Replier la barre latérale », qui actualise d'un clic. La marque est
  alignée sur la barre du panneau.
- **Relectures** : « Règle le ticket » s'affiche au-dessus du nom du ticket, qui garde toute la largeur.
- **Textes** : l'en-tête des relectures passe à une formulation impersonnelle (« dev-alex attend un avis »).

## 0.8.0 — 19 novembre 2026

- **Détail d'un élément — contexte et notes côte à côte, à la largeur voulue** : la colonne des notes est toujours affichée
  (le bouton « Masquer mes notes » disparaît). Le filet qui la sépare du contexte se fait glisser pour donner plus de place à
  l'un ou à l'autre ; la largeur choisie est retenue, un double-clic rend la largeur d'origine.
- **Lisibilité** : le texte du contexte et la zone de notes ne s'étirent plus au-delà d'une longueur de ligne confortable.
- **Finitions** : le bouton « Copier et ouvrir la PR » ne touche plus les bords de la zone de notes ; l'onglet actif n'a plus de
  bordure, sur tous les onglets.

## 0.7.0 — 19 novembre 2026

- **Discussion avec Claude à côté des notes** : sur écran large, la colonne de droite d'un élément propose deux onglets, les
  notes (« Ma relecture », « Ma réponse », « Mes notes ») et « Discussion ». La conversation avec Claude s'ouvre à côté du
  contexte, sans fenêtre par-dessus. Le dernier onglet choisi est conservé d'un élément à l'autre, et « Poser une question à
  Claude… », dans le menu « Claude » des notes, ouvre directement l'onglet. La discussion peut s'agrandir en fenêtre ou se
  poursuivre dans le Terminal.
- **Mode démo** : une nouvelle discussion n'est plus envoyée à Claude.

## 0.6.0 — 19 novembre 2026

- **Relectures — comparaison avec la maquette** : un onglet « Comparaison », à côté de « Contexte », propose sur demande un
  bilan complet des écarts entre la PR et la maquette Figma, écran par écran : écarts, états prévus, ajouts de la PR, éléments
  identiques et points non vérifiables. Chaque écart indique s'il a été constaté sur la version de test ou lu dans le code, et
  s'ajoute aux notes d'un clic. Claude constate sans juger : aucun verdict ni texte prêt à envoyer. La comparaison avec le rendu
  nécessite Claude in Chrome dans les analyses (Réglages › Connecteurs) et une version de test de la PR.
- **Réglages › Claude** : modèle propre à la comparaison (Sonnet par défaut) ; descriptions des analyses mises à jour.

## 0.5.2 — 19 novembre 2026

- **Licence** : Bridges devient un logiciel propriétaire gratuit. Son utilisation reste libre, y compris dans un cadre
  professionnel ; sa copie, sa modification, son adaptation, sa redistribution et sa revente sont interdites
  ([licence d'utilisation](LICENSE)). Les versions jusqu'à la 0.5.1 restent régies par leur licence d'origine (CC BY-ND 4.0).
- **Code source** : il n'est plus public. Le dépôt GitHub de Bridges présente l'application et diffuse ses versions.

## 0.5.1 — 19 novembre 2026

- **Correctif — Anomalies** : l'écran ne faisait pas remonter les tickets qui ont réellement besoin d'une maquette. Il se
  contentait d'écarter ce qui paraissait technique, puis triait par date. Il cherche maintenant des preuves et range les tickets
  par besoin de maquette :
  - « Interface développée sans maquette » : la PR crée ou retouche des fichiers d'interface. La ligne dit combien, et lesquels
    sont nouveaux ; les plus gros chantiers passent en tête.
  - « Probablement à maquetter » : un libellé de design, le titre ou la description du ticket parlent d'interface.
  - « À vérifier » : aucun indice dans un sens ou dans l'autre.
  - « Corrections de bugs » (replié) : type « Bug », libellé ou titre de correction. Une correction qui crée un écran remonte
    en tête.
  - « Probablement sans impact sur l'interface » (replié).

  Seuls les deux premiers groupes comptent parmi les anomalies. Trois erreurs de la 0.5.0 sont corrigées : un fichier Python,
  Ruby, Go ou Elixir n'est plus tenu pour technique d'office ; un ticket dont le titre annonce un écran n'est plus écarté parce
  que sa PR n'a encore touché que le serveur ; des mots du métier (« pipeline », « worker », « logs ») ne suffisent plus à
  classer un titre comme technique.
- **Anomalies — tickets examinés** : la recherche remonte jusqu'à 300 tickets par critère au lieu de 100, pour ne plus perdre
  ceux qui sont en développement depuis des mois. En bas de l'écran, une ligne dit combien de tickets ont été examinés et
  combien ont été laissés de côté (lien Figma déjà présent, corbeille, libellé ignoré, toi seul·e dessus).
- **Correctif — zone de rédaction** : taper du texte ouvrait parfois le ticket dans le navigateur. Les listes avaient des
  raccourcis à une seule touche (O ou Entrée pour ouvrir, J et K pour changer de ligne) qui se déclenchaient dès que le curseur
  n'était plus dans la zone. Ils sont retirés : restent les flèches, Échap, et ⌘O pour ouvrir dans le navigateur.
- **Avatars retirés** des listes, du détail des tickets, des discussions, de l'historique et des notifications. Chaque ligne
  porte à la place l'état du ticket ; le nom de la personne reste écrit.
- **« Ce qu'ajoutent les agents »** : nouveau rendu. Le nom de l'agent est écrit en clair (« Fidélité à la maquette »), une
  rangée par agent séparée d'un filet, le constat en premier et sa question en gris. La consigne donnée aux agents demande des
  points plus courts.

## 0.5.0 — 19 novembre 2026

Version publiée par anticipation, sans attendre le lundi.

- **Anomalies** : les tickets en développement sans maquette qui ne touchent pas à l'interface sont rangés à part, dans un
  groupe replié « Probablement sans impact sur l'interface », avec la raison : la PR ne modifie aucun fichier d'interface
  (serveur, configuration, tests), ou le titre est technique (« chore: », « refactor », dépendances…). Ils ne comptent plus
  parmi les anomalies et ne déclenchent plus de notification. « C'est bien une anomalie » les y remet ; un libellé de design
  ou un fichier d'interface dans la PR les y maintient toujours.

## 0.4.3 — 19 novembre 2026

- **Correctif — fluidité** : l'application restait figée plusieurs secondes à chaque action dès que les tickets et les branches
  étaient nombreux. Les listes (branches, mentions, anomalies, recoupements) ne sont plus recalculées à chaque affichage ;
  sur un jeu d'essai de 430 tickets et 30 branches, une mise à jour d'écran passe d'environ 4 secondes à moins de 10 ms.
- **Listes longues** : seules les lignes visibles sont construites ; l'ouverture d'un écran ne dépend plus du nombre d'éléments.
- **Notes** : la frappe ne redessine plus l'écran ; l'écriture sur le disque est regroupée.
- **Synchronisation** : l'analyse des fichiers Figma et l'écriture du cache ne bloquent plus l'interface.

## 0.4.2 — 19 novembre 2026

- **Correctif** : ajustements d'affichage.

## 0.4.1 — 19 novembre 2026

- **Correctif — grands écrans** : les vues détaillées gardent une largeur maximale, centrée ; le contexte occupe toute sa
  colonne au lieu de laisser un vide au centre.
- **Barre latérale** : le bouton de repli rejoint les entrées du bas, aligné sur leurs icônes.

## 0.4.0 — 19 novembre 2026

Version publiée par anticipation, sans attendre le lundi.

- **Barre latérale** : le bouton « Accessibilité » est retiré ; les réglages restent dans Réglages › Accessibilité.

## 0.3.0 — 19 novembre 2026

Version publiée par anticipation, sans attendre le lundi.

- **Vues détaillées** : sur un écran large, le contexte à gauche et les notes à droite ; le titre reprend le numéro et le titre
  exacts du ticket ou de la PR. Le contexte de Claude est rédigé en texte suivi.
- **Notes du designer** : une zone de notes par élément, enregistrée à chaque frappe, avec annulation conservée d'un écran à
  l'autre et dictée vocale qui se poursuit pendant la navigation.
- **Aide de Claude sur les notes** : formaliser, mettre en forme pour GitHub, vérifier les remarques, identifier les points non
  couverts, traduire. Les retours s'affichent dans un onglet dédié.
- **Agents par section** : sept agents intégrés, rattachés aux sections où ils servent et consultés à chaque analyse ; leur
  apport est présenté à part. Le rattachement se règle dans l'écran Agents.
- **Mise à jour de l'application** : fenêtre d'installation (téléchargement, vérification, redémarrage) et confirmation après
  le redémarrage.
- **Écran Claude** : les demandes de Claude s'affichent en bandeau au-dessus de la conversation ; les analyses à lire sont
  nommées par type.
- **Interface** : barre latérale repliable (⌃⌘S), réglages regroupés, espacements et alignements harmonisés.

## 0.2.1 — 19 novembre 2026

- **Mise en page** : réglages et vues détaillées plus aérés. Les sections sont séparées par l'espace et un filet plutôt que
  par des cadres imbriqués ; chaque titre est rapproché de son contenu.
- **Typographie** : titres allégés d'une graisse.

## 0.2.0 — 19 novembre 2026

Version publiée par anticipation, sans attendre le lundi.

- **Analyses plus courtes** : chaque analyse de Claude se limite à quelques points d'attention, lisibles en moins d'une minute,
  sans analyse complète ni texte prêt à envoyer.
- **Branches Figma** : une branche est prête à fusionner dès que son design est validé (marquage dans Bridges, PR ouverte ou
  développeur assigné), sans attendre la livraison. Le signal « Mise à jour du principal » indique les écrans du fichier
  principal que la branche n'a pas encore récupérés, avec la marche à suivre.
- **Autres tickets sur les mêmes écrans** : les tickets non livrés qui visent le même écran ou la même section Figma sont
  signalés sur les tickets, les branches et les relectures, avec l'indication d'une dépendance déjà notée ou non.
- **Liens Figma cassés** : les liens de tickets qui ne mènent plus à aucun écran sont signalés.
- **Délai de relecture** : le réglage est retiré.
- **Premier lancement** : l'étape Figma distingue l'accès au compte et le choix des fichiers ; plusieurs fichiers peuvent être ajoutés.
- **Correctif** : les menus « … », « Rappeler plus tard », « Importer » et « Demander à un agent » s'ouvrent de nouveau.

## 0.1.0 — 18 novembre 2026

Version publiée par anticipation, sans attendre le lundi.

- **Relectures** : Claude prépare la relecture sans la faire. L'analyse présente ce que change la PR, l'intention du ticket,
  les écrans à comparer, les pistes à vérifier (à cocher) et la version de test. Elle ne contient plus de verdict ni de
  commentaire GitHub rédigé : l'avis reste celui du designer. Les avis d'agents suivent le même principe.
- **Délai de relecture** (Réglages › Suivi) : facultatif, désactivé par défaut, réglable de deux heures à deux jours.
- **Rappeler plus tard** : un élément peut être retiré de sa liste pour une heure, trois heures, jusqu'au lendemain 9 h ou au
  lundi suivant ; il revient avec une notification macOS.
- **Analyses coûteuses** : un avertissement discret, avec une estimation fondée sur les analyses précédentes, s'affiche sous le
  bouton d'analyse lorsque la consommation attendue est élevée.
- **Apparence** : thème sombre par défaut ; « Automatique » suit le réglage de macOS.
- **Licence** : mentions alignées sur la licence CC BY-ND 4.0 dans l'application.

## 0.0.2 — 18 novembre 2026

Version corrective.

- **Choix des modèles** (Réglages › Claude) : les sélecteurs, mal affichés, sont remplacés par un menu déroulant par usage
  (relectures et branches Figma, tickets et mentions, conversations, modification de maquette). Chaque modèle y est décrit,
  avec son niveau de consommation et le choix recommandé.
- **Sélecteurs** : fréquence de synchronisation, contraste et taille du texte utilisent les onglets de 40 px de l'application.

## 0.0.1 — 18 novembre 2026

Version corrective, publiée hors du rythme hebdomadaire.

- **Analyses sur demande** : Claude n'analyse plus aucun élément automatiquement. L'analyse est lancée depuis la vue détaillée
  (« Analyser avec Claude »), puis conservée.
- **Mise à jour proposée** : lorsqu'un élément change après son analyse (commentaire, commit, ticket modifié), un bandeau le
  signale et propose « Mettre à jour l'analyse ». L'analyse précédente reste consultable.
- **Consommation** : aucun appel à Claude n'a lieu sans action de l'utilisateur.

## 0.0.0 — 18 novembre 2026

Première version officielle.

- **Relectures** : comparaison de chaque PR avec la maquette Figma, écarts rédigés écran par écran avec les valeurs attendues,
  commentaire de relecture en anglais conforme aux conventions du dépôt. Délai de six heures signalé en orange à trois heures,
  en rouge à quatre heures, en retard au-delà de six heures.
- **Assignés, mentions, tickets créés, anomalies, branches Figma** : vue détaillée propre à chaque tâche, analyse préparée par
  Claude en arrière-plan.
- **Agents spécialisés** : accessibilité, design system, rédaction ou agents personnalisés (créés dans l'application, importés
  de fichiers ou d'un dépôt GitHub, synchronisés manuellement avec explication des changements). Suggérés selon le contexte,
  exécutés uniquement sur demande.
- **Design system de référence** : bibliothèque Figma, Storybook, fichier de tokens ; vérification de chaque nom cité par Claude.
- **Suivi et priorités** : actions requises par Claude, analyses disponibles, notifications réservées à l'activité de l'équipe.
- **Accessibilité** : contraste AA ou AAA, réduction des animations, liens soulignés, focus renforcé, texte espacé, taille du texte.
- **Corbeille par écran**, avec annulation immédiate de chaque action.
- **Installation** : assistant de configuration, installation de GitHub CLI sans Homebrew, diagnostic, page « Données ».
- **Mises à jour** : vérification quotidienne des nouvelles versions et installation proposée en un clic.
- **Claude** : utilisation de Claude Code et de l'abonnement Claude, sans clé API.

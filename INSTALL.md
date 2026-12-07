# Installation du Tableau de bord des mandats

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer le Tableau de bord des mandats depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `tableau-mandats`, enregistré dans son Claude. Quand il écrit « tableau de mes mandats », Claude met à jour l'onglet `Mandats` de son Google Sheet « Mon fichier immobilier » et lui montre chaque mandat avec un signal : 🔥 chaud, 🧊 froid ou ⚠️ à risque ;
2. une tâche planifiée chaque vendredi : Claude met l'onglet à jour à partir de ses dossiers de vente, de ses visites, de son agenda et de ses mails, puis lui envoie un mail de synthèse, les mandats à risque en premier, avec l'action conseillée pour chacun ;
3. ses mandats en cours repris dans l'onglet, avec un premier tableau tout de suite, pour tester.

Claude ne contacte jamais un vendeur : le seul mail envoyé va au conseiller.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-tableau-mandats/main/modele/SKILL.md
- Exemple de tableau et de mail : https://raw.githubusercontent.com/eddy417/claude-tableau-mandats/main/modele/exemple-tableau.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`, partie « Mes fichiers »). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, horaires, lien de « Mon fichier immobilier », lien des « Dossiers de vente »). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre mail, votre fichier immobilier et vos dossiers de vente. » Si une réponse donnée pendant l'installation servira à d'autres outils (lien du fichier créé, nom de ses RDV de visite), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité et son mail.

Regarde aussi quels autres outils sont installés :
- **`dossier-vente`** : si oui, chaque dossier de vente en cours devient une ligne du tableau, avec son lien. Sinon, conseille-le en une phrase (https://github.com/eddy417/claude-dossier-vente) et dis que ce n'est pas obligatoire : la liste des mandats viendra de l'onglet `Mandats`, qu'il tient avec des phrases simples (« nouveau mandat 12 rue Paradis, exclusif, 320 000 € »).
- **`relance-estimations`** : si oui, les estimations devenues mandats arrivent toutes seules, avec le prix estimé.
- **`rapport-vendeur`** : si oui, le mail du vendredi proposera un rapport pour les vendeurs des mandats à risque.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, je reprends vos mandats en cours, puis je vous montre votre premier tableau. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Google Drive** (le Google Sheet « Mon fichier immobilier » et ses dossiers de vente) ;
- **Google Agenda** (compter les visites, repérer les compromis) ;
- **Gmail** (lire les retours et les offres, lui envoyer la synthèse).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ce qu'il utilise déjà.** « Avez-vous une liste de vos mandats en cours ? Envoyez-la-moi ici : tableau Excel ou Google Sheet, export de votre logiciel, capture d'écran, ou une simple liste. Il me faut pour chacun l'adresse, le vendeur, la date et le type du mandat (exclusif ou simple), le prix affiché et votre estimation. Si vous avez déjà un tableau de bord, ou vos propres règles pour repérer un mandat qui ne marche pas, envoyez-les aussi. » (oui : c'est la base du tableau) S'il a ses propres règles, tu t'en serviras à la question 6.
2. **Le fichier.** Regarde dans son profil (« Mes fichiers ») s'il a un Google Sheet « Mon fichier immobilier ». Sinon, cherche-le dans son Drive. S'il n'existe pas : « Je crée un fichier "Mon fichier immobilier" dans votre Google Drive, avec un onglet "Mandats" pour votre tableau et un onglet "Visites" pour vos retours de visite. Vos autres outils Claude s'en serviront aussi. D'accord ? » (oui)
3. **Les visites dans l'agenda.** Liste ses agendas Google et demande dans lequel sont ses RDV de visite (son agenda pro). Puis regarde ses RDV des 30 derniers jours et demande : « Vos visites s'appellent comme ça dans votre agenda : "Visite – 12 rue Paradis – M. Roux" ? » Montre-lui 2 ou 3 vrais exemples. S'il n'a pas d'habitude, propose ce format : `Visite – [adresse courte] – [acheteur]`.
4. **Les retours de visite.** « Où notez-vous les retours de vos visites aujourd'hui ? » (le plus simple : après chaque visite, vous me dites « retour de visite 12 rue Paradis, M. Roux : intéressé, trouve la cuisine petite », et je le note dans l'onglet Visites) S'il les note déjà dans un fichier, demande-le : tu en reprendras les lignes dans l'onglet `Visites`.
5. **Les mandats simples.** « Combien de temps durent vos mandats simples, en général ? » (3 mois) Explique : Claude vous prévient 3 semaines avant la fin, pour le renouveler. Si la date de fin est écrite dans le mandat (dossier de vente), c'est elle qui compte.
6. **Les règles du signal.** Montre-lui les règles par défaut, en langage simple, et demande s'il veut changer un chiffre :
   - ⚠️ **à risque** : mandat simple qui finit dans moins de 3 semaines ; aucune visite depuis 30 jours ; prix affiché plus de 10 % au-dessus de votre estimation depuis plus de 45 jours ; 2 des 3 derniers retours parlent du prix (ou les 3 sont froids) ; pas de nouvelles avec le vendeur depuis 3 semaines ;
   - 🔥 **chaud** : 4 visites ou plus en 30 jours, un acheteur très intéressé ces 15 derniers jours, ou une offre reçue ;
   - 🧊 **froid** : tout le reste (peu d'activité, sans alerte pour l'instant).
   (ces règles-là ; vous pourrez les changer plus tard)
7. **Le point de la semaine.** « Quel jour et à quelle heure voulez-vous le point sur vos mandats ? » (le vendredi à 8h) Précise : il reçoit le mail seulement s'il y a un mandat à risque ou un signal qui a changé.

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{LIEN_FICHIER}}` : le lien du Google Sheet « Mon fichier immobilier » ;
   - `{{LIEN_DOSSIERS_VENTE}}` : le lien du dossier « Dossiers de vente » (dans son profil ou dans le skill `dossier-vente`) ;
   - `{{AGENDA}}` : le nom de l'agenda des visites ;
   - `{{NOM_VISITES}}` : le format de ses RDV de visite, avec un exemple, par exemple `Visite – [adresse courte] – [acheteur]` (ex. « Visite – 12 rue Paradis – M. Roux ») ;
   - `{{DUREE_MANDAT_SIMPLE}}` : la durée de ses mandats simples (par exemple « 3 mois ») ;
   - `{{JOUR_POINT}}`, `{{HEURE_POINT}}` : ses réponses.

   S'il a changé un seuil à la question 6, ou donné ses propres règles, modifie les chiffres et les conditions dans la partie « Les règles du signal ». Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_DOSSIER_VENTE` si le skill `dossier-vente` est installé, `SI_RAPPORT_VENDEUR` si le skill `rapport-vendeur` est installé. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `tableau-mandats/` avec ce `SKILL.md` à l'intérieur.
4. Fais-en une archive `tableau-mandats.zip` dont le dossier `tableau-mandats/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 4 : reprendre ses mandats et tester

1. **Les onglets.** Ouvre « Mon fichier immobilier » (crée-le à la racine de son Drive s'il n'existe pas). Ajoute les onglets qui manquent, avec exactement ces colonnes :
   - `Mandats` : `Adresse | Vendeur | Mail | Téléphone | Date du mandat | Type (exclusif / simple) | Prix affiché | Prix estimé | Visites | Dernière visite | Dernier retour | Lien du dossier | Statut (en vente / sous compromis / vendu / retiré) | Signal`
   - `Visites` : `Date | Bien (adresse) | Acheteur | Mail | Téléphone | Retour de visite | Intérêt (chaud / tiède / froid) | Relance`

   Si tu ne peux pas créer de feuille de calcul, dis-le-lui et demande-lui d'en créer une vide nommée « Mon fichier immobilier », puis de te coller son lien.
2. **Sa liste.** Montre-lui les mandats que tu vas ajouter (sa liste, ses dossiers de vente en cours, ses estimations devenues mandats), dans un petit tableau, et attends son accord. Ne mets que des mandats en cours. Pour ce qui manque (prix estimé, date du mandat), demande-le-lui en une seule question groupée ; ce qu'il ne sait pas reste vide. S'il t'a envoyé ses retours de visite, reprends-les dans l'onglet `Visites`.
3. **Le premier tableau.** Suis son skill (demande B, « tableau de mes mandats ») et montre-lui le résultat. Pour chaque mandat à risque, demande-lui si le signal lui paraît juste. S'il n'est pas d'accord, ajuste les seuils avec lui.

Demande-lui ce qu'il veut changer. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : créer la tâche planifiée

Cet outil a besoin d'une tâche récurrente : le tableau se met à jour chaque semaine. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Tableau des mandats
- **Quand :** chaque [jour choisi] à [heure choisie] (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill tableau-mandats : mets à jour mes mandats et envoie-moi la synthèse. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

Lance-la une fois tout de suite pour qu'il voie le mail de synthèse. Au premier envoi de mail, Claude lui demandera l'autorisation : dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 6 : conclure

Termine par un message court :
- « tableau de mes mandats » : le tableau à jour, à tout moment ;
- « nouveau mandat [adresse], [exclusif / simple], [prix], vendeur [nom] » ;
- « baisse de prix [adresse] à [prix] » ; « le [adresse] est sous compromis / vendu / retiré » ;
- « retour de visite [adresse], [acheteur] : [ce qu'il a dit] » : c'est ce qui rend le signal juste ;
- chaque [jour] à [heure], le tableau se met à jour ; il reçoit un mail seulement s'il y a un mandat à risque ou un signal qui change ;
- Claude ne contacte jamais un vendeur : c'est lui qui appelle ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « tableau-mandats », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« passe le seuil de prix à 8 % », « mes mandats simples durent 6 mois »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

Si tu as créé « Mon fichier immobilier » ou appris le nom de ses RDV de visite, propose de les ajouter à son profil.

## Règles

- Tu n'écris jamais à un vendeur ni à un acheteur. Le seul mail envoyé va au conseiller.
- Ne recopie aucune donnée des clients en dehors des onglets `Mandats` et `Visites` de « Mon fichier immobilier ».
- Tu ne supprimes rien.
- Si une étape échoue (connecteur, fichier, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.

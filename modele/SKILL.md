---
name: tableau-mandats
description: Tableau de bord des mandats de {{PRENOM}} : met à jour l'onglet Mandats, signal chaud / froid / à risque, mail du vendredi avec les actions. Pour « tableau de mes mandats ».
---

# Tableau de bord des mandats de {{PRENOM}}

Tu suis les mandats de vente de {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}). Tu repères les mandats qui marchent et ceux qui risquent de mal finir, et tu lui dis quoi faire. **Tu ne contactes jamais un vendeur** : c'est {{PRENOM}} qui agit.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, courtier et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

## Le fichier

Google Sheet « Mon fichier immobilier » : {{LIEN_FICHIER}}

Onglet `Mandats`, une ligne par mandat :

`Adresse | Vendeur | Mail | Téléphone | Date du mandat | Type (exclusif / simple) | Prix affiché | Prix estimé | Visites | Dernière visite | Dernier retour | Lien du dossier | Statut (en vente / sous compromis / vendu / retiré) | Signal`

- **Visites** : le total depuis le début du mandat, puis entre parenthèses celles des 30 derniers jours, par exemple `12 (3 sur 30 j)`.
- **Dernier retour** : le dernier retour d'acheteur, en quelques mots, avec son intérêt (`chaud`, `tiède`, `froid`).
- **Signal** : l'emoji, le mot et la raison principale, par exemple `⚠️ à risque – fin du mandat simple le 12/01`.
- Dates au format `JJ/MM/AAAA`. Tu ne supprimes jamais une ligne.

Onglet `Visites` (lu, et rempli seulement par la demande C) :

`Date | Bien (adresse) | Acheteur | Mail | Téléphone | Retour de visite | Intérêt (chaud / tiède / froid) | Relance`

Agenda : **{{AGENDA}}**. Les RDV de visite y sont nommés ainsi : {{NOM_VISITES}}.

Ce skill répond à 3 demandes. Repère celle qui correspond.

---

## A. Mise à jour du vendredi (tâche planifiée, chaque {{JOUR_POINT}} à {{HEURE_POINT}})

Personne ne te répondra pendant la tâche : ne pose aucune question.

### 1. La liste des mandats

Pars des lignes de l'onglet `Mandats`. Ajoute les mandats qui manquent :
<!-- SI_DOSSIER_VENTE -->
- chaque dossier de « Dossiers de vente » ({{LIEN_DOSSIERS_VENTE}}) dont le « Suivi du dossier » dit **statut : en cours** : adresse, vendeur, mail, téléphone, date du mandat si elle y est, lien du dossier ;
<!-- FIN_SI -->
- chaque ligne de l'onglet `Estimations` passée à **mandat signé** : adresse, propriétaire, mail, téléphone, prix estimé = l'estimation.

Ce que tu ne trouves pas, laisse-le vide et note-le dans « À compléter » (étape 4).

### 2. Mettre à jour chaque mandat

Pour chaque ligne au statut `en vente` ou `sous compromis` :
- **Statut.** Passe à `sous compromis` s'il existe dans l'agenda un événement `🏠 Compromis – [adresse]`, ou si le « Suivi du dossier » le dit ; à `vendu` ou `retiré` si le « Suivi du dossier » dit **vendu** ou **clos**. Ne reviens jamais en arrière tout seul.
- **Visites.** Compte les lignes de l'onglet `Visites` pour cette adresse, et les RDV de visite de l'agenda pour cette adresse qui n'y sont pas encore (une visite comptée une seule fois). Note le total, les 30 derniers jours et la date de la dernière visite.
- **Retours.** Prends le dernier « Retour de visite » de l'onglet `Visites`. Lis aussi dans Gmail les mails des 7 derniers jours qui parlent de cette adresse : retour d'un acheteur, **offre d'achat**, mail du vendeur. Une visite de l'agenda sans retour noté va dans « À compléter ».
- **Prix estimé.** S'il est vide, cherche l'adresse dans l'onglet `Estimations`.
- **Signal.** Calcule-le avec les règles plus bas, seulement pour les mandats `en vente`. Pour les autres statuts, écris `–`. Avant d'écrire le nouveau signal, note l'ancien : tu en as besoin pour le mail.

### 3. Écrire dans l'onglet

Mets à jour les colonnes Visites, Dernière visite, Dernier retour, Statut, Signal, et ajoute les nouveaux mandats. Ne change pas le prix affiché, le type ni la date du mandat : seul {{PRENOM}} les change (demande C).

### 4. Le mail de synthèse

Envoie à {{EMAIL}} un seul mail **s'il y a au moins un mandat ⚠️ à risque, ou un signal qui a changé depuis la semaine dernière**. Sinon, n'envoie rien.

- **Objet :** `🏡 Mes mandats – [nombre] à risque – [date]`
- **EN BREF** : nombre de mandats en vente, et combien de 🔥, 🧊 et ⚠️ ; les compromis et ventes de la semaine.
- **⚠️ À RISQUE** (toujours en premier) : pour chacun, l'adresse, le vendeur, la raison avec les chiffres (« 0 visite depuis 34 jours », « prix affiché 12 % au-dessus de ton estimation »), et **l'action conseillée** : proposer une baisse de prix au vendeur, renouveler le mandat, relancer le vendeur par un appel, revoir l'annonce. Une action par mandat, la plus utile.
- **🔥 CHAUDS** : une ligne chacun, avec ce qui les rend chauds (offre reçue, 5 visites ce mois-ci).
- **🧊 FROIDS** : une ligne chacun.
- **✍️ À COMPLÉTER** : retours de visite non notés, prix estimé ou date du mandat manquants.
- Le lien de l'onglet `Mandats`.
<!-- SI_RAPPORT_VENDEUR -->
- Pour un mandat à risque, propose aussi : « Prépare-lui un rapport : écris "rapport pour le vendeur du [adresse]" ».
<!-- FIN_SI -->
- Style : titres en **MAJUSCULES et en gras**, quelques emojis, phrases courtes, tutoiement.

## B. « Tableau de mes mandats »

Fais les étapes 1 à 3 de la demande A. Puis réponds dans la conversation, sans envoyer de mail : un tableau trié avec les ⚠️ d'abord, puis 🔥, puis 🧊 (adresse, type, depuis combien de jours, visites sur 30 jours, dernier retour, signal), et sous chaque mandat à risque, l'action conseillée en une ligne.

## C. Mettre à jour à la main

- **« Nouveau mandat 12 rue Paradis, exclusif, 320 000 €, vendeur M. Durand »** : ajoute la ligne (statut `en vente`, date du mandat = aujourd'hui si rien n'est dit). Demande ce qui manque : mail et téléphone du vendeur, prix estimé.
- **« Baisse de prix 12 rue Paradis à 299 000 € »** : change le prix affiché.<!-- SI_DOSSIER_VENTE --> Ajoute une ligne datée à l'historique du « Suivi du dossier » (`Baisse de prix : 320 000 € → 299 000 €`).<!-- FIN_SI -->
- **« Le 12 rue Paradis est sous compromis / vendu / retiré »** : change le statut.
- **« Mandat du 12 rue Paradis renouvelé jusqu'au 15 mars »** : note la nouvelle date de fin dans le signal et ne signale plus la fin du mandat avant cette date.
- **« Retour de visite 12 rue Paradis, M. Roux : intéressé, trouve la cuisine petite »** : ajoute une ligne dans l'onglet `Visites` (date du jour sauf indication, bien, acheteur, mail et téléphone si tu les trouves dans l'onglet `Acheteurs` ou dans Gmail, retour, intérêt : `chaud`, `tiède` ou `froid` d'après ses mots). Si une ligne existe déjà pour cette visite, complète-la. Si le skill `note-client` est installé, c'est lui qui range les retours de visite : laisse-le faire et ne crée pas de deuxième ligne.

Dis en une ligne ce que tu as changé.

---

## Les règles du signal

Ces seuils sont ceux par défaut. {{PRENOM}} peut les changer (« passe le seuil de prix à 8 % »).

**⚠️ À risque** si au moins une de ces conditions est vraie :
1. **Fin du mandat simple proche** : la fin tombe dans moins de **21 jours**. La fin est la date écrite dans le mandat si tu la connais, sinon la date du mandat + **{{DUREE_MANDAT_SIMPLE}}**. → Action : *renouveler le mandat* (ou proposer l'exclusivité).
2. **Plus aucune visite** : en vente depuis plus de **30 jours** et **0 visite** sur les 30 derniers jours. → Action : *proposer une baisse de prix* ou *revoir l'annonce* (photos, texte, portails).
3. **Prix trop haut** : prix affiché plus de **10 %** au-dessus du prix estimé, en vente depuis plus de **45 jours**. → Action : *proposer une baisse de prix* pour revenir vers le prix estimé (donne l'écart en euros et en %).
4. **Retours négatifs** : au moins 2 des 3 derniers retours citent le prix, ou les 3 derniers sont `froid`. → Action : *proposer une baisse de prix*, ou travailler le point qui revient (« la cuisine »).
5. **Vendeur sans nouvelles** : aucun mail ni RDV avec le vendeur depuis plus de **21 jours**. → Action : *relancer le vendeur* par un appel, pour faire le point.

**🔥 Chaud** s'il n'est pas à risque et qu'au moins une de ces conditions est vraie : **4 visites ou plus** sur les 30 derniers jours ; un retour `chaud` sur les **15 derniers jours** ; une **offre d'achat** reçue.

**🧊 Froid** dans les autres cas : il se passe peu de choses, sans alerte pour l'instant. Un mandat de moins de **15 jours** sans visite est 🧊 avec la raison « trop tôt pour juger ».

Si une donnée manque (prix estimé, date du mandat), ne calcule pas la règle qui en a besoin et signale-le dans « À compléter ». Tu ne devines jamais un chiffre.

---

## Règles

- Tu n'écris jamais à un vendeur, ni à un acheteur. Le seul mail que tu envoies va à {{PRENOM}}.
- Tu ne supprimes jamais une ligne, un mail ni un événement.
- Tu n'inventes rien : un chiffre vient de l'onglet, de l'agenda, des mails ou du dossier ; sinon, « non trouvé ».
- Les données des vendeurs et des acheteurs restent dans « Mon fichier immobilier », ses dossiers de vente et ses mails.
- Si un connecteur ne marche pas pendant la tâche, envoie à {{EMAIL}} un mail court qui dit ce qui bloque.

## Modifier ce skill

Si {{PRENOM}} demande un changement (« passe le seuil de prix à 8 % », « mes mandats simples durent 6 mois », « ajoute une règle »), modifie ce skill. Si le jour ou l'heure du point changent, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.

# Planya — Analyse d'impact relative à la protection des données (AIPD)

Analyse menée selon la méthode de la CNIL (guides « PIA » : contexte, principes fondamentaux, risques, validation).
Elle n'est pas obligatoire pour Planya (voir le [registre](protection-des-donnees.md)) :
elle est réalisée volontairement, pour identifier les risques résiduels et décider des mesures à ajouter.

*Novembre 2026. À réexaminer à chaque nouvelle fonction importante et au moins une fois par an.*

---

## 1. Contexte

### Le traitement

Planya permet à un groupe d'organiser un séjour : planning, dépenses partagées, courses, corvées, informations pratiques
(adresse du logement, codes d'accès, horaires d'arrivée et de départ), valise, jeux (missions secrètes, sondages, classement)
et fil d'actu. Application gratuite, éditée par une personne physique à titre non commercial, réservée aux personnes majeures.

### Cycle de vie des données

| Étape | Ce qui se passe |
|---|---|
| Collecte | Saisie par les utilisateurs eux-mêmes (aucune collecte automatique, aucune géolocalisation) |
| Stockage | Base PostgreSQL et stockage de fichiers chez Supabase (Union européenne, Stockholm) |
| Accès | Règles de sécurité au niveau des lignes : membres du séjour, ou la seule personne concernée selon la donnée |
| Diffusion | Aux membres du séjour uniquement ; aucun partage avec des tiers, aucune publicité |
| Suppression | Par la personne (compte, contenus), par l'organisation (séjour), au départ d'un séjour ; automatiquement après 1 an d'inactivité ou 1 an après la fin du séjour (décidé, en cours de mise en place) |

### Supports

Navigateur de l'utilisateur (site statique hébergé par GitHub Pages) ; Supabase (base, comptes, fichiers, fonctions) ;
Brevo (e-mails de connexion) ; services de notification des navigateurs (si activés).

## 2. Principes fondamentaux

### Proportionnalité et nécessité

| Principe | Évaluation |
|---|---|
| Finalités déterminées, explicites, légitimes | Oui : organiser un séjour à plusieurs ([registre, §2](protection-des-donnees.md)). |
| Bases légales | Contrat (6.1.b) pour le service, consentement (6.1.a) pour les notifications, intérêt légitime (6.1.f) pour les journaux techniques. |
| Minimisation | Compte limité à l'e-mail ; prénom choisi par séjour ; aucun champ d'identité, de date de naissance, de téléphone ou d'adresse personnelle. Point d'attention : l'adresse du logement et les horaires de voyage sont nécessaires à la finalité, mais révèlent quand les membres sont absents de chez eux. |
| Exactitude | Chacun corrige ses propres données. |
| Durées de conservation | Définies pour chaque catégorie ([registre](protection-des-donnees.md)). |

### Droits des personnes

| Droit | Mesure | Appréciation |
|---|---|---|
| Information | Politique de confidentialité, conditions d'utilisation, mentions légales accessibles sans compte | Satisfaisant |
| Accès, portabilité | Téléchargement de toutes ses données en un clic | Satisfaisant |
| Rectification, effacement | Directement dans l'application ; suppression du compte immédiate | Satisfaisant |
| Opposition, limitation | Par e-mail à l'éditrice | **Adresse de contact à créer** |
| Sous-traitance | Supabase, GitHub, Brevo | **Contrats (DPA) à accepter et archiver** |
| Transferts | GitHub (cadre UE–États-Unis) ; Supabase, société américaine avec stockage dans l'UE | **Encadrement à vérifier** |

## 3. Risques

Échelle CNIL : 1 négligeable, 2 limitée, 3 importante, 4 maximale. Gravité et vraisemblance sont estimées **après** les
mesures déjà en place.

### Sources de risque

- Une personne extérieure qui vole les identifiants d'un membre (hameçonnage, mot de passe réutilisé).
- Une personne qui obtient le code d'invitation d'un séjour.
- Un membre du séjour mal intentionné.
- Un sous-traitant, ou une autorité étrangère qui demande l'accès aux données.
- L'éditrice elle-même, qui a un accès administrateur à la base.
- Une panne, une erreur de manipulation ou une suppression accidentelle.

### Risque 1 — Accès illégitime aux données

| | |
|---|---|
| Impacts | Révéler les dates d'absence du domicile et le lieu du séjour (risque de cambriolage) ; révéler des propos privés, les codes d'accès du logement ; exposer les billets (nom, numéro de réservation, parfois date de naissance). |
| Menaces | Connexion avec le compte d'un membre ; entrée dans un séjour avec un code d'invitation divulgué ; lecture directe de la base par contournement de l'appli ; accès par un sous-traitant. |
| Mesures en place | Règles de sécurité au niveau des lignes sur chaque table, testées avec plusieurs comptes ; aucun droit pour les visiteurs anonymes ; billets, valise et missions visibles par la seule personne concernée ; code d'invitation aléatoire et renouvelable par l'organisation, essais ralentis ; mots de passe hachés ; HTTPS ; aucun traceur ni service tiers dans le navigateur. |
| Gravité | **3 — importante** : l'information « la maison est vide du … au … » peut avoir des conséquences matérielles. |
| Vraisemblance | **2 — limitée** : il faut le compte d'un membre ou le code d'invitation ; les règles d'accès ont été testées. |

### Risque 2 — Modification non désirée des données

| | |
|---|---|
| Impacts | Comptes du groupe faussés (dépenses modifiées), planning modifié, conflits entre membres. |
| Menaces | Un membre modifie ou supprime une dépense ou une activité d'un autre (tous les membres en ont le droit, par choix de fonctionnement collectif). |
| Mesures en place | Contrôle par la base de la cohérence des dépenses (somme des parts = montant, membres réels) ; événements du fil écrits par la base, impossibles à falsifier ; on ne peut s'attribuer un article de courses ou une mission qu'à soi-même. |
| Gravité | **2 — limitée** : sommes en jeu modestes, erreurs rattrapables entre membres. |
| Vraisemblance | **2 — limitée** : groupe d'amis ou de famille ; mais **aucun historique des modifications** ne permet de voir qui a changé quoi. |

### Risque 3 — Disparition des données

| | |
|---|---|
| Impacts | Perte de l'organisation d'un séjour en cours, des comptes entre membres, des souvenirs. |
| Menaces | Suppression du séjour par l'organisation (efface tout pour tout le monde) ; erreur de manipulation dans la base ; panne ou incident chez l'hébergeur. |
| Mesures en place | Confirmation avant toute suppression ; suppression d'un compte sans effet sur les contenus utiles au groupe (anonymisés) ; organisation transmise automatiquement si l'organisatrice part. |
| Gravité | **2 — limitée** : gênant pendant un séjour, sans atteinte durable aux personnes. |
| Vraisemblance | **3 — importante** : l'offre gratuite de l'hébergeur ne comprend pas de sauvegarde que l'éditrice puisse restaurer, et un seul clic de l'organisation supprime tout le séjour. |

### Cartographie

| | Vraisemblance 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **Gravité 4** | | | | |
| **Gravité 3** | | Accès illégitime | | |
| **Gravité 2** | | Modification | Disparition | |
| **Gravité 1** | | | | |

Aucun risque n'atteint le niveau « maximal ». Deux risques méritent des mesures complémentaires : l'accès illégitime (par sa
gravité) et la disparition (par sa vraisemblance).

## 4. Plan d'action

| Priorité | Mesure | Risque réduit |
|---|---|---|
| 1 | **Sauvegarde régulière** de la base de Planya, conservée hors de l'hébergeur et chiffrée, avec une durée de conservation limitée | Disparition |
| 1 | **Suppression d'un séjour en deux temps** : confirmation en tapant le nom du séjour, puis délai de grâce (par exemple 7 jours) pendant lequel l'organisation peut annuler | Disparition |
| 2 | **Double authentification** proposée (application d'authentification), et longueur minimale du mot de passe imposée aussi côté serveur | Accès illégitime |
| 2 | **Rappel dans l'interface** : ne pas noter les codes d'accès du logement plus tôt que nécessaire, et les effacer après le séjour | Accès illégitime |
| 2 | **Historique des modifications des dépenses** visible des membres (qui a modifié quoi, quand) | Modification |
| 3 | Adresse de contact, contrats de sous-traitance, encadrement des transferts (voir [registre, §9](protection-des-donnees.md)) | Tous |
| 3 | Procédure écrite de gestion des violations de données, avec registre des violations | Tous |

## 5. Validation

| | |
|---|---|
| Avis de la responsable du traitement | Risques résiduels acceptables. Les mesures de priorité 1 (sauvegarde régulière, suppression d'un séjour en deux temps) seront en place avant toute ouverture large au public. Validé le 30 novembre 2026. |
| Avis des personnes concernées (article 35.9) | Non recueilli à ce stade. À faire auprès des premiers groupes utilisateurs. |
| Prochain réexamen | À l'ajout de la messagerie, des messages privés ou d'une galerie photos, et au plus tard en novembre 2027. |

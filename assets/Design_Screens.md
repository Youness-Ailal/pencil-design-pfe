# Design Screens — Gestion Troupeau Bovin
**Toutes les écrans de l'application · Version Finale · 5 acteurs · 50 écrans**

---

## Authentification
*Accessible par tous les rôles*

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| AUTH-01 | **Page de connexion** | Tous | Formulaire email + mot de passe, logo application |
| AUTH-02 | **Mot de passe oublié** | Tous | Saisie email, envoi lien de réinitialisation |
| AUTH-03 | **Réinitialisation mot de passe** | Tous | Nouveau mot de passe après clic sur le lien reçu |

---

## Dashboard principal
*Point d'entrée après connexion*

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| DASH-01 | **Tableau de bord KPI ferme** | Responsable | GMQ moyen troupeau, IC moyen, coût/kg moyen, nombre d'alertes actives, animaux proches du poids cible, répartition origine (ferme vs importé) |

---

## Module 01 — Animaux & Parcelles

### Animaux

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| AN-01 | **Liste des animaux** | Responsable, Vétérinaire | Tableau filtrable par race, phase, parcelle, lot, état de santé — avec indicateurs GMQ et coût cumulé |
| AN-02 | **Fiche animal** | Responsable, Vétérinaire | Détail complet — identifiant, race, sexe, parenté, origine, GMQ actuel, IC, coût cumulé, projection abattage, état de santé |
| AN-03 | **Formulaire ajout animal** | Responsable | Création fiche — NNI/identifiant, race, sexe, parenté (père/mère), origine, poids d'entrée, date d'entrée |
| AN-04 | **Formulaire modification animal** | Responsable | Édition des champs modifiables de la fiche (race, poids cible, notes) |
| AN-05 | **Formulaire enregistrement pesée** | Responsable, Vétérinaire | Saisie poids vif + date, affichage du GMQ calculé immédiatement après saisie |
| AN-06 | **Historique des pesées** | Responsable, Vétérinaire | Tableau chronologique des pesées avec GMQ calculé entre chaque mesure |
| AN-07 | **Gestion phases de croissance** | Responsable, Système | Phase actuelle (veau / jeune / adulte), historique des transitions, déclenchement manuel de la transition suivante |
| AN-08 | **Formulaire sortie / mortalité** | Responsable, Vétérinaire | Motif (vente / abattage / mort), date sortie, poids final — clôture la fiche |
| AN-09 | **Fiche rentabilité animal** | Responsable | Coût alimentation cumulé + coût vétérinaire + coût achat = coût total, coût/kg gagné, marge estimée si vendu aujourd'hui |

### Lots (Batches)

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| LOT-01 | **Liste des lots** | Responsable | Tous les lots actifs avec GMQ moyen et coût total par lot |
| LOT-02 | **Fiche lot** | Responsable | Détail — animaux membres, statistiques agrégées (GMQ, IC, coût), alertes de groupe |
| LOT-03 | **Formulaire création / modification lot** | Responsable | Nom, description, sélection des animaux à inclure |

### Parcelles

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| PAR-01 | **Liste des parcelles** | Responsable | Toutes les parcelles avec taux d'occupation actuel et ration assignée |
| PAR-02 | **Fiche parcelle** | Responsable | Animaux présents, capacité max, ration actuelle, historique des mouvements |
| PAR-03 | **Formulaire création / modification parcelle** | Responsable | Nom, capacité maximale, ration associée |
| PAR-04 | **Formulaire affectation / transfert animal** | Responsable | Sélection animal + parcelle cible, vérification capacité en temps réel |

---

## Module 02 — Stock & Rations

### Stock

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| STK-01 | **Tableau de bord stocks** | Responsable | Vue synthétique — niveaux actuels, articles sous seuil d'alerte, produits proches péremption |
| STK-02 | **Liste des articles en stock** | Responsable | Aliments et médicaments avec quantité, unité, prix unitaire, date péremption |
| STK-03 | **Formulaire ajout / modification article** | Responsable | Nom, type (aliment / médicament), quantité, unité, prix d'achat, date péremption, seuil d'alerte minimal |
| STK-04 | **Historique des mouvements stock** | Responsable | Entrées et sorties par article avec dates, quantités et motif |

### Rations

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| RAT-01 | **Liste des rations** | Responsable | Rations définies par phase de croissance avec coût/tête/jour calculé |
| RAT-02 | **Fiche ration** | Responsable | Composition détaillée — ingrédients, quantités par jour par tête, coût total calculé |
| RAT-03 | **Formulaire création / modification ration** | Responsable | Nom, phase cible, ajout ingrédients (article stock + quantité/j/tête), calcul coût automatique |
| RAT-04 | **Historique consommation alimentaire** | Responsable | Quantités et coûts consommés par parcelle sur une période sélectionnable |

---

## Module 03 — Santé & Traitements

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| VET-01 | **Liste des traitements** | Vétérinaire, Responsable | Tous les actes médicaux actifs ou récents avec statut délai de retrait |
| VET-02 | **Formulaire enregistrement traitement** | Vétérinaire, Responsable | Animal, médicament (depuis stock), dosage, voie d'administration, date — délai retrait calculé automatiquement |
| VET-03 | **Formulaire mise à jour état de santé** | Vétérinaire | Sélection statut — Sain / Malade / En traitement / En observation |
| VET-04 | **Formulaire planification traitement futur** | Vétérinaire | Animal, médicament, date prévue, type (vaccin / déparasitage / autre), notes |
| VET-05 | **Historique médical animal** | Vétérinaire, Responsable | Journal complet non modifiable — tous actes médicaux, délais retrait en cours affichés en haut de page |
| VET-06 | **Calendrier des traitements à venir** | Vétérinaire, Responsable | Vue agenda des traitements planifiés avec indicateurs J-3 / J-1 |

---

## Module 04 — Performance & Export

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| PERF-01 | **Liste animaux prêts à vendre** | Responsable, Système | Animaux ayant atteint ou dépassé le poids cible avec délai retrait écoulé — triés par coût/jour décroissant |
| PERF-02 | **Centre des alertes** | Responsable, Vétérinaire | Toutes les alertes actives classées par priorité (critique / avertissement / info) — stock, croissance, santé, capacité |
| PERF-03 | **Écran export des données** | Responsable, Admin | Sélection périmètre (lot / parcelle / période), format (Excel / CSV), aperçu avant export |

---

## Module 05 — Administration & Paramétrage
*Accessible par Admin uniquement*

### Utilisateurs

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| ADM-01 | **Liste des utilisateurs** | Admin | Tous les comptes avec rôle, statut actif/inactif, dernière connexion |
| ADM-02 | **Formulaire création / modification utilisateur** | Admin | Nom, email, rôle (Admin / Responsable / Vétérinaire), statut actif |
| ADM-03 | **Réinitialisation mot de passe utilisateur** | Admin | Confirmation de l'action et envoi du lien par email |

### Configuration

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| ADM-04 | **Configuration des races** | Admin | Liste des races bovines avec GMQ cible, IC cible et poids abattage cible par phase |
| ADM-05 | **Formulaire ajout / modification race** | Admin | Nom de la race, seuils GMQ et IC par phase (veau / jeune / adulte), poids cible |
| ADM-06 | **Configuration des alertes** | Admin | Seuils personnalisables — stock minimal, délai rappel traitement, seuil retard croissance, canaux (in-app, email) |
| ADM-07 | **Paramètres généraux de l'élevage** | Admin | Nom de la ferme, localisation, devise, langue (FR / AR), fuseau horaire |

---

## Super Admin — Journal d'activité
*Accessible par Super Admin uniquement — audit complet de l'application*

| Code | Écran | Acteur(s) | Description |
|------|-------|-----------|-------------|
| SADM-01 | **Journal d'activité (Audit Log)** | Super Admin | Liste chronologique de toutes les actions effectuées dans l'application — filtrable par utilisateur, rôle, module, type d'action, plage de dates — export CSV |
| SADM-02 | **Détail d'une entrée de log** | Super Admin | Vue complète d'une action — qui, quand, quel module, quelle entité affectée, valeurs avant / après modification |

---

## Composants transversaux
*Présents sur toutes les pages*

| Code | Composant | Description |
|------|-----------|-------------|
| NAV-01 | **Barre de navigation principale** | Liens vers les 5 modules + badge alertes actives |
| NAV-02 | **En-tête utilisateur** | Nom, rôle actuel, lien déconnexion |
| NOTIF-01 | **Panneau de notifications** | Alertes en temps réel accessibles depuis n'importe quelle page |
| SEARCH-01 | **Recherche globale** | Recherche rapide par identifiant animal, NNI ou nom de lot |

---

## Récapitulatif

| Catégorie | Codes | Écrans |
|-----------|-------|--------|
| Authentification | AUTH-01 → 03 | 3 |
| Dashboard | DASH-01 | 1 |
| Animaux & Parcelles | AN-01 → 09, LOT-01 → 03, PAR-01 → 04 | 16 |
| Stock & Rations | STK-01 → 04, RAT-01 → 04 | 8 |
| Santé & Traitements | VET-01 → 06 | 6 |
| Performance & Export | PERF-01 → 03 | 3 |
| Administration | ADM-01 → 07 | 7 |
| Super Admin | SADM-01 → 02 | 2 |
| Composants transversaux | NAV-01 → 02, NOTIF-01, SEARCH-01 | 4 |
| **Total** | | **50** |

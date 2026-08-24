# 📱 Guide des Vues & Modules Fonctionnels d'Immo-Boussole

Ce document propose une présentation détaillée des 20 vues et modules fonctionnels intégrés à l'application web **Immo-Boussole**.

---

## 🗺️ Vue d'Ensemble de l'Architecture Fonctionnelle

Immo-Boussole est structuré autour de 6 domaines fonctionnels majeurs :

```mermaid
flowchart TD
    subgraph M1["1. Catalogue Immobilier & Évaluation"]
        V1["🏠 Tableau de bord (/)"]
        V2["📋 Tableau des annonces (/listings/table)"]
        V3["🔍 Fiche détaillée (/listing/:id)"]
        V4["👀 À voir (/a-voir)"]
        V5["⭐ À visiter (/a-visiter)"]
    end

    subgraph M2["2. Collaboration & Agenda"]
        V6["📇 Gestionnaire de contacts (/contacts)"]
        V7["📅 Gestionnaire de visites (/visites)"]
    end

    subgraph M3["3. Intelligence Géospatiale & Trajets"]
        V8["🗺️ Carte Interactive (/carte)"]
        V9["🚫 Gestion des Zones (/zones)"]
        V10["🚗 Distance & Temps (/distance-temps)"]
        V11["📍 Points d'Intérêt & Commodités (/points-interet)"]
    end

    subgraph M4["4. IA & Sourcing Automatisé"]
        V12["🎯 Profil Idéal IA (/profile/ideal)"]
        V13["🤖 Assistant IA (/chat)"]
        V14["⚡ Recherches Prêtes (/searches/ready)"]
        V15["⏰ Recherches Automatiques (/searches/auto)"]
    end

    subgraph M5["5. Qualité des Données & Maintenance"]
        V16["🔍 Chasse aux duplicats (/duplicates/hunt)"]
        V17["🛠️ Réparations (/listings/repair)"]
    end

    subgraph M6["6. Administration & Paramètres"]
        V18["👥 Gestion Utilisateurs (/admin/users)"]
        V19["⚙️ Maintenance Système (/admin/maintenance)"]
        V20["👤 Profil Utilisateur & OAuth (/profile)"]
    end
```

---

## 1. 🏠 Catalogue Immobilier & Évaluation des Biens

### 1.1. Tableau de Bord (`/`)
- **Route** : `/`
- **Rôle** : Hub central offrant une vue synthétique et globale de l'avancement de votre recherche immobilière.
- **Fonctionnalités clés** :
  - **Cartes KPI & Statistiques** : Compteur en direct des annonces totales, des nouvelles annonces du jour, des biens actifs et des annonces vendues ou retirées des portails.
  - **Flux d'Activité Récent** : Flux chronologique des dernières annonces scrapées ou importées avec aperçu photo, prix et localisation.
  - **Filtres Rapides d'État** : Filtres en un clic par statut (Nouveau, Actif, À voir, À visiter, Archivé, Liste noire).
  - **Suivi des Baisses de Prix** : Indicateurs visuels des évolutions et baisses de prix constatées.

![Tableau de Bord](images/views/dashboard.png)

### 1.2. Tableau des Annonces (`/listings/table`)
- **Route** : `/listings/table`
- **Rôle** : Grille tabulaire haute densité pour le filtrage multicritère, le tri et la gestion par lots.
- **Fonctionnalités clés** :
  - **Barre de Filtres Multicritères** : Filtrage par fourchette de prix, surface minimale, nombre de pièces/chambres, classe DPE, ville/code postal et portail source.
  - **Colonnes Personnalisables** : Affichage au choix des colonnes clés (prix/m², taxe foncière, charges, date d'ajout, score d'évaluation).
  - **Actions Groupées** : Sélection multiple pour marquer « À visiter », archiver, supprimer ou rescraper des annonces en lot.
  - **Changement de Statut Direct** : Modification rapide du statut sans devoir ouvrir la fiche détaillée.

![Tableau des Annonces](images/views/listings_table.png)

### 1.3. Fiche Détaillée du Bien (`/listing/{id}`)
- **Route** : `/listing/{id}`
- **Rôle** : Dossier individuel complet centralisant tous les médias, indicateurs financiers, diagnostics, avis et intégrations tierces.
- **Fonctionnalités clés** :
  - **Galerie Photos & Visionneuse** : Carrousel local haute résolution avec zoom plein écran et plans du bien.
  - **Indicateurs Financiers** : Calcul automatisé du prix au mètre carré (€/m²), estimation des frais de notaire, mensualités de prêt prévisionnelles, taxe foncière et charges de copropriété.
  - **Diagnostics Énergétiques** : Jauges graphiques de Performance Énergétique (DPE) et d'émissions de Gaz à Effet de Serre (GES).
  - **Fiche Agence & Négociateur** : Coordonnées directes avec boutons d'appel immédiat, envoi d'e-mail et contact WhatsApp.
  - **Évaluations Collaboratives** : Système de notation par étoiles indépendant multi-utilisateurs, critères personnalisés (luminosité, calme, agencement) et liste d'avantages/inconvénients.
  - **Gestion des Pièces Jointes** : Téléversement de brochures PDF, diagnostics officiels, plans et correspondances vendeur.
  - **Widget Géorisques Intégré** : Synthèse automatique des risques naturels et technologiques (inondation, séisme, retrait-gonflement des argiles, radon).
  - **Planification de Visite Directe** : Prise de rendez-vous de visite liée au gestionnaire d'agenda.

![Fiche Détaillée du Bien](images/views/listing_detail.png)

### 1.4. À Voir (`/a-voir`)
- **Route** : `/a-voir`
- **Rôle** : Boîte de réception dédiée aux nouvelles annonces importées en attente d'une première qualification.
- **Fonctionnalités clés** :
  - Isole les annonces non traitées pour un tri rapide.
  - Boutons d'action rapide pour basculer vers « À visiter », archiver ou évaluer.

![Vue À Voir](images/views/to_review.png)

### 1.5. À Visiter (`/a-visiter`)
- **Route** : `/a-visiter`
- **Rôle** : Sélection ciblée des biens retenus pour des visites physiques sur place.
- **Fonctionnalités clés** :
  - Liste de présélection des biens prioritaires nécessitant une prise de contact téléphonique ou un rendez-vous.
  - Accès direct à la planification des dates et heures.

![Vue À Visiter](images/views/to_visit.png)

---

## 2. 👥 Collaboration, Contacts & Agenda

### 2.1. Gestionnaire de Contacts (`/contacts`)
- **Route** : `/contacts`
- **Rôle** : Annuaire centralisé des agences immobilières, négociateurs, notaires et vendeurs particuliers.
- **Fonctionnalités clés** :
  - **Annuaire des Agences** : Fiche complète de l'agence (adresse, téléphone, e-mail, site internet).
  - **Profilage des Négociateurs** : Rattachement des agents à leurs agences respectives et historique des échanges.
  - **Historique des Annonces Associées** : Affichage automatique de l'ensemble des biens du catalogue gérés par ce contact.
  - **Synchronisation Google Contacts** : Synchronisation bidirectionnelle avec votre compte Google.

![Gestionnaire de Contacts](images/views/contacts.png)

### 2.2. Gestionnaire de Visites (`/visites`)
- **Route** : `/visites`
- **Rôle** : Planificateur de visites et suivi des comptes-rendus après visite.
- **Fonctionnalités clés** :
  - **Cycle de Vie des Visites** : Suivi des étapes (Planifiée, Effectuée, Annulée, Relance nécessaire).
  - **Vue Calendrier & Agenda** : Vue chronologique des visites à venir avec vignette du bien, adresse et contact de l'agent.
  - **Comptes-Rendus Post-Visite** : Formulaires de débriefing (points forts/faibles sur place, offres de prix émises, photos de visite).
  - **Synchronisation Google Calendar** : Export automatique dans Google Calendar avec adresse géolocalisée et rappels.

![Gestionnaire de Visites](images/views/visits.png)

---

## 3. 🗺️ Intelligence Géospatiale & Trajets

### 3.1. Carte Interactive (`/carte`)
- **Route** : `/carte`
- **Rôle** : Exploration cartographique plein écran de tous les biens du catalogue avec calques dynamiques.
- **Fonctionnalités clés** :
  - **Regroupement en Clusters & Heatmaps** : Regroupement dynamique des annonces par quartier avec infobulles de prix.
  - **Code Couleur par Statut** : Marqueurs distincts selon l'état (Nouveau, Actif, À visiter, Visité, Baisse de prix).
  - **Affichage des Zones** : Superposition des périmètres de recherche cibles et zones interdites.
  - **Calque de Points d'Intérêt** : Affichage des gares, écoles et commodités environnantes.

![Carte Interactive](images/views/interactive_map.png)

### 3.2. Gestion des Zones (`/zones`)
- **Route** : `/zones`
- **Rôle** : Éditeur cartographique de périmètres géographiques personnalisés.
- **Fonctionnalités clés** :
  - **Zones Recherchées (Favorites)** : Tracé de polygones ou cercles de recherche prioritaires.
  - **Zones Interdites (Liste Noire)** : Définition de périmètres d'exclusion (voies bruyantes, zones inondables, secteurs non souhaités). Les annonces situées dans ces périmètres sont automatiquement marquées ou exclues.

![Gestion des Zones](images/views/zones.png)

### 3.3. Distance & Temps de Trajet (`/distance-temps`)
- **Route** : `/distance-temps`
- **Rôle** : Matrice de calcul des distances et temps de transport vers vos lieux du quotidien.
- **Fonctionnalités clés** :
  - **Destinations Clés** : Définition de vos points de référence (lieu de travail, écoles, crèches, proches).
  - **Calcul Multimodal** : Estimation des durées en voiture, à vélo et en transports en commun pour chaque bien.
  - **Seuils d'Alerte** : Signalement visuel des biens dépassant vos limites de trajet acceptables.

![Distance & Temps de Trajet](images/views/commute_times.png)

### 3.4. Points d'Intérêt & Commodités (`/points-interet`)
- **Route** : `/points-interet`
- **Rôle** : Scanner de proximité évaluant l'accès aux commodités du quartier.
- **Fonctionnalités clés** :
  - **Interrogation OpenStreetMap (Overpass API)** : Détection en temps réel des infrastructures (gares TER/RER, arrêts de bus, écoles, supermarchés, boulangeries, pharmacies).
  - **Calcul des Distances à Pied** : Mesure exacte des temps de marche (ex. gare à 5 minutes à pied).

![Points d'Intérêt & Commodités](images/views/points_of_interest.png)

---

## 4. 🤖 IA & Sourcing Automatisé

### 4.1. Synthèse IA « Bien Idéal » (`/profile/ideal`)
- **Route** : `/profile/ideal`
- **Rôle** : Profil de recherche dynamique modélisé par l'IA à partir de vos meilleures évaluations.
- **Fonctionnalités clés** :
  - **Détection des Critères Clés** : Identification automatique des points communs parmi vos biens notés 4 et 5 étoiles (surface terrain minimale, DPE cible, type de chauffage, agencement).
  - **Points Rédhibitoires** : Détection des motifs récurrents d'exclusion sur les annonces rejetées.
  - **Score de Correspondance Automatisé** : Calcul d'un indice de pertinence (0-100%) sur chaque nouvelle annonce par rapport à votre profil idéal.

![Profil du Bien Idéal IA](images/views/ideal_profile.png)

### 4.2. Assistant Conversationnel IA (`/chat`)
- **Route** : `/chat`
- **Rôle** : Interface conversationnelle propulsée par Ollama (ou LLM local) ayant accès direct aux données du catalogue.
- **Fonctionnalités clés** :
  - **Requêtes en Langage Naturel** : Posez des questions telles que *« Quelles maisons 4 pièces avec jardin sont à moins de 350k€ ? »* ou *« Compare l'annonce 12 et 45 sur les charges et le DPE. »*
  - **Conseils de Négociation & Synthèse** : Génération de résumés de biens et de questions ciblées à poser à l'agent immobilier avant la visite.

![Assistant Conversationnel IA](images/views/ai_assistant.png)

### 4.3. Recherches Prêtes (`/searches/ready`)
- **Route** : `/searches/ready`
- **Rôle** : Répertoire de requêtes de recherche préconfigurées sur les portails immobiliers.
- **Fonctionnalités clés** :
  - **Multi-Portails** : Enregistrement d'URL de recherche pour LeBonCoin, SeLoger, Figaro Immobilier, BienIci, LogicImmo, IAD, Notaires, etc.
  - **Forcer la Recherche Immédiate** : Déclenchement à la demande du scraping d'une recherche précise ou de toutes les recherches en parallèle.

![Recherches Prêtes](images/views/ready_searches.png)

### 4.4. Recherches Automatiques Planifiées (`/searches/auto`)
- **Route** : `/searches/auto`
- **Rôle** : Configuration et suivi du planificateur de scraping d'arrière-plan.
- **Fonctionnalités clés** :
  - **Moteur Planifié Toutes les Heures** : Exécution automatique d'arrière-plan de 6h00 à 22h30.
  - **Attribution des Proxies** : Affectation de pools de proxies résidentiels pour contourner les protections anti-bot (Cloudflare, DataDome).
  - **Historique & Journaux d'Exécution** : Suivi des annonces trouvées par cycle, codes HTTP et temps d'exécution.

![Recherches Automatiques Planifiées](images/views/scheduled_searches.png)

---

## 5. 🔍 Qualité des Données & Maintenance

### 5.1. Chasse aux Duplicats (`/duplicates/hunt`)
- **Route** : `/duplicates/hunt`
- **Rôle** : Moteur de détection des annonces en double publiées par différentes agences sur différents portails.
- **Fonctionnalités clés** :
  - **Hachage Perceptuel d'Images (dHash / pHash)** : Comparaison bit-à-bit des photos pour identifier les visuels identiques entre portails concurrents.
  - **Corrélation Floue d'Attributs** : Croisement des surfaces, prix, nombre de pièces et localisation.
  - **Outil de Fusion & Liaison** : Regroupement des doublons sous une fiche unique tout en conservant les liens sources et les écarts de prix constatés.

![Chasse aux Duplicats](images/views/duplicate_hunt.png)

### 5.2. Réparations d'Annonces (`/listings/repair`)
- **Route** : `/listings/repair`
- **Rôle** : Boîte à outils de diagnostic et de nettoyage des données d'annonces.
- **Fonctionnalités clés** :
  - **Correction du Géocodage** : Détection et recalcul des coordonnées GPS manquantes via l'adresse et le code postal.
  - **Récupérateur d'Images** : Nouveau téléchargement des vignettes corrompues ou expirées.
  - **Rescraping des Annonces Anciennes** : Vérification de la disponibilité et actualisation des prix sur les annonces anciennes.

![Réparations d'Annonces](images/views/listings_repair.png)

---

## 6. ⚙️ Gestion Utilisateurs, Administration & Paramètres

### 6.1. Gestion des Utilisateurs (`/admin/users`)
- **Route** : `/admin/users` *(Administrateurs uniquement)*
- **Rôle** : Administration des comptes d'accès à l'application.
- **Fonctionnalités clés** :
  - Création, modification et désactivation des comptes utilisateurs.
  - Contrôle d'accès par rôles (Administrateur vs Utilisateur standard).
  - Consultation et révocation des clés d'API.

![Gestion des Utilisateurs](images/views/user_management.png)

### 6.2. Administration & Maintenance (`/admin/maintenance`)
- **Route** : `/admin/maintenance` *(Administrateurs uniquement)*
- **Rôle** : Surveillance de l'état système, gestion des proxies et sauvegardes.
- **Fonctionnalités clés** :
  - **Moniteur de Proxies** : Test de latence, taux de succès et statut des nœuds résidentiels.
  - **Sauvegarde Intégrale Base & Médias** : Export en un clic de la base SQLite et des photos locales sous forme d'archive ZIP compressée.
  - **Restauration en 1 Clic** : Import d'une archive pour rétablir l'état complet du système.
  - **Nettoyeur de Cache & Logs** : Purge des caches et consultation en direct des journaux d'application.

![Administration & Maintenance](images/views/admin_maintenance.png)

### 6.3. Profil Utilisateur & Sécurité (`/profile`)
- **Route** : `/profile`
- **Rôle** : Paramètres personnels, gestion des identifiants et jetons OAuth.
- **Fonctionnalités clés** :
  - Modification du mot de passe et préférences utilisateur.
  - **Connexion Google OAuth** : Association des jetons Google Calendar et Google Contacts.
  - **Générateur de Clé API** : Génération de Bearer Tokens pour l'extension de navigateur ou les clients MCP externes.

![Profil Utilisateur & Sécurité](images/views/user_profile.png)

---

## 🔗 Guides Wiki Associés

- [Vue d'Ensemble de l'Architecture](Architecture-Overview-FR)
- [Guide de l'Extension Web](WebExtension-Setup-FR)
- [Guide de l'Orchestrateur](Orchestrator-Setup-FR)
- [Installation Docker & Cloudflare](Installation-Docker-FR)
- [Standards de Documentation](Documentation-Standards-FR)

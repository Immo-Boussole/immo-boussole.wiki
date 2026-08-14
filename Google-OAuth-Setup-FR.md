# Guide de Configuration Google OAuth2 (Client ID & Client Secret)

Ce guide vous explique pas à pas comment configurer les intégrations **Google Calendar** et **Google Contacts** dans Immo-Boussole.

---

## Étape 1 : Créer un projet sur Google Cloud Console

1. Connectez-vous à la [Google Cloud Console](https://console.cloud.google.com/).
2. Dans le coin supérieur gauche, cliquez sur le menu déroulant de sélection de projet et cliquez sur **Nouveau projet**.
3. Saisissez un nom de projet (ex. : `Immo-Boussole`) et cliquez sur **Créer**.

---

## Étape 2 : Activer les APIs Google Calendar et Google People (Contacts)

1. Dans le menu de navigation à gauche, allez dans **APIs et services** > **Bibliothèque**.
2. Recherchez **Google Calendar API**, cliquez dessus, puis cliquez sur **Activer**.
3. Retournez dans la Bibliothèque, recherchez **Google People API**, cliquez dessus, puis cliquez sur **Activer**.

---

## Étape 3 : Configurer l'écran de consentement OAuth

Avant de générer les identifiants, vous devez configurer l'écran présenté lors de l'authentification.

1. Allez dans **APIs et services** > **Écran de consentement OAuth**.
2. Sélectionnez le type d'utilisateur :
   - **Interne** : Si vous utilisez Google Workspace au sein d'une organisation.
   - **Externe** : Si vous utilisez un compte personnel standard `@gmail.com`. Sélectionnez **Externe** et cliquez sur **Créer**.
3. Remplissez les champs obligatoires :
   - **Nom de l'application** : `Immo-Boussole`
   - **Adresse e-mail d'assistance utilisateur** : Sélectionnez votre adresse e-mail.
   - **Coordonnées du développeur** : Saisissez votre adresse e-mail.
4. Cliquez sur **Enregistrer et continuer** pour passer la section "Champs d'application" (Scopes).
5. **Important (si Externe) :** Dans l'onglet **Utilisateurs test**, ajoutez l'adresse e-mail du compte Google que vous souhaitez synchroniser. Cliquez sur **Enregistrer et continuer**.

---

## Étape 4 : Créer les identifiants OAuth 2.0

1. Allez dans **APIs et services** > **Identifiants**.
2. Cliquez sur **Créer des identifiants** en haut, puis sélectionnez **ID client OAuth**.
3. Dans la liste déroulante **Type d'application**, sélectionnez **Application Web**.
4. Remplissez le formulaire :
   - **Nom** : `Immo-Boussole Web Client`
   - **Origines JavaScript autorisées** :
     Ajoutez l'URL de base de votre instance :
     - `https://votre-domaine.com` (remplacez par votre domaine réel)
     - `http://localhost:8000` (pour le développement local)
   - **URI de redirection autorisés** :
     Ajoutez les URLs complètes de rappel de votre instance :
     - `https://votre-domaine.com/api/auth/google/callback`
     - `https://votre-domaine.com/api/v1/auth/google/callback`
     - `http://localhost:8000/api/auth/google/callback`
     - `http://localhost:8000/api/v1/auth/google/callback`
5. Cliquez sur **Créer**.

---

## Étape 5 : Enregistrer les identifiants dans l'application

Une fois le client OAuth créé, une fenêtre modale affiche votre **Client ID** et votre **Client Secret**.

Vous pouvez les enregistrer dans la page Maintenance (`/admin/maintenance`) de deux façons :

### Option A : Saisie manuelle
- Copiez la valeur du **Client ID** et collez-la dans le champ **Google Client ID**.
- Copiez la valeur du **Client Secret** et collez-la dans le champ **Google Client Secret**.
- Cliquez sur **Enregistrer les clés**.

### Option B : Coller le contenu du fichier credentials.json (Recommandé)
1. Sur la page des identifiants Google Cloud Console, cliquez sur l'icône de téléchargement **Télécharger le fichier JSON** pour votre client Web.
2. Ouvrez le fichier JSON téléchargé (souvent nommé `client_secret_xxxxxx.json`) dans un éditeur de texte.
3. Copiez l'intégralité du contenu du fichier.
4. Collez-le dans la zone de texte **OU coller directement le contenu du fichier credentials.json**.
5. Cliquez sur **Enregistrer les clés**.

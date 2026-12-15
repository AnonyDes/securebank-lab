# Mettre SecureBank Lab en ligne avec GitHub et Vercel

Le site comprend une interface, une API Express et une base PostgreSQL. La configuration Vercel sert le site et l'API ; il faut aussi relier une base PostgreSQL distante avant le premier déploiement.

## 1. Créer un dépôt GitHub pour ce projet

1. Sur GitHub, crée un dépôt **privé** nommé `securebank-lab` (sans README, licence ni `.gitignore` précréés).
2. Dans un terminal ouvert dans le dossier du projet, initialise le dépôt et prépare le premier commit :

   ```powershell
   git init
   git add .
   git status
   ```

3. Vérifie que `.env` n'apparaît pas dans les fichiers à ajouter, puis valide le commit :

   ```powershell
   git commit -m "Prepare SecureBank Lab for Vercel"
   git branch -M main
   git remote add origin https://github.com/TON-COMPTE/securebank-lab.git
   git push -u origin main
   ```

   Remplace `TON-COMPTE` par ton nom de compte GitHub. Ne publie jamais `.env` ni les mots de passe.

## 2. Créer la base PostgreSQL

1. Dans Vercel, ouvre **Storage** et ajoute une base PostgreSQL via l'intégration **Neon** (ou un autre fournisseur PostgreSQL).
2. Dans les paramètres de connexion du fournisseur, copie l'URL **poolée** dans une variable Vercel `DATABASE_URL`.
3. Copie aussi l'URL **directe, sans pooler** dans une variable `DIRECT_URL`. Prisma l'utilise pour appliquer les migrations.
4. Ajoute ces variables aux environnements de déploiement concernés. Pour les aperçus, utilise de préférence une base ou une branche de base distincte de la production.

## 3. Importer le dépôt dans Vercel

1. Dans Vercel, choisis **Add New → Project**.
2. Connecte GitHub si nécessaire, puis sélectionne `securebank-lab` et clique **Import**.
3. Garde le dossier racine du projet. Vercel lit `vercel.json` : le build compile le site, génère Prisma et applique les migrations PostgreSQL.
4. Avant de lancer le déploiement, ajoute `DATABASE_URL`, `DIRECT_URL` et `SESSION_SECRET` dans **Environment Variables**. Crée `SESSION_SECRET` avec au moins 32 caractères aléatoires ; ne réutilise pas le secret local.
5. Clique **Deploy**. Vercel donne ensuite une adresse publique en `vercel.app`. Chaque nouveau push sur `main` déclenchera un nouveau déploiement.

## 4. Après le déploiement

- Ouvre `/api/health` sur le domaine Vercel et vérifie que la réponse indique `"status":"ok"` et `"database":"connected"`.
- Crée un compte de démonstration sur le site. Le seed fourni dans le projet est réservé au développement et refuse la production.
- Le projet est un prototype bancaire fictif : ne saisis pas de données réelles et n'y connecte pas de fonds.

Les plans gratuits des hébergeurs et bases de données ont des limites et peuvent changer. Vérifie leurs conditions dans les tableaux de bord avant de choisir un plan payant.

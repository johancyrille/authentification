# Authentification - Better Auth Integration

Un système d'authentification complet utilisant Better Auth avec Next.js, Prisma et PostgreSQL.

## 🚀 Fonctionnalités

- ✅ **Authentification Email/Mot de passe** avec validation
- ✅ **Magic Link** (connexion sans mot de passe)
- ✅ **OAuth GitHub** et **Google**
- ✅ **Base de données PostgreSQL** avec Prisma
- ✅ **Envoi d'emails** via Resend
- ✅ **Interface moderne** avec Tailwind CSS

## 🛠️ Installation

1. **Cloner le projet**
   ```bash
   git clone <repository-url>
   cd authentification
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   ```

3. **Configurer la base de données**
   ```bash
   # Créer une base PostgreSQL
   # Puis configurer la variable DATABASE_URL dans .env
   ```

4. **Configurer les variables d'environnement**
   ```bash
   cp .env.example .env
   # Éditer .env avec vos valeurs
   ```

5. **Appliquer les migrations Prisma**
   ```bash
   npx prisma migrate deploy
   ```

6. **Démarrer le serveur de développement**
   ```bash
   npm run dev
   ```

## 🔧 Configuration

### Variables d'environnement requises

Copiez `.env.example` vers `.env` et configurez :

```env
# Base de données
DATABASE_URL="postgresql://username:password@localhost:5432/authentification"

# Better Auth
BETTER_AUTH_URL="http://localhost:3000"
BETTER_AUTH_SECRET="votre-cle-secrete-unique"

# Email (Resend)
RESEND_API_KEY="re_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

### Variables OAuth (optionnelles)

Pour activer GitHub et Google :

```env
# GitHub OAuth
GITHUB_CLIENT_ID="votre-client-id-github"
GITHUB_CLIENT_SECRET="votre-client-secret-github"

# Google OAuth
GOOGLE_CLIENT_ID="votre-client-id-google"
GOOGLE_CLIENT_SECRET="votre-client-secret-google"
```

## 📋 Configuration OAuth

### GitHub
1. Allez sur [GitHub Settings > Developer settings > OAuth Apps](https://github.com/settings/developers)
2. Créez une nouvelle OAuth App :
   - **Homepage URL**: `http://localhost:3000`
   - **Authorization callback URL**: `http://localhost:3000/api/auth/callback/github`

### Google
1. Allez sur [Google Cloud Console](https://console.cloud.google.com/)
2. Créez un projet ou sélectionnez-en un
3. Activez l'API Google+ et créez des credentials OAuth 2.0
4. Configurez les URLs de redirection

## 🧪 Test

Visitez `http://localhost:3000` pour tester l'authentification.

## 📁 Structure du projet

```
authentification/
├── app/
│   ├── api/auth/[...all]/route.ts    # Routes Better Auth
│   ├── page.tsx                      # Page d'accueil avec formulaire
│   └── inscription/page.tsx          # Page d'inscription
├── lib/
│   ├── auth.ts                       # Configuration Better Auth serveur
│   ├── auth-client.ts                # Client Better Auth
│   ├── prisma.ts                     # Client Prisma
│   └── resend.ts                     # Configuration Resend
├── prisma/
│   ├── schema.prisma                 # Schéma base de données
│   └── migrations/                   # Migrations Prisma
└── .env.example                      # Template variables d'environnement
```

## 🗄️ Schéma base de données

Le projet utilise 4 modèles principaux :
- **User**: Utilisateurs
- **Session**: Sessions utilisateur
- **Account**: Comptes OAuth liés
- **Verification**: Tokens de vérification

## 📧 Service Email

Utilise Resend pour l'envoi des Magic Links. Configurez votre clé API dans `.env`.

## 🤝 Contribution

1. Fork le projet
2. Créez une branche feature (`git checkout -b feature/AmazingFeature`)
3. Committez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Pushez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

## 📄 Licence

Ce projet est sous licence MIT.

# DBS Morocco Marketing Control Center

Application web professionnelle pour centraliser le suivi marketing de DBS Morocco : réseaux sociaux, plan éditorial, emailing Brevo, sociétés contactées, Ads, blog, SEO, supports, validations client et rapports mensuels.

## Stack

- Next.js 16 avec App Router
- React 19 et TypeScript
- Tailwind CSS 4
- Prisma et PostgreSQL
- Recharts pour les graphiques
- Zod pour la validation API
- Brevo API pour la synchronisation emailing
- SheetJS prêt pour les exports Excel

## Lancer en local

```bash
npm install
cp .env.example .env
npx prisma generate
npm run dev
```

Ouvrir ensuite `http://localhost:3000`.

## Base de données

1. Créer une base PostgreSQL `dbs_morocco`.
2. Mettre à jour `DATABASE_URL` dans `.env`.
3. Lancer la migration :

```bash
npx prisma migrate dev --name init
```

Le schéma Prisma inclut les modèles principaux : utilisateurs, publications sociales, campagnes emailing, sociétés, campagnes Ads, articles de blog, actions SEO, mots-clés, supports, validations, rapports mensuels et audit log.

## Brevo

Ajouter la clé API dans `.env` :

```bash
BREVO_API_KEY="xkeysib-..."
```

La route `GET /api/brevo/campaigns` récupère les campagnes email depuis Brevo. Sans clé API, elle renvoie un état mock explicite pour faciliter le développement local.

## Modules livrés dans l'interface

- Dashboard global avec statistiques clés et graphiques.
- Module réseaux sociaux avec statuts, performances et vérification par lien.
- Plan éditorial mensuel avec vue calendrier et contrôles d'export.
- Emailing / Brevo avec métriques, synchronisation et suivi de prospection.
- Sociétés contactées avec statut commercial.
- Publicité Ads avec budgets, dépenses et résultats.
- Blog avec champs SEO.
- SEO avec actions réalisées et tableau de mots-clés.
- Supports électroniques centralisés.
- Validations client.
- Rapports mensuels PDF / Excel.
- Rôles et paramètres de sécurité.

## Prochaines étapes recommandées

1. Brancher les écrans sur Prisma au lieu des données locales dans `src/lib/data.ts`.
2. Ajouter NextAuth avec credentials ou fournisseur SSO selon l'organisation DBS.
3. Implémenter les exports PDF avec Puppeteer ou React PDF.
4. Implémenter les exports Excel avec SheetJS.
5. Ajouter un stockage fichiers local ou S3 pour les supports.

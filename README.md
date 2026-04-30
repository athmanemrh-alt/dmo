# Backend SGDI — Node.js TypeScript Express MySQL

Ce dossier est le backend professionnel destiné à remplacer progressivement le stockage navigateur de `IRONGS-BASE-OFFICIEL.html`.

## Structure

```text
src/
  app.ts
  server.ts
  config/
  middlewares/
  models/
  services/
  controllers/
  routes/
database/
  schema.sql
  seed.sql
docs/
  ANALYSE_PLATEFORME.md
  API.md
```

## Installation locale

```bash
cp .env.example .env
npm install
npm run db:schema
npm run db:seed
npm run dev
```

## Comptes initiaux

En développement :

- `admin / admin`
- `rh / rh`
- `dispatch / dispatch`
- `materiel / materiel`

À changer immédiatement en production.

## Déploiement OVH

Prévoir :

- VPS OVH Ubuntu ;
- Node.js LTS ;
- MySQL 8 ou MariaDB ;
- Nginx ;
- Certbot HTTPS ;
- sauvegarde quotidienne de la base et du dossier documents.

## Prochaine étape

Le branchement immédiat est en place via `/api/legacy`.

Pour utiliser l’interface officielle avec le backend :

```bash
npm run dev
```

Puis ouvrir :

```text
http://localhost:8080/
```

Le fichier `IRONGS-BASE-OFFICIEL.html` est servi par Express avec injection automatique de la base centrale.

Ensuite, brancher progressivement les modules sur les routes normalisées :

1. Authentification ;
2. Employés / fiches de position ;
3. Sites / affectations ;
4. Pointage ;
5. Matériel / dotation ;
6. Main courante ;
7. Finance / paie ;
8. Administration.
# dmo

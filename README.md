# SmartStage

## Informations sur les étudiants

- **Nom et Prénom étudiant 1 :** BAALLA Kaoutar
- **Nom et Prénom étudiant 2 :** ELAOUANI Nouhaila
- **Établissement :** EST Béni Mellal
- **Filière :** Bachelor 2IADS

---

## Présentation du projet

SmartStage est une application web permettant de consulter les offres de stage à travers une API développée avec NestJS et une interface utilisateur réalisée avec React.

## Technologies utilisées

- React
- NestJS
- Prisma ORM
- MySQL
- TypeScript
- Node.js

---

## Structure du projet

```text
SmartStage/
│
├── smartstage-React/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── smartstage-api/
│   ├── src/
│   ├── prisma/
│   ├── package.json
│   └── .env
│
├── .gitignore
└── README.md
```

---

# Installation et lancement du projet

## 1. Prérequis

- Node.js 22 LTS
- npm
- pnpm 10
- XAMPP
- MySQL

## 2. Configuration de la base de données

1. Ouvrir XAMPP.
2. Démarrer Apache et MySQL.
3. Accéder à phpMyAdmin : `http://localhost/phpmyadmin`
4. Créer la base de données `smartstage`.
5. Exécuter le script SQL pour créer la table `stages` et insérer les données.

## 3. Lancement du Backend (NestJS)

Ouvrir un terminal dans le dossier `smartstage-api` :

```bash
pnpm install
```

Configurer le fichier `.env` :

```env
DATABASE_URL="mysql://root:@localhost:3306/smartstage"
```

Générer le client Prisma :

```bash
pnpm exec prisma generate
```

Démarrer le serveur :

```bash
pnpm run start:dev
```

L'API est accessible à l'adresse :

`http://localhost:3000/stages`

## 4. Lancement du Frontend (React)

Ouvrir un deuxième terminal dans le dossier `smartstage-React` :

```bash
npm install
```

Démarrer l'application :

```bash
npm run dev
```

L'application est accessible à l'adresse :

`http://localhost:5173`

## 5. Vérification

- Vérifier que MySQL est démarré dans XAMPP.
- Vérifier que le serveur Backend fonctionne.
- Vérifier que le Frontend est accessible.
- Consulter les offres de stage depuis l'interface React.

---

## Auteur

Projet réalisé dans le cadre du TP n°2 – Architecture Web pour IA.

**EST Béni Mellal – Bachelor 2IADS**

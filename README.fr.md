<div align="center">

  <img src="assets/logo.png" alt="Tampyo" width="260">

  <h3>La carte de fidélité de votre commerce, dans Apple Wallet et Google Wallet.</h3>

  <p>
    <img alt="Statut : avant lancement" src="https://img.shields.io/badge/Statut-Avant_lancement-30363D?style=flat-square">
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-30363D?style=flat-square&logo=typescript&logoColor=white">
    <img alt="Next.js" src="https://img.shields.io/badge/Next.js-30363D?style=flat-square&logo=nextdotjs&logoColor=white">
    <img alt="Fastify" src="https://img.shields.io/badge/Fastify-30363D?style=flat-square&logo=fastify&logoColor=white">
    <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-30363D?style=flat-square&logo=postgresql&logoColor=white">
    <img alt="Apple Wallet" src="https://img.shields.io/badge/Apple_Wallet-30363D?style=flat-square&logo=apple&logoColor=white">
    <img alt="Google Wallet" src="https://img.shields.io/badge/Google_Wallet-30363D?style=flat-square&logo=google&logoColor=white">
  </p>

  <p>
    <a href="https://tampyo.fr"><strong>tampyo.fr</strong></a>
    &nbsp;·&nbsp;
    <a href="README.md">English version</a>
  </p>

  <img src="assets/hero.png" alt="Le tableau de bord d'une pizzeria de démonstration, avec ses passages sur 30 jours, à côté d'un iPhone qui montre sa carte : 5 tampons sur 10" width="100%">

</div>

> Ce dépôt ne contient que de la documentation et des visuels ; le code source de Tampyo est propriétaire.

## Tampyo, c'est quoi

Vous avez déjà une carte en carton, et vos clients l'oublient, la perdent ou la passent à la machine. Tampyo la met dans leur téléphone, à côté de leur carte bancaire.

**Pour vous.** Vous créez votre carte, à tampons ou à points, vous imprimez votre affiche de comptoir, et vous créditez les achats depuis un téléphone ou une tablette. Votre tableau de bord vous dit qui revient, et quand. Avec le plan Pro, vous écrivez aux clients qui l'ont accepté : une annonce, un mot pour leur anniversaire.

**Pour vos clients.** Ils scannent l'affiche, remplissent un court formulaire et ajoutent la carte à leur téléphone. Rien à installer, et le solde se met à jour tout seul après chaque passage.

## Comment ça marche

<table>
  <tr>
    <td width="20%"><img src="assets/step-1-poster.png" alt="Affiche de comptoir d'un institut de démonstration, avec son QR code"></td>
    <td width="20%"><img src="assets/step-2-signup.png" alt="Formulaire d'inscription sur téléphone, aux couleurs de l'institut"></td>
    <td width="20%"><img src="assets/step-3-wallet.png" alt="Carte de fidélité sur un iPhone, 41 points sur 100"></td>
    <td width="20%"><img src="assets/step-4-till.png" alt="Écran de caisse qui scanne le QR code de la cliente"></td>
    <td width="20%"><img src="assets/step-5-reward.png" alt="Écran de caisse : 104 points, un soin offert à remettre"></td>
  </tr>
  <tr>
    <td valign="top"><strong>1. Scanner.</strong> Votre client scanne l'affiche.</td>
    <td valign="top"><strong>2. S'inscrire.</strong> Un court formulaire, un code par e-mail.</td>
    <td valign="top"><strong>3. Ajouter.</strong> La carte entre dans son téléphone.</td>
    <td valign="top"><strong>4. Créditer.</strong> En caisse, vous scannez sa carte et entrez le montant.</td>
    <td valign="top"><strong>5. Offrir.</strong> Le palier atteint, la caisse vous propose la récompense.</td>
  </tr>
</table>

Ce qui se passe en caisse et, l'instant d'après, sur le téléphone de votre cliente :

<div align="center">
  <img src="assets/scan-to-pass.gif" alt="À gauche, la caisse scanne un QR code, trouve Julie Martin et ajoute 18 points. À droite, sa carte passe de 41 à 59 points et une notification s'affiche" width="620">
</div>

<sub>La caisse est la vraie application, qui lit un vrai QR code. Le téléphone est l'aperçu de la carte dessiné par Tampyo, pas l'enregistrement d'un appareil. Les commerces et les clients montrés ici sont fictifs.</sub>

## En images

<table>
  <tr>
    <td colspan="2"><img src="assets/dashboard.png" alt="Tableau de bord : clients actifs, passages par jour sur 30 jours, heures d'affluence, part des clients qui reviennent"><br><sub><strong>Le tableau de bord.</strong> Vos passages comparés à la période d'avant, vos heures d'affluence, vos clients qui reviennent.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/editor-stamps.png" alt="Réglage d'une carte à tampons, avec l'aperçu sur iPhone d'une carte rouge de pizzeria"><br><sub><strong>Votre carte, à tampons.</strong> L'aperçu suit chaque réglage.</sub></td>
    <td width="50%"><img src="assets/editor-points.png" alt="Réglage d'une carte à points, avec l'aperçu sur iPhone d'une carte rose d'institut"><br><sub><strong>Votre carte, à points.</strong> Vous fixez la règle, la caisse compte.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="assets/dashboard-mobile.png" alt="Le tableau de bord sur téléphone" width="260"><br><sub><strong>Aussi sur votre téléphone.</strong></sub></td>
    <td width="50%"><img src="assets/pricing.png" alt="Tarifs : gratuit jusqu'à 50 clients, Pro à 29 euros par mois"><br><sub><strong>Les tarifs.</strong> Gratuit jusqu'à 50 clients.</sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
  client(["Téléphone du client"])
  commercant(["Commerçant"])

  subgraph monorepo["Monorepo Turborepo"]
    web["Site et application<br/>Next.js, React"]
    api["API<br/>Fastify, TypeScript"]
    passes["Générateur de cartes<br/>paquet TypeScript"]
    donnees["Accès aux données<br/>Prisma"]
  end

  db[("PostgreSQL<br/>Supabase")]
  auth["Supabase Auth"]
  stripe["Stripe"]
  wallets["Apple Wallet<br/>Google Wallet"]

  commercant --> web
  client --> web
  web --> api
  web --> auth
  api --> auth
  api --> donnees --> db
  api --> passes --> wallets
  api --> stripe
  wallets -- "mises à jour" --> client
```

Le navigateur ne lit jamais la base : toute donnée passe par l'API, qui décide de qui peut voir quoi. Les raisons des principaux choix sont dans [docs/architecture.md](docs/architecture.md) (en anglais).

## Ce qui a demandé du travail

- **Apple Wallet sans bibliothèque de cartes.** La bibliothèque habituelle entraînait des dépendances visées par des avis de sécurité. Je l'ai remplacée par un petit paquet maison, pour la création comme pour les mises à jour, et j'ai comparé son résultat à celui d'un outil de référence indépendant.
- **Deux wallets, une seule vérité.** Apple et Google ne mettent pas une carte à jour de la même façon, et l'un des deux efface tout ce qu'une mise à jour oublie. La base garde l'état complet de chaque carte, et tout est reconstruit à partir d'elle.
- **Tampons et points, un seul modèle.** Dans les deux cas : un solde, une règle, des paliers. « Une pizza = 1 tampon » et « 1 € = 10 points » suivent le même chemin, et l'affiche, la caisse et la carte appliquent la même règle.
- **Une caisse pensée pour la file d'attente.** Scanner ou taper un code court, entrer le montant, c'est fini. Les mêmes points ne paient jamais deux récompenses, même si deux appareils valident au même instant.
- **Chaque commerce chez soi, et vos clients protégés.** Une demande ne porte que sur le commerce qui la fait. Vos écrans ne montrent ni l'e-mail ni la date de naissance d'un client, et recevoir vos messages demande un accord à part.
- **Des tests qui doivent d'abord échouer.** Environ 1 400 tests automatisés, plus des parcours complets sous Chromium et WebKit. Quand un test protège un correctif, je retire le correctif pour vérifier que le test échoue. Aucun test ne peut joindre un vrai service.

## Technologies

| Couche | Outils |
|---|---|
| Site et application | Next.js 16, React 19, Tailwind CSS 4, Framer Motion |
| API | Fastify 5, TypeScript, Zod |
| Données | PostgreSQL, Prisma, Supabase |
| Wallets | Cartes Apple Wallet, API Google Wallet |
| Paiements et e-mails | Stripe, Resend |
| Qualité | Vitest, Testing Library, Playwright, GitHub Actions |
| Hébergement | Vercel, Railway |
| Monorepo | Turborepo, espaces de travail npm |

## Où en est Tampyo

Tampyo n'est pas encore ouvert. Le site est en ligne ; l'inscription, pas encore.

- **Déjà construit :** tableau de bord et statistiques, réglage de la carte, caisse, inscription des clients, affiche de comptoir, annonces et messages d'anniversaire, abonnements.
- **Avant l'ouverture :** valider Apple Wallet sur de vrais appareils avec un compte développeur Apple, obtenir l'accord de Google pour publier les cartes, passer les paiements en réel.
- **Ensuite :** une fiche par client, et des messages automatiques comme « plus qu'un tampon ».

## À propos

J'ai conçu, développé et déployé Tampyo seul : produit, design, interface, serveur et infrastructure. Pour en savoir plus : [mon profil GitHub](https://github.com/ethanbdrd) et [tampyo.fr](https://tampyo.fr).

## Contact

- **Vous tenez un commerce :** tout est expliqué sur [tampyo.fr](https://tampyo.fr).
- **Pour le reste :** [ethan.baudrand@proton.me](mailto:ethan.baudrand@proton.me)

---

<sub>© 2026 Ethan Baudrand. Tous droits réservés. Voir [LICENSE](LICENSE). Apple Wallet est une marque d'Apple Inc. Google Wallet est une marque de Google LLC. Tampyo n'est affilié à aucune des deux.</sub>

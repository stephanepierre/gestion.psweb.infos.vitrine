# PS-Web Gestion — Plateforme SaaS multi-tenant

> Projet professionnel : gestion complète pour artisans et PME (devis, factures, projets, tâches, paiements, portail client).  
> **Repo principal privé** — ce README décrit le projet et les choix techniques.

---

## Contexte

**PS-Web Gestion** est une application SaaS **multi-tenant** pour TPE/PME (artisans, prestataires de services). Elle couvre le cycle complet : devis, signature électronique, facturation, paiements en ligne, projets, tâches, support client, portail client et **mode terrain** (devis + paiement sur mobile chez le client).

- **Cible** : une organisation = un tenant, isolation stricte des données (RLS, `organisation_id`).
- **Modèle** : double facturation (abonnements plateforme vs facturation des organisations vers leurs clients).
- **Modules** : fonctionnalités activables par organisation (terrain, projets/tâches, portail client, support, contrats, analytics, etc.).

---

## Stack technique

| Domaine | Technologies |
|--------|---------------|
| Frontend / API | Next.js 16 (App Router), React 19, TypeScript |
| Base de données | Supabase (PostgreSQL), RLS multi-tenant |
| Auth | Supabase Auth (email/password, OAuth Google/LinkedIn) |
| Paiements | Stripe (factures, webhooks, abonnements, paiement terrain) |
| Hébergement | Vercel |
| PWA | next-pwa, Web Push (VAPID), mode offline partiel |
| Styles | SCSS Modules, design system interne |

---

## Fonctionnalités principales

- **Devis** : création, numérotation auto, signature électronique, expiration, passage en facture.
- **Factures** : génération depuis devis, Stripe (liens de paiement, webhooks), PDF, fractionnement, TVA B2B/B2C.
- **Projets & tâches** : Kanban, assignation, priorités, liaison devis/projets.
- **Mode terrain** : devis sur mobile, signature, paiement immédiat (Stripe), usage hors ligne puis synchronisation.
- **Portail client** : accès dédié (devis, factures, paiement en ligne, contrats, support).
- **Contrats & garanties** : modèles, signature électronique, rappels.
- **Support** : tickets, commentaires, pièces jointes.
- **Packs d’heures** : gestion et déductions.
- **Notifications** : in-app + Web Push (VAPID).
- **Rappels automatiques** : devis, factures, rendez-vous (email + push).
- **Analytics** : statistiques, filtres, export PDF.
- **Rôles** : Super Admin, Owner, Admin, Staff, Comptable, Client — avec permissions et modules.

---

## Points techniques mis en avant

- **Multi-tenant** : isolation par `organisation_id`, RLS sur les tables métier, routes API tenant-aware.
- **Sécurité** : HTTPS, RLS, vérification auth + rôle + module sur les routes, pas de fuite inter-tenant.
- **PWA** : installable, notifications push, cache pour usage terrain offline.
- **Double facturation** : abonnements PS-Web (Stripe plateforme) vs facturation des organisations vers leurs clients (Stripe par org).
- **Conformité** : facturation électronique B2B (intégration type Billit), RGPD (données personnelles, préférences).

---

## Captures d’écran (à ajouter)

Les images ci-dessous sont à placer dans un dossier `docs/` ou `screenshots/` au sein du repo vitrine, puis référencées dans le README.

### 1. `docs/screenshot-dashboard.png`  
**Contenu** : Vue du **tableau de bord** après connexion (dashboard principal avec widgets / résumés selon le rôle).  
**Objectif** : montrer l’interface principale et le niveau de finition.

### 2. `docs/screenshot-devis-factures.png`  
**Contenu** : **Liste des devis** ou **liste des factures** (avec statuts, filtres visibles).  
**Objectif** : montrer le cœur métier (devis/facturation).

### 3. `docs/screenshot-terrain.png`  
**Contenu** : **Mode terrain** sur mobile (ou vue mobile du flux devis terrain / paiement).  
**Objectif** : illustrer le volet mobile et terrain.

### 4. `docs/screenshot-portail-client.png`  
**Contenu** : **Portail client** (vue client : liste de ses devis/factures ou page de détail).  
**Objectif** : montrer la séparation des espaces (organisation vs client).

### 5. `docs/screenshot-kanban.png` (optionnel)  
**Contenu** : **Vue Kanban des tâches** (colonnes type À faire / En cours / Terminé).  
**Objectif** : montrer la gestion de projet.

---

## Structure du repo vitrine (suggestion)
psweb-gestion-showcase/
├── README.md # Ce contenu
├── docs/
│ ├── screenshot-dashboard.png
│ ├── screenshot-devis-factures.png
│ ├── screenshot-terrain.png
│ ├── screenshot-portail-client.png
│ └── screenshot-kanban.png
└── (pas de code source)

--- 

## Aperçu

| Dashboard | Devis & factures | Mode terrain |
|-----------|------------------|--------------|
| ![Dashboard](docs/screenshot-dashboard.png) | ![Devis](docs/screenshot-devis-factures.png) | ![Terrain](docs/screenshot-terrain.png) |

| Portail client | Tâches (Kanban) |
|----------------|-----------------|
| ![Portail](docs/screenshot-portail-client.png) | ![Kanban](docs/screenshot-kanban.png) |

---

Auteur
Stéphane PIERRE — PS-Web
Site : psweb.fr · Contact : contact@psweb.fr


---

## Résumé des images à préparer

| Fichier | Emplacement suggéré | Ce que ça doit montrer |
|--------|----------------------|-------------------------|
| **screenshot-dashboard.png** | `docs/screenshot-dashboard.png` | Tableau de bord principal (widgets, résumés). |
| **screenshot-devis-factures.png** | `docs/screenshot-devis-factures.png` | Liste devis ou factures avec statuts/filtres. |
| **screenshot-terrain.png** | `docs/screenshot-terrain.png` | Écran mode terrain sur mobile (devis ou paiement). |
| **screenshot-portail-client.png** | `docs/screenshot-portail-client.png` | Portail client : liste ou détail devis/factures. |
| **screenshot-kanban.png** | `docs/screenshot-kanban.png` | Vue Kanban des tâches (colonnes de statut). |

Tu peux réduire à 2–3 images (dashboard + devis/factures + terrain) si tu veux garder le README très court. Les libellés et chemins (`docs/`, noms de fichiers) sont à adapter si tu choisis une autre arborescence pour le repo vitrine.

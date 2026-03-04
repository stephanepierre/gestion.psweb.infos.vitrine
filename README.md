# PS-Web Gestion — Plateforme SaaS multi-tenant

https://gestions.psweb.fr/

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

Auteur
Stéphane PIERRE — PS-Web
Site : psweb.fr · Contact : contact@psweb.fr
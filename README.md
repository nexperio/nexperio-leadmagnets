# Nexperio — Lead Magnets

La **Clinique Nexperio** : landing + outils de génération de leads pour PME & ETI françaises, sous la persona du *Docteur Digital* (docdigital.fr) et le look & feel de nexperio.com.

## Contenu (v1)
Application statique autonome (`index.html`, sans build) :
- **A1 — Bilan de Santé IA** : diagnostic interactif 10 questions, scoring RATIA, ordonnance personnalisée par verticale × taille d'entreprise.
- **B1** — Calculateur de marge eCommerce.
- **B2** — Calculateur du coût d'un recrutement.
- **B3** — Calculateur ROI d'automatisation.

## Capture des leads
Insertion anonyme (write-only) dans Supabase `nexperio site` → table `public.lead_magnet_contacts`.
- INSERT anon autorisé (email valide + `magnet_key`), **aucune** lecture anon (anti-scrape).
- ⚠️ L'insert se fait **sans** `.select()` / `return=representation` (pas de policy SELECT anon).

## Déploiement
Aucun build. Vercel sert `index.html` en statique (voir `vercel.json`).
Importer ce repo dans la team Vercel *Nexperio projects* → projet dédié `nexperio-leadmagnets` (ne jamais toucher aux projets `nexperio` / `nexperio.tech`). Brancher un sous-domaine (ex. `go.nexperio.com`) via CNAME.

## Univers de marque
- Illustrations/persona : look Dr Digital (Pixar/3D chaleureux, crème + teal + or).
- Landing/UI : minimal clinique nexperio.com (blancs, seringue, whitespace) pour lier les deux univers.
- CTA sortants → nexperio.com / nexperio.tech.

Les 11 lead magnets complets, cas CARL et specs sont suivis sur l'issue **NEX-28**.

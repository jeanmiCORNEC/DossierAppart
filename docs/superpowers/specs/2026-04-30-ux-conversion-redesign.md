# Spec — Refonte UX/UI conversion DossierAppart

**Date :** 2026-04-30
**Objectif :** Améliorer le taux de conversion (visiteurs Google Ads → achat) en corrigeant les deux points de chute principaux : la landing page (pas de clic CTA) et la page d'upload (pas d'upload).

---

## Contexte

- **Trafic :** Google Ads exclusivement → visiteurs à forte intention
- **Cible :** Particuliers en recherche d'appartement, stressés, en compétition avec d'autres candidats
- **Prix :** 4,9€ TTC, paiement unique via Stripe
- **Positionnement validé :** Double bénéfice — protection contre le vol d'identité + dossier professionnel qui impressionne le propriétaire
- **Clients actuels :** 0 → pas de vraie social proof disponible
- **Pays supportés :** 🇫🇷 France, 🇧🇪 Belgique, 🇨🇭 Suisse

---

## Problèmes identifiés

### Landing page
1. H1 négatif ("Ne laissez pas...") — message de peur sans bénéfice positif
2. Modale de sélection de pays avant le CTA — friction inutile (2 clics avant de commencer)
3. Badge "Données supprimées sous 24h" en position hero — peut inquiéter au lieu de rassurer
4. FeatureGrid : 4 icônes identiques (même SVG bouclier répété — bug visuel)
5. HowItWorks : étape 2 = "Payez" (mot psychologiquement lourd) + aucun CTA en bas de section
6. TestimonialsSection : 3 témoignages fictifs (Thomas, Sophie, Marc) + stats inventées — risque légal (pratiques commerciales trompeuses, art. L121-1 Code de la consommation)
7. Aucune FAQ pour répondre aux objections des visiteurs
8. Aucune garantie affichée

### Page d'upload
1. Pas de guidance sur quels documents fournir
2. Wording technique : "pièces", "Ajouter ce document sécurisé"
3. Pas de compteur de progression
4. Sélecteur de type de document peu intuitif (dropdown avec codes)
5. `Lock` importé dans le template de `StickyMobileCTA.vue` mais non importé dans le script
6. Changement de pays possible mais peu visible

---

## Design validé

### 1. Hero Section (`HeroSection.vue`)

**Remplacer la modale pays par des pills intégrées dans le hero :**

```
[Badge trust] SSL · Stripe · RGPD · Hébergé en UE

[H1] Envoyez un dossier de location
     professionnel et infalsifiable — en 2 minutes.

[Subtitle] Filigrane automatique sur chaque document + PDF unique à envoyer.
           Vous vous protégez ET vous impressionnez le propriétaire.
           4,9€ une seule fois.

[Sélecteur pays - pills]
  Pour quel pays constituez-vous ce dossier ?
  [🇫🇷 France ●]  [🇧🇪 Belgique]  [🇨🇭 Suisse]

[CTA] 🚀 Créer mon dossier 🇫🇷 France — 4,9€   ← texte dynamique selon pays sélectionné
      Sans inscription · Livraison par email

[Badge garantie] ✅ PDF reçu dans les 5 minutes suivant votre paiement, ou remboursé
```

- France sélectionnée par défaut
- Le texte du CTA se met à jour dynamiquement avec le pays sélectionné
- Supprimer la modale de sélection de pays (le `v-if="showModal"` et tout son contenu)
- Le `startDossier()` utilise directement `selectedPaysCode` (déjà le cas, il suffit de retirer la modale)
- Conserver le visuel décoratif "fake ID card" à droite — pas d'impact sur la conversion, pas de travail inutile

### 2. FeatureGrid (`FeatureGrid.vue`)

Corriger les 4 icônes pour qu'elles soient distinctes :

| Feature | Icône SVG actuelle | Icône proposée |
|---|---|---|
| Filigrane incrusté | bouclier (dupliqué) | `ShieldCheck` (lucide) |
| PDF professionnel | bouclier (dupliqué) | `FileText` (lucide) |
| Suppression auto | bouclier (dupliqué) | `Trash2` (lucide) |
| Paiement sécurisé | bouclier (dupliqué) | `CreditCard` (lucide) |

Lucide est déjà une dépendance du projet (`lucide-vue-next` utilisé dans `Upload.vue`).

### 3. HowItWorks (`HowItWorks.vue`)

- Étape 2 : "Payez" → "Finalisez pour 4,9€"
- Ajouter un lien anchor CTA à la fin de la section :
  ```html
  <a href="#start">Essayer maintenant →</a>
  ```
  La div CTA du hero a déjà `id="start"` — scroll natif, aucun plumbing JS nécessaire.

### 4. TestimonialsSection (`TestimonialsSection.vue`) → FAQ

**Supprimer entièrement** la section témoignages fictifs et les stats inventées.

**Remplacer par une section FAQ** avec les 3 questions/réponses qui lèvent les principales objections des visiteurs Google Ads :

```
Q: Le propriétaire va-t-il accepter un dossier avec filigrane ?
R: Oui — le filigrane "DOSSIER POUR LOCATION UNIQUEMENT" prouve votre sérieux
   et que vous maîtrisez la protection de vos données. De plus en plus de
   propriétaires et d'agences l'exigent.

Q: Mes documents sont-ils en sécurité ?
R: Vos fichiers sont chiffrés, hébergés en Europe (Allemagne), et supprimés
   automatiquement 24h après la génération de votre dossier. Aucun accès humain.

Q: Et si je ne reçois pas le PDF ?
R: Garantie livraison : votre PDF est généré et envoyé par email dans les
   5 minutes suivant votre paiement. Si ce n'est pas le cas, contactez-nous
   à contact@dossierappart.fr — remboursement intégral sans question.
```

Format : liste statique simple (3 items ne justifient pas la complexité d'un accordéon).

### 5. NavBar (`NavBar.vue`)

- Retirer le sélecteur de pays (il devient redondant avec les pills du hero)
- Conserver uniquement le logo + le CTA desktop "Créer mon dossier"
- Le CTA desktop utilise `selectedCountry` depuis le parent `Welcome.vue` (déjà câblé)

---

### 6. Page d'upload (`Upload.vue`)

#### 6a. Guide collapsible par pays

Ajouter un lien discret au-dessus de la dropzone :

```
📋 Quels documents fournir en 🇫🇷 France ? ▾
```

Au clic, affiche la liste des `documentTypes` disponibles pour le pays du dossier (déjà passés en prop `documentTypes`), présentés en pills colorées :

```
[Pièce d'identité]  [Bulletins de salaire]  [Avis d'imposition]  [Contrat de travail]  ...
```

Le guide est purement informatif — aucun document n'est obligatoire. L'utilisateur reste libre d'ajouter ce qu'il veut.

#### 6b. Compteur de documents

Badge visible en permanence au-dessus de la dropzone :
```
0 document ajouté   →   1 document ajouté   →   3 documents ajoutés
```

Alimenté par `props.documents.length` (déjà disponible).

#### 6c. Wording simplifié

| Actuel | Proposé |
|---|---|
| "Importez vos pièces une par une" | "Ajoutez vos documents un par un" |
| "-- Choisir le type de document --" | "-- Quel type de document ? --" |
| "Ajouter ce document sécurisé" | "Ajouter ce document" |
| Titre "Dossier de Location : 🇫🇷 France" | "Votre dossier — 🇫🇷 France ▾" |

#### 6d. Fix StickyMobileCTA (`StickyMobileCTA.vue`)

Ajouter l'import manquant :
```ts
import { Lock } from 'lucide-vue-next';
```

---

## Ce qui ne change PAS

- `ProblemSection.vue` — section "Danger vs. Sécurisé" : efficace, conservée telle quelle
- `AppFooter.vue` — conserver tel quel
- `ValidationModal.vue` — conserver telle quelle
- `DropZone.vue`, `DocumentList.vue` — conserver tels quels
- Flow de paiement Stripe — inchangé
- Prix 4,9€ — inchangé

---

## Contraintes légales

- **Ne pas** afficher de chiffres de volume inventés (ex : "+2400 dossiers ce mois")
- **Ne pas** afficher de témoignages fictifs
- La **garantie de remboursement** doit être réellement tenue (remboursement via Stripe si PDF non reçu dans les 5 min)
- La note 4,9/5 est supprimée car sans base vérifiable pour l'instant

---

## Fichiers à modifier

| Fichier | Nature des changements |
|---|---|
| `resources/js/Components/Landing/HeroSection.vue` | Nouveau H1, pills pays, suppression modale, badge garantie |
| `resources/js/Components/Landing/FeatureGrid.vue` | Remplacement des 4 icônes par des icônes distinctes lucide |
| `resources/js/Components/Landing/HowItWorks.vue` | Libellé étape 2, ajout CTA bas de section |
| `resources/js/Components/Landing/TestimonialsSection.vue` | Suppression + remplacement par FAQ |
| `resources/js/Components/Landing/NavBar.vue` | Suppression sélecteur pays |
| `resources/js/Pages/Upload.vue` | Guide collapsible, compteur, wording |
| `resources/js/Components/Landing/StickyMobileCTA.vue` | Fix import Lock |

Ajout SEO (`Welcome.vue` head + nouveau composant `FaqSection.vue`) :

| Fichier | Nature des changements |
|---|---|
| `resources/js/Pages/Welcome.vue` | Meta description, OG tags, JSON-LD FAQ schema |
| `resources/js/Components/Landing/TestimonialsSection.vue` → `FaqSection.vue` | Renommer + réécrire |

**Aucun fichier backend à modifier.** Tous les changements sont frontend uniquement.

---

## SEO

Objectif : se positionner sur les mots-clés à intention d'achat ("dossier location sécurisé", "filigrane dossier location", "protéger documents appartement").

### 7a. Meta tags (`Welcome.vue`)

Remplacer le `<Head>` actuel par :

```html
<Head>
  <title>DossierAppart — Sécurisez votre dossier de location en 2 minutes</title>
  <meta name="description" content="Ajoutez un filigrane indélébile sur vos documents et obtenez un PDF professionnel pour votre dossier de location. Protection contre le vol d'identité. 4,9€ · Sans inscription." />
  <!-- Open Graph -->
  <meta property="og:title" content="DossierAppart — Dossier de location sécurisé en 2 min" />
  <meta property="og:description" content="Filigrane automatique, PDF professionnel, données supprimées sous 24h. 4,9€." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://dossierappart.fr" />
  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary" />
  <meta name="twitter:title" content="DossierAppart — Dossier de location sécurisé" />
  <meta name="twitter:description" content="Filigrane + PDF professionnel en 2 minutes. 4,9€ sans inscription." />
</Head>
```

### 7b. JSON-LD FAQ Schema (`Welcome.vue`)

La section FAQ ajoute des **rich results** dans Google (les questions s'affichent directement dans les résultats de recherche) :

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Le propriétaire va-t-il accepter un dossier avec filigrane ?",
      "acceptedAnswer": { "@type": "Answer", "text": "Oui — le filigrane prouve votre sérieux..." }
    },
    {
      "@type": "Question",
      "name": "Mes documents sont-ils en sécurité ?",
      "acceptedAnswer": { "@type": "Answer", "text": "Vos fichiers sont chiffrés, hébergés en Europe..." }
    },
    {
      "@type": "Question",
      "name": "Et si je ne reçois pas le PDF ?",
      "acceptedAnswer": { "@type": "Answer", "text": "Garantie livraison 5 min ou remboursé..." }
    }
  ]
}
</script>
```

### 7c. Alt text images

- `CNIAVANT.png` → `alt="Carte d'identité sans filigrane — réutilisable par n'importe qui"`
- `CNIAPRES.png` → `alt="Carte d'identité avec filigrane DOSSIER POUR LOCATION UNIQUEMENT — protégée"`
- Logo → `alt="DossierAppart"` (déjà correct)

### 7d. Hiérarchie des titres

S'assurer que chaque section a bien H2 → H3 (pas de H2 multiples au même niveau sans H1 parent). Le nouveau H1 du hero est le seul H1 de la page.

---

## Mobile-first

La majorité des utilisateurs arrivent sur mobile. Deux points critiques :

### 8a. Upload depuis mobile : prise de photo directe

Sur mobile, les utilisateurs photographient leurs documents. Ajouter l'attribut `capture` à l'input file dans `DropZone.vue` :

```html
<input type="file" accept="image/*,application/pdf" capture="environment" />
```

Cela ouvre directement la caméra sur iOS/Android au lieu du sélecteur de fichiers. Afficher un message différent sur mobile :

```
📷 Prendre une photo ou importer un fichier
```
au lieu de :
```
📁 Glissez votre fichier ici ou cliquez
```

Détecter mobile via CSS (`@media`) pour adapter le texte, pas besoin de JS.

### 8b. Pills pays sur mobile

Les 3 pills (France, Belgique, Suisse) doivent passer en full-width sur petit écran :

```html
<div class="flex flex-col sm:flex-row gap-3">
  <!-- pills -->
</div>
```

### 8c. Tailles des zones tactiles

Vérifier que tous les boutons d'action ont `min-h-[44px]` (standard Apple/Google pour le touch). Le CTA principal et le bouton "Ajouter" sur la page d'upload sont prioritaires.

### 8d. Texte de la dropzone adapté

Ajouter dans `DropZone.vue` un texte conditionnel via media query CSS :

```css
/* Desktop */
.dropzone-hint-desktop { display: block; }
.dropzone-hint-mobile  { display: none; }

@media (max-width: 640px) {
  .dropzone-hint-desktop { display: none; }
  .dropzone-hint-mobile  { display: block; }
}
```

Fichier concerné : `resources/js/Components/DropZone.vue` (à inspecter avant d'implémenter).

---

## Fichiers à modifier (liste complète)

| Fichier | Nature des changements |
|---|---|
| `resources/js/Pages/Welcome.vue` | Meta tags, OG, JSON-LD FAQ schema |
| `resources/js/Components/Landing/HeroSection.vue` | Nouveau H1, pills pays, suppression modale, badge garantie, responsive mobile |
| `resources/js/Components/Landing/FeatureGrid.vue` | 4 icônes distinctes lucide |
| `resources/js/Components/Landing/HowItWorks.vue` | Étape 2 reformulée, CTA anchor |
| `resources/js/Components/Landing/TestimonialsSection.vue` | Remplacé par FaqSection (témoignages fictifs supprimés) |
| `resources/js/Components/Landing/NavBar.vue` | Suppression sélecteur pays |
| `resources/js/Pages/Upload.vue` | Guide collapsible, compteur, wording simplifié |
| `resources/js/Components/Landing/StickyMobileCTA.vue` | Fix import Lock |
| `resources/js/Components/DropZone.vue` | Texte adapté mobile, capture="environment" |

---

## Critères de succès

- Le visiteur Google Ads comprend le double bénéfice (protection + pro) en moins de 5 secondes
- La sélection du pays + clic CTA se fait en 1 étape (plus de modale)
- Sur la page d'upload, l'utilisateur sait quoi faire sans lire d'instructions
- Zéro contenu fictif affiché (témoignages, stats, chiffres inventés)
- Le fix `Lock` élimine l'erreur console sur mobile
- Les FAQ apparaissent en rich results Google (JSON-LD validé)
- Sur mobile, le bouton d'upload propose directement la caméra
- Tous les boutons d'action ont une zone tactile ≥ 44px

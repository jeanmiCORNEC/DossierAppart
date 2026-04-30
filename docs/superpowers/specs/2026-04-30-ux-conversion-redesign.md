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

**Aucun fichier backend à modifier.** Tous les changements sont frontend uniquement.

---

## Critères de succès

- Le visiteur Google Ads comprend le double bénéfice (protection + pro) en moins de 5 secondes
- La sélection du pays + clic CTA se fait en 1 étape (plus de modale)
- Sur la page d'upload, l'utilisateur sait quoi faire sans lire d'instructions
- Zéro contenu fictif affiché (témoignages, stats, chiffres inventés)
- Le fix `Lock` élimine l'erreur console sur mobile

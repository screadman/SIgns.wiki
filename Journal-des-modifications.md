# Journal des modifications

Historique chronologique de toutes les modifications du projet SIgns.

---

## 2026-06-27 | Branche `Rayann` | Rayann Sagnon

### Creation de la branche de travail

**Contexte :** Mise en place du workflow avant tout push sur `main`.

**Actions :**
- Creation de la branche `Rayann` a partir de `main` (commit `15932ed`)
- Aucun push du depot principal pour l'instant

---

## 2026-06-27 | Branche `Rayann` | Rayann Sagnon

### Initialisation du projet Expo (`asl-app/`)

**Contexte :** Semaine 1 du plan de developpement. Fondations techniques de l'application mobile.

**Commandes executees :**

```bash
npx create-expo-app@latest asl-app --template blank-typescript
npx expo install expo-router expo-font expo-status-bar react-native-screens react-native-safe-area-context react-native-gesture-handler react-native-reanimated @expo/vector-icons
npm install nativewind --legacy-peer-deps
npm install --save-dev tailwindcss@^3.4.17 --legacy-peer-deps
```

**Structure creee :**

```
asl-app/
├── app/
│   ├── _layout.tsx
│   ├── index.tsx
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   ├── login.tsx
│   │   └── signup.tsx
│   └── (tabs)/
│       ├── _layout.tsx
│       ├── index.tsx
│       ├── learn.tsx
│       ├── practice.tsx
│       └── profile.tsx
├── constants/
│   └── theme.ts
├── global.css
├── tailwind.config.js
├── babel.config.js
├── metro.config.js
└── nativewind-env.d.ts
```

**Configuration :**

| Fichier | Role |
|---------|------|
| `app.json` | Scheme `asl-app`, plugins Expo Router, typed routes |
| `package.json` | Entry point `expo-router/entry` |
| `tailwind.config.js` | Preset NativeWind, couleurs du theme |
| `constants/theme.ts` | Couleurs, fontSize, spacing, borderRadius |
| `babel.config.js` | Preset NativeWind |
| `metro.config.js` | Integration global.css |

**Ecrans placeholder :**

| Route | Onglet / ecran |
|-------|----------------|
| `/(tabs)/` | Accueil |
| `/(tabs)/learn` | Apprendre |
| `/(tabs)/practice` | Pratiquer |
| `/(tabs)/profile` | Profil |
| `/(auth)/login` | Connexion |
| `/(auth)/signup` | Inscription |

**Theme (`constants/theme.ts`) :**

- Couleur primaire : `#7C3AED` (violet)
- Secondaire : `#3B82F6` (bleu)
- Accent / streak / success / error definis
- Echelles spacing et fontSize pour usage cohérent

**Fichiers supprimes (template Expo par defaut) :**

- `App.tsx`
- `index.ts`

**Verification :**

- `npx tsc --noEmit` : OK

**Statut :** Commit `ba29bf2` pousse sur `origin/Rayann`.

**Push :**
- Branche : `Rayann`
- Remote : `https://github.com/screadman/SIgns.git`
- Commit : `ba29bf2` (`feat: initialisation projet Expo`)
- 28 fichiers, dossier `asl-app/`

---

## 2026-06-27 | Wiki | Rayann Sagnon

### Mise en place de la documentation wiki

**Actions :**
- Clone local de `https://github.com/screadman/SIgns.wiki.git`
- Creation des pages : Home, Workflow de developpement, Journal des modifications
- Ajout de la sidebar wiki (`_Sidebar.md`)

---

## 2026-06-27 | Branche `main` | Rayann Sagnon

### Fusion de `Rayann` vers `main`

**Contexte :** Integration du travail de la semaine 1 dans la branche stable.

**Actions :**
- `git checkout main`
- `git pull origin main` (deja a jour)
- Fast-forward `main` vers `ba29bf2` (commit `feat: initialisation projet Expo`)
- `git push origin main`

**Resultat :**
- `main` et `Rayann` pointent tous deux sur `ba29bf2`
- Dossier `asl-app/` disponible sur la branche principale du depot

**Lien :** [github.com/screadman/SIgns/tree/main](https://github.com/screadman/SIgns/tree/main)

---

## 2026-06-27 | Branche `Rayann` | Rayann Sagnon

### Tabs vides et theme bottom navigation

**Commit :** `eed34d0` (`feat: tabs vides et theme bottom navigation`)

**Modifications :**
- `index.tsx` remplace par `home.tsx` dans `(tabs)/`
- Ecrans tabs vides : home, learn, practice, profile
- Theme applique sur la bottom nav (couleurs, labels, icones filled/outline)
- Redirect racine vers `/(tabs)/home`
- Deps ajoutees : `babel-preset-expo`, `react-native-worklets`

**Verification :**
- Bundle Metro Android/iOS : OK
- `npx tsc --noEmit` : OK

**Push :** `origin/Rayann` puis fusion fast-forward vers `origin/main`

---

## 2026-07-19 | Branche `Rayann` | Rayann Sagnon

### Passage a 3 onglets

**Contexte :** Simplification de la navigation a trois onglets.

**Commit :** `693a7e7` (`refactor: passer a 3 onglets Accueil Apprendre Profil`)

**Modifications :**
- Bottom nav : Accueil, Apprendre, Profil
- Suppression de `app/(tabs)/practice.tsx`
- Mise a jour de `app/(tabs)/_layout.tsx`

**Push :** `origin/Rayann` puis fusion fast-forward vers `origin/main`

---

## 2026-07-19 | Branche `Rayann` | Rayann Sagnon

### Contenu ASL : images PNG A a M

**Contexte :** Ajout des images PNG locales pour les lettres A a M.

**Source :**
- Wikimedia Commons, categorie ASL letters
- Auteur : wpclipart.com
- Licence : domaine public

**Fichiers ajoutes :**
- `asl-app/assets/asl/letters/a.png` ... `m.png` (13 images)
- `asl-app/assets/asl/SOURCES.md` (attribution)
- `asl-app/constants/aslLetters.ts` (mapping + conseils pedagogiques)
- Ecran Apprendre : grille A-M

**Statut :** Commit `87432bc` pousse sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

---

## 2026-07-19 | Branche `Rayann` | Rayann Sagnon

### Contenu ASL : lettres N-Z et chiffres 0-9

**Contexte :** Completer l alphabet et ajouter les chiffres en images PNG locales.

**Lettres N-Z :**
- Source : Wikimedia `Sign_language_N.svg` ... `Sign_language_Z.svg` (wpclipart, domaine public)
- Fichiers : `asl-app/assets/asl/letters/n.png` ... `z.png`

**Chiffres 0-9 :**
- Source : planche `Asl_alphabet_gallaudet.png` (domaine public)
- Decoupages individuels : `asl-app/assets/asl/numbers/0.png` ... `9.png`

**Code :**
- `constants/aslLetters.ts` : `ASL_LETTERS` (A-Z) + `ASL_NUMBERS` (0-9)
- Ecran Apprendre : deux grilles (alphabet puis chiffres)
- `SOURCES.md` et page wiki Contenu-ASL mis a jour

**Statut :** Commit `1e7b06a` pousse sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

---

## 2026-07-21 | Branche `Rayann` | Rayann Sagnon

### Tokens de design et structure des composants UI

**Contexte :** Preparation des fondations partagees avant le developpement des composants UI.

**Modifications :**
- Completion de `constants/theme.ts` avec les tokens de couleurs, typographie, espacements, bordures, icones, controles, opacites et ombres
- Alignement de `tailwind.config.js` sur les tokens du theme
- Creation de `components/ui/index.ts` comme point d entree des futurs composants partages

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `df53bc1` pousse sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

---

## 2026-07-21 | Branche `Rayann` | Rayann Sagnon

### Infrastructure fonctionnelle de l onboarding

**Contexte :** Mise en place de la logique de l onboarding avant integration du design final.

**Modifications :**
- Installation de `@react-native-async-storage/async-storage`
- Creation des composants `OnboardingSlide` et `OnboardingDots`
- Creation de la route `app/onboarding.tsx` avec trois contenus provisoires
- Transition horizontale animee avec fondu, translation et mise a l echelle
- Enregistrement du premier passage avec la cle `onboarding_seen`
- Redirection vers l onboarding uniquement au premier lancement
- Boutons provisoires `Passer`, `Suivant` et `Commencer`

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `89c881b` pousse sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

---

## 2026-07-21 | Branche `Rayann` | Rayann Sagnon

### Stockage des lecons terminees et route module

**Contexte :** Preparation des dependances necessaires a la grille de deblocage des lecons.

**Modifications :**
- Creation de `lib/storage.ts`
- Ajout de `getCompletedLessons()` avec lecture de la cle `completed_lessons`
- Validation des donnees stockees et retour d une liste vide si elles sont absentes ou invalides
- Suppression des identifiants dupliques
- Creation du squelette de route dynamique `app/module/[id].tsx`

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `c028b67` pousse sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

---

## 2026-07-21 | Branche `Rayann` | Rayann Sagnon

### Integration du design Figma de l onboarding

**Contexte :** Remplacement du contenu provisoire par les trois ecrans valides dans Figma.

**Modifications :**
- Integration des frames `onboarding-welcome`, `onboarding-features` et `onboarding-start`
- Ajout local des illustrations Figma dans `assets/onboarding/`
- Installation et chargement des polices Inter et Outfit
- Alignement de la palette globale sur l indigo et le corail du design
- Passage des libelles visibles et conseils ASL en anglais
- Creation du composant reutilisable `PrimaryButton`
- Animation des illustrations, du badge final, des cartes et des points de progression
- Adaptation responsive avec respect des zones sures iOS et Android
- Conservation de la logique `onboarding_seen` et du passage vers l accueil

**Verification :**
- `npx tsc --noEmit` : OK
- Rendu controle a 390 x 844
- Navigation et persistance validees sur Expo Web

**Statut :** Commit `465569a` pousse sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

---

## 2026-07-21 | Branche `Rayann` | Rayann Sagnon

### Parcours Learn, lecons et quiz interactif

**Contexte :** Finalisation du parcours d apprentissage depuis les modules jusqu aux resultats du quiz, avec integration des ecrans valides dans Figma.

**Modifications :**
- Creation des composants `ModuleCard`, `ProgressBar`, `SkeletonLoader`, `SignCard` et `LearningBottomNav`
- Construction de l ecran Learn avec progression AsyncStorage et verrouillage pedagogique du module Numbers
- Construction de la grille de lecons avec etats termine, disponible et verrouille
- Construction de l ecran Lesson avec grand signe, description, vies et barre de progression
- Correction de la fleche Lesson pour revenir directement a la grille du module
- Creation de `lib/quiz.ts` avec generation de trois questions par lecon
- Quiz centre uniquement sur le signe appris, avec trois distracteurs du meme module
- Alternance entre image vers libelle et libelle vers image
- Creation de l ecran Results avec score, XP, etoiles animees, Replay et Continue
- Calcul des etoiles : 3 sur 3 donne 3 etoiles, 2 sur 3 donne 2 etoiles, sinon 1 etoile
- Sauvegarde des lecons terminees et cumul des etoiles dans AsyncStorage
- Suppression des em dashes dans le contenu du projet

**Verification :**
- `npx tsc --noEmit` : OK
- Diagnostics de lint : OK
- Parcours Learn vers Module vers Lesson vers Quiz vers Results valide sur Expo Web
- Navigation Replay, Continue et retour vers la grille validee

**Statut :** Commits jusqu a `52f3868` pousses sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

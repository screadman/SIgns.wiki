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

---

## 2026-07-22 | Branche `Steven` | Steven Atchall

### Animation de transition module vers lecon et quiz

**Contexte :** Semaine 4 du plan de developpement. Le `Stack` racine ne declarait explicitement que `index`, `onboarding`, `(auth)` et `(tabs)`, laissant les routes `module/[id]`, `lesson/[id]` et `quiz/*` sur l'animation par defaut d'Expo Router, incoherente entre iOS et Android.

**Modifications :**
- Ajout de `Stack.Screen` explicites dans `app/_layout.tsx` pour `module/[id]`, `lesson/[id]` et `quiz/[lessonId]` avec `animation: 'slide_from_right'`
- Ajout de `Stack.Screen` pour `quiz/results` avec `animation: 'slide_from_bottom'` (effet modal de resultats)

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Integre dans `08824bc`, puis present sur `origin/main` via `77b3f75`.

---

## 2026-07-22 | Branche `Steven` | Steven Atchall

### Composants Card et TextInput reutilisables

**Contexte :** Semaine 2 du plan de developpement. Audit du code existant confirmant que `PrimaryButton`, `ProgressBar` et `SkeletonLoader` etaient deja construits, mais `Card` et `TextInput` manquants dans `components/ui/`.

**Modifications :**
- Creation de `components/ui/Card.tsx` : props `padding` (none/sm/md/lg), `shadow` (none/sm/md/lg), `bordered` (bool), pilotees par les tokens de `constants/theme.ts`
- Creation de `components/ui/TextInput.tsx` : label, icone Ionicons optionnelle, etat focus avec bordure indigo
- Mise a jour de `components/ui/index.ts` avec les deux nouveaux exports

**Verification :**
- `npx tsc --noEmit` : OK

**Note ouverte :** `TextInput` n'a actuellement aucun usage dans l'app. Aucun formulaire prevu au MVP (pas d'authentification, tout est en AsyncStorage). A trancher en equipe : garder le composant en reserve ou le retirer du scope.

**Statut :** Integre dans `08824bc`, puis present sur `origin/main` via `77b3f75`.

---

## 2026-07-22 | Branche `Rayann` | Rayann Sagnon

### Correction onboarding et navigation pillule

**Contexte :** Les dots et le bouton de l onboarding etaient hors ecran, et la barre d onglets classique a ete remplacee par une nav flottante.

**Modifications :**
- Restructuration de l onboarding avec zone carrousel et barre de controles fixe en bas
- Affichage permanent des dots avec boutons `Next` et `Get Started`
- Bouton compact, sans trait de separation au dessus des dots
- Swipe libre entre les trois slides, y compris retour depuis la derniere
- Creation de `PillTabBar` : nav pillule navy avec icone active dans un cercle blanc
- Remplacement de la tab bar Expo et de `LearningBottomNav` par ce composant partage
- Adaptation des couleurs a la charte SIGNS (`#1E1B4B`, blanc, icones outline)
- Fusion avec les commits de Steven (`Card`, `TextInput`, animations de Stack)

**Verification :**
- `npx tsc --noEmit` : OK
- Controles onboarding visibles sur Expo Web
- Navigation Home / Learn / Profile validee avec la pillule

**Statut :** Commit `eeaed91` pousse sur `origin/Rayann`, fusion avec Steven, puis `77b3f75` pousse sur `origin/main` et `origin/Rayann`.

---

## 2026-07-22 | Branche `Rayann` | Rayann Sagnon

### Finalisation du storage quiz pour le Home

**Contexte :** Completer les APIs AsyncStorage prevues pour Dev 1, afin que Steven puisse construire le header Home et les cartes de reprise.

**Modifications :**
- Finalisation de `lib/storage.ts` avec `saveQuizResult()`, `getXP()`, `getTotalXP()`, `calculateStreak()` et `getNextLesson()`
- Persistance de l XP, des etoiles, de la lecon terminee et des dates d activite (streak)
- Appel de `saveQuizResult()` depuis `app/quiz/results.tsx` apres chaque quiz
- Deverrouillage automatique de la lecon suivante via la liste des lecons completees
- Protection anti double sauvegarde avec `resultId`

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `8b6c8f9` pousse sur `origin/Rayann` et `origin/main`.

---

## 2026-07-22 | Branche `Rayann` | Rayann Sagnon

### Niveaux, badges et verrouillage Numbers

**Contexte :** Preparer les APIs pour le Profile (Steven) : niveaux XP, badges deverrouillables, et confirmer le module Numbers.

**Modifications :**
- Creation de `lib/levels.ts` avec `getLevel(xp)` (seuil cumulatif jusqu au niveau 10)
- Creation de `constants/badges.ts` avec 6 badges : First Sign, Perfect Score, Alphabet Ace, Number Pro, On Fire, Rising Star
- Ajout de `checkAndUnlockBadges()` et `getUnlockedBadges()` dans `lib/storage.ts`
- Appel de `checkAndUnlockBadges()` depuis `app/quiz/results.tsx` apres chaque quiz
- Helpers `isAlphabetComplete` / `isModuleLocked` dans `constants/learning.ts`
- Blocage de la navigation vers Numbers tant que l alphabet n est pas termine (Learn + ModuleCard)

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `3a08896` pousse sur `origin/Rayann` et `origin/main`.

---

## 2026-07-22 | Branche `Rayann` | Rayann Sagnon

### Icone, splash Figma et polish UI

**Contexte :** Integrer les assets App Icon / Splash du fichier Figma, aligner Expo 57, et ajuster quelques details UI.

**Modifications :**
- Export Figma de l icone 1024x1024 et du splash, branches dans `app.json` et `expo-splash-screen`
- Conservation du splash jusqu au chargement des polices dans `app/_layout.tsx`
- Alignement des dependances sur Expo SDK 57 (`expo-splash-screen@~57.0.5`)
- Module Alphabet : glyphe `ABC` a la place de l icone croix
- Nav pillule : hauteur reduite (moins epaisse)

**Verification :**
- `npx expo install --check` : OK
- `npx tsc --noEmit` : OK

**Statut :** Commit `76c2d16` pousse sur `origin/Rayann` et `origin/main`.

---

## 2026-07-23 | Branche `Rayann` | Rayann Sagnon

### Theme Conversation + split Learn / Practice

**Contexte :** Premier pack vocabulaire thematique (10 signes) et separation claire Learn (decouvrir) vs Practice (quiz).

**Modifications :**
- Ajout de `constants/conversation.ts` (Hello, Goodbye, Thank you, Please, Yes, No, Sorry, How are you?, Fine, Nice to meet you)
- Module Conversation dans Learn, verrouille jusqu a la fin de l alphabet
- Onglet Practice reactif avec entrees par module
- Nav a 4 onglets via `constants/navigation.ts`
- Lecons Conversation : description + tip, placeholder video, bouton "Got it, continue" tant que le media n est pas pret
- Docs : `assets/asl/SOURCES.md`, wiki `Contenu-ASL.md`

**Prochaine etape media :**
- Telecharger Hello (Commons) et filmer les 8-9 autres signes dans `assets/asl/conversation/`

**Verification :**
- `npx tsc --noEmit` : OK

---

## 2026-07-23 | Branche `Rayann` | Rayann Sagnon

### Acces libre + pratique optionnelle + WH Questions

**Contexte :** Parcours browse-first (liste + banniere practice), sans forcer le quiz apres chaque signe.

**Modifications :**
- Plus de verrou module / lecon pour Alphabet, Conversation, WH Questions, Numbers
- Pack Conversation aligne sur phrases type Hello, Good morning, Thank you, Please, Yes, No, etc.
- Nouveau module WH Questions (What, Where, When, Who, Why, How, phrases)
- Banniere optionnelle "Ready, set, go" en haut de chaque module (icone flash, plus de dumbbell)
- Ecran lecon : navigation prev/next, Practice optionnel (flash), bouton Got it
- Onglet Practice : icone `flash` a la place de `fitness`

**Verification :**
- `npx tsc --noEmit` : OK

---

## 2026-07-23 | Branche `Rayann` | Rayann Sagnon

### Media illustrations only + hub Practice par modes

**Contexte :** Retirer videos et illustrations generees incorrectes. Structurer Practice en categories. Ameliorer le feedback lecon.

**Modifications :**
- Suppression des assets video Conversation / WH et de `aslVideos.ts` / `expo-av`
- Conversation et WH: placeholders "Illustration coming soon" (Alphabet / Numbers gardent les PNG Wikimedia)
- Hub Practice: Quiz, Flashcards, Sign matching, Alphabet matching (`constants/practice.ts`, `practice-mode/[mode]`)
- Quiz: choix de collection quand le media est pret; autres modes en coming soon
- Icone onglet Practice: `extension-puzzle`
- Bouton Got it: animation + passage au signe suivant
- Panneau bas lecon compacte; retour module plus robuste

**Verification :**
- Changements locaux prets a pousser

**Statut :** Commit `dbef9f1` pousse sur `origin/Rayann` et `origin/main`.

---

## 2026-07-23 | Branche `Rayann` | Rayann Sagnon

### Dictionary, favorites, challenges, assets plus legers

**Contexte :** Transformer Learn en Dictionary browse-first, ajouter les favoris et les defis quotidiens, accelérer le chargement Alphabet / Numbers.

**Modifications :**
- Onglet Learn renomme Dictionary: recherche, onglets All signs / Favorites
- 8 categories placeholder (Emotions, Animals, Food, Body parts, Work, Internet, School, Sports)
- Favoris locaux (`favorite_lesson_ids`) avec coeur sur les cartes
- Mode Challenges dans Practice (objectifs journaliers + XP)
- Cards Practice alignees (ombres, Challenges en bandeau horizontal)
- PNG Alphabet / Numbers compresses (~2.1 Mo -> ~0.15 Mo)
- Images Alphabet / Numbers separees du chemin critique (`aslLetterImages` / `aslNumberImages`)
- Search Dictionary: categories + glosses; search categorie: filtre fiable

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `fb6ebbe` pousse sur `origin/Rayann`, puis fusion fast-forward vers `origin/main`.

# Journal des modifications

Dernière mise à jour 2026-07-24 — résumé simplifié des modifications récentes

## 2026-07-24 — Learn / Dictionary — correction ModuleCard
- Problème : les catégories du Dictionary s'affichaient comme du texte brut (pas de cartes).
- Cause isolée : comportement différent du style callback de `Pressable` (style={({ pressed }) => [...]}) dans l'environnement SIgns. Remplacement par un tableau de styles direct (`style={[...]}`) a rétabli l'affichage attendu.
- Impact : cartes de modules rendues correctement (dimensions, couleur, état verrouillé/déverrouillé). Feedback de pression à réimplémenter (ripple Android ou animation) si désiré.
- À suivre : investiguer la cause racine (version React Native / Expo / New Architecture / NativeWind / Metro).

## 2026-07-22 — Écran Home (branche Steven)
- Home construit avec vraies données de progression (streak, XP, next lesson, daily challenge, level progress).
- Section "Keep exploring" : aperçu des modules via `ModuleCard` (limité à 4 pour le moment).
- Statut : syntaxe TypeScript validée, tests sur appareil en attente à cause du bug Android sur Dictionary.

## 2026-07-22 — Écran Profile (branche Steven)
- Profile construit avec avatar, niveau, barre de progression, 3 cartes statistiques (streak, XP, leçons complétées) et grille de badges.
- Toggle notifications UI présent mais sans logique persistée (placeholder).
- Statut : syntaxe validée, tests sur appareil en attente.

## Écarts importants constatés
- Expansion de scope : 12 modules disponibles (au lieu de 2 prévus pour le MVP).
- Verrouillage retiré : `isModuleLocked()` renvoie toujours false (modules ouverts en navigation libre).
- Réorganisation UI : onglet "Learn" renommé "Dictionary", nouvel onglet "Practice", nouvelle barre de navigation (PillTabBar).
- Nouvelles fonctions : favoris et défis quotidiens ajoutés (non documentés dans le plan initial).

## Bug Android non résolu
- Symptôme : modifications sur `learn.tsx` ne se reflètent pas sur l'appareil Android ; la grille affiche du texte plutôt que les cartes.
- Tentatives : nettoyage cache Metro/Expo, réinstallation Expo Go, vérification process, bundle Metro valide — problème persistant.
- Action recommandée : diagnostic en équipe avec appareils physiques pour reproduire et tracer le problème.

---

Processus : pour ajouter une nouvelle entrée, ouvrir une PR/modification sur cette page avec une entrée courte (date — auteur — résumé), et inclure une section "À suivre" si des actions sont nécessaires.


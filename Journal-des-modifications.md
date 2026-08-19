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

Dernière mise à jour 2026-07-24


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
## 2026-07-22 | Branche `Steven` | Steven Atchall

### Écran Home construit avec les vraies données de progression

**Contexte :** Semaine 6 du plan de développement. `home.tsx` était un placeholder vide (`<View className="flex-1 bg-surface" />`) depuis l'initialisation du projet. Construit en s'appuyant sur les fonctions déjà présentes dans `lib/storage.ts` et `lib/levels.ts` plutôt que sur des données inventées, suite à l'ajout par Rayann de `calculateStreak()`, `getTotalXP()`, `getNextLesson()`, `getDailyChallengeProgress()` et `lib/levels.ts` (`getLevel()`).

**Modifications :**
- Header : streak réel via `calculateStreak()`, XP réel via `getTotalXP()`
- Message motivationnel dynamique selon la valeur du streak
- Carte "Continue Learning" alimentée par `getNextLesson()` — navigue directement vers `lesson/[id]` ; bascule vers un message de complétion si `getNextLesson()` retourne `null` (aucune leçon restante)
- Carte objectif du jour basée sur `getDailyChallengeProgress()` (nombre de quiz complétés aujourd'hui vs objectif de 2)
- Carte de progression de niveau via `getLevel(xp)` (barre + XP restant avant le niveau suivant)
- Section "Keep exploring" : aperçu des 4 premiers modules de `LEARNING_MODULES` avec le composant `ModuleCard` existant, complétion par module calculée depuis `getCompletedLessons()`

**Note ouverte :** section "Keep exploring" limitée à 4 modules sur les 12 désormais disponibles (voir écart ci-dessous sur l'expansion du scope) — à valider si c'est le bon nombre ou si Home doit renvoyer vers Dictionary plutôt que dupliquer un aperçu.

**Vérification :**
- Syntaxe/typage validés (compilation TypeScript isolée) — aucune erreur
- **Pas encore validé sur appareil réel** : session bloquée sur un bug d'affichage Android non résolu sur l'écran Dictionary (voir écart ci-dessous), donc Home et Profile n'ont pas pu être testés visuellement sur le téléphone

**Statut :** En attente de test sur appareil, puis commit et push sur `origin/Steven`.

---

## 2026-07-22 | Branche `Steven` | Steven Atchall

### Écran Profile construit avec les vrais badges et statistiques

**Contexte :** Semaine 7 du plan de développement. `profile.tsx` était également un placeholder vide identique à `home.tsx`.

**Modifications :**
- Avatar, niveau et barre de progression via `getLevel(xp)`
- 3 cartes stats (streak, XP total, leçons complétées) depuis `calculateStreak()`, `getTotalXP()`, `getCompletedLessons().length`
- Grille des 6 badges de `constants/badges.ts`, état débloqué/verrouillé croisé avec `getUnlockedBadges()`
- Toggle notifications ajouté en UI seulement

**Note ouverte :** aucune logique de notifications n'existe dans le code (pas de permission système, pas de clé AsyncStorage, pas de push setup). Le toggle est un placeholder visuel non persisté — à construire réellement avant la Semaine 8, ou à retirer de l'écran si hors scope.

**Vérification :** identique à Home — syntaxe validée, pas encore testé sur appareil pour la même raison.

**Statut :** En attente de test sur appareil, puis commit et push sur `origin/Steven`.

---

## Écart identifié : expansion majeure du scope pendant la session

Le repo a considérablement évolué entre le début et la fin de cette session de travail, bien au-delà de ce que documentait le plan de projet original :

- **12 modules d'apprentissage** désormais définis dans `constants/learning.ts` (Alphabet, Numbers, Conversation, WH-Questions, Emotions, Animals, Food, Body Parts, Work, Internet, School, Sports) — le plan original n'en prévoyait que 2 (Alphabet, Numbers) pour le MVP
- **Verrouillage des modules retiré** : `isModuleLocked()` retourne désormais toujours `false` ("All dictionary modules stay open for free browsing") — contredit la règle du doc de projet ("Chiffres déverrouillé uniquement après avoir complété l'alphabet")
- **Onglet "Learn" renommé "Dictionary"**, nouvel onglet **"Practice"** ajouté (4 onglets au lieu de 3), nouvelle barre de navigation custom (`PillTabBar`)
- **Nouveau système de favoris** (`toggleFavoriteLesson`, `getFavoriteLessons`) et de défis quotidiens (`getDailyChallengeProgress`) non documentés dans le plan original

**À faire :** le document de projet principal a besoin d'une révision complète pour refléter cette nouvelle direction produit (dictionnaire libre plutôt que progression linéaire verrouillée) — pas juste le wiki.

## Écart identifié : bug d'affichage Android — pattern `style={({ pressed }) => ...}` confirmé et corrigé partout

Symptôme : des écrans entiers (Dictionary, Alphabet/module, Quiz, Lesson, Practice) affichaient du contenu sans style (texte brut, pas de carte/couleur/icône) sur Android, alors que le rendu web (`localhost:8081`) était toujours correct.

**Confirmé sur 2 cas indépendants, avec un serveur Metro fraîchement démarré (pas de processus zombie) :** remplacer `style={({ pressed }) => [...]}` par un tableau statique `style={[...]}` (sans accès à l'état `pressed`) règle le problème sur `PrimaryButton.tsx` et sur `app/module/[id].tsx` (grille de signes, bouton retour, carte practice).

**Correctif généralisé à tout le projet** — tous les fichiers utilisant ce pattern ont été corrigés :
- `components/ui/PrimaryButton.tsx`
- `components/ui/ModuleCard.tsx`
- `app/module/[id].tsx`
- `app/lesson/[id].tsx`
- `app/quiz/[lessonId].tsx`
- `app/quiz/results.tsx`
- `app/practice-mode/[mode].tsx`
- `app/(tabs)/learn.tsx`
- `app/(tabs)/practice.tsx`

**Effet secondaire assumé :** l'effet visuel d'assombrissement au clic (`pressed && styles.pressed`, `opacity.pressed`) a été retiré partout où ce pattern existait. À réintroduire plus tard via `onPressIn`/`onPressOut` + `useState` si l'équipe veut le feedback visuel au clic, sans revenir à la syntaxe `({ pressed }) =>`.

**Point non résolu :** ce pattern est la syntaxe officiellement documentée et recommandée par React Native pour `Pressable`, utilisée dans quasiment tout le projet sans problème habituellement ailleurs dans l'écosystème RN. La cause exacte du dysfonctionnement sur cet environnement Android précis (version de Hermes ? version de React Native ? interaction avec `react-native-reanimated`/`react-native-worklets` après l'upgrade SDK 57 ?) reste non identifiée — seul le symptôme est corrigé, pas la cause racine. Si le bug réapparaît après une future mise à jour de dépendances, cette piste vaut la peine d'être réexaminée en profondeur plutôt que re-patchée à l'aveugle.
## 2026-07-22 | Branche `Steven` | Steven Atchall

### Images ajoutées pour le module WH Questions

**Contexte :** Le module "Questions" (`wh-questions`) existait déjà dans `constants/whQuestions.ts` avec 8 signes (what, where, when, who, why, how, whats-your-name, how-are-you), mais aucun n'avait jamais eu d'image — `mediaStatus: 'needs-recording'` sur toute la liste depuis sa création. De plus, le mécanisme de câblage lui-même était incomplet : `VocabSign` (le type utilisé par Questions et Conversation) n'avait même pas de champ pour recevoir une image, contrairement à `AslGlyph` (utilisé par Alphabet/Numbers).

**Modifications :**
- Création de `constants/whQuestionImages.ts` : dictionnaire `id → require(image)`, même pattern que `LETTER_IMAGES`/`NUMBER_IMAGES` (fichier séparé des données, pas de champ `image` sur les objets `VocabSign` eux-mêmes)
- Mise à jour de `lib/signImages.ts` (`isImageModule`, `peekSignImage`) pour reconnaître `'wh-questions'` comme un module illustré, au même titre qu'`alphabet`/`numbers`
- `mediaStatus` des 8 entrées passé à `'ready'` dans `constants/whQuestions.ts`
- Ajout des 8 fichiers images dans `assets/asl/questions/` : `what.png`, `where.png`, `when.png`, `who.png`, `why.png`, `how.png`, `whats-your-name.png`, `how-are-you.png`

**Écart corrigé au passage :** un souci de nommage sur `how-are-you.png` a causé un échec de build (`Unable to resolve`) — le fichier local ne correspondait pas exactement au nom attendu dans `whQuestionImages.ts`. Résolu par Steven en renommant le fichier local pour matcher.

**Verification :**
- Syntaxe/typage validés (compilation TypeScript isolée) — aucune erreur
- Build Android réussi après correction du nom de fichier

**Statut :** À committer et pousser sur `origin/Steven`.

**Note pour Rayann :** `constants/conversation.ts` (le module Conversation) a exactement le même problème que Questions avait — `mediaStatus: 'needs-recording'` partout, zéro image. Le même pattern (`constants/conversationImages.ts` + entrée dans `lib/signImages.ts`) peut être répliqué directement si/quand des illustrations sont prêtes pour ce module aussi.

---

## 2026-08-05 | Branche `Rayann` | Rayann Sagnon

### Path islands, unites Alphabet, profil photo / avatars

**Contexte :** Continuer le rituel Daily Quiz avec un parcours Home en iles, des sessions Alphabet par blocs, et une identite profil partagee avec Home.

**Modifications :**
- Nav a 3 onglets : Home / Practice / Profile (retrait de Dictionary / `learn.tsx`)
- Home : parcours modules en iles (`LearningPath` / `PathNode`), avatar cliquable vers Profile, streak rouge, gems
- Alphabet : 4 unites A-G, H-N, O-T, U-Z (`constants/alphabetUnits.ts`) + boss ; tap unite -> session mixte MCQ lettre/signe + matching (`app/quiz/unit/[unitId].tsx`)
- Progression : une unite completee marque toutes ses lettres ; verrouillage dur entre unites ; Browse A-Z conserve
- Profil : photo (expo-image-picker + copie locale), 10 avatars cartoon, edition du nom ; priorite photo -> avatar -> initiales
- Identite partagee via `lib/profileIdentity.ts` / `ProfileAvatarView`
- Practice : sous-titre simplifie, retrait de la ligne Favorites en haut
- UI : glass frames / back button, backdrop, polish Daily / module / lecons
- Dependances : `expo-image-picker`, `expo-file-system`

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `98fdbd1` pousse sur `origin/Rayann`.

---

## 2026-08-05 | Branche `Rayann` | Rayann Sagnon

### Avatars profil style personnages

**Contexte :** Remplacer les avatars trop minimalistes (visages smiley) par des bustes personnages avec coiffure, vetements et accessoires.

**Modifications :**
- 10 PNG dans `asl-app/assets/avatars/` regeneres en style personnage (buste)

**Statut :** Commit `0c1911c` pousse sur `origin/Rayann`.

---

## 2026-08-07 | Branche `main` | Rayann Sagnon

### Merge Rayann -> main

**Contexte :** Integrer tout le travail Rayann (path islands, unites Alphabet, profil/avatars, retrait Dictionary) sur la branche stable.

**Actions :**
- Merge `Rayann` dans `main` (conflits resolus, `learn.tsx` supprime)
- Push `origin/main` (`ceac073`)
- Sync `Rayann` avec `main`

**Statut :** `origin/main` et `origin/Rayann` a jour.

---

## 2026-08-07 | Branche `Rayann` | Rayann Sagnon

### Boucle unites Numbers (+ scaffold Conversation)

**Contexte :** Etendre la meme boucle pedagogique Alphabet (iles unites -> session MCQ + matching -> deverrouillage) a Numbers, puis preparer Conversation.

**Modifications :**
- Modele partage `constants/moduleUnits.ts` : `ALPHABET_UNITS`, `NUMBERS_UNITS` (0-4 / 5-9), `CONVERSATION_UNITS` (Greet / Courtesy / Basics)
- `alphabetUnits.ts` reexporte les helpers Alphabet pour compatibilite
- Path : `getLessonPathState` utilise des iles unites pour Alphabet et Numbers ; Conversation reste lecon-par-lecon tant qu'il y a moins de 4 medias quiz
- Module screen : Browse verrouille par unite pour tout module a path unites
- Session unitaire generique (`generateModuleUnitSession`, ecran `quiz/unit/[unitId]`) avec copy letter/number selon le module
- Results / storage : moduleId dynamique (alphabet ou numbers)

**Verification :**
- `npx tsc --noEmit` : OK

**Statut :** Commit `b4fe6b1` pousse sur `origin/Rayann` et `origin/main`.

---

## 2026-08-07 | Branche `Rayann` + `test/sdk-54-expo-go` | Rayann Sagnon

### Practice Mirror : guide Face ID puis reconnaissance Alphabet

**Contexte :** Le Mirror etait une camera + checklist manuelle ("No AI scoring"). Besoin d'un cadrage type Face ID, puis d'une vraie reconnaissance.

**Phase 1 (Expo Go) :**
- Mirror plein ecran + ovale / silhouette main (`HandGuideOverlay`)
- Flux guide : Align hand -> Hold steady -> Compare to model -> I practiced
- Model en PiP ; tip / handshape ; copy honnete (pas de faux scoring en Expo Go)
- Sync sur `test/sdk-54-expo-go` pour tests iPhone

**Phase 2 (development build, SDK 57 / Rayann) :**
- `expo-dev-client`, `react-native-vision-camera`, `eas.json` (profil `development`)
- Templates geometriques A-Z (`lib/aslHandMatch.ts`) + facade tracking (`lib/handTracking.ts`)
- Pont MediaPipe Hands (`lib/mediapipeHands.ts`) pret a recevoir les 21 landmarks natifs
- En Expo Go : mode guided-only ; live match actif dans un build EAS development

**Commandes Phase 2 :**
- `npm run eas:dev:ios` / `eas:dev:android` puis `npm run start:dev-client`
- Brancher ensuite le frame processor MediaPipe Hands natif sur VisionCamera

**Statut :** `907aac0` sur `origin/Rayann` ; sync test `5239cf3` sur `origin/test/sdk-54-expo-go`.

---

## 2026-08-07 | Branche `Rayann` | Rayann Sagnon

### Practice Mirror Phase 2 : MediaPipe Hands (dev build)

**Contexte :** Brancher une vraie detection de main pour scorer Alphabet dans Practice Mirror. Impossible dans Expo Go iOS (pas de MediaPipe drop-in).

**Modifications :**
- Module Expo local `modules/signs-hand-landmarker` (iOS Swift + Android Kotlin, MediaPipe Tasks Vision 0.10.14, modele `hand_landmarker.task`)
- `LiveHandCamera` : preview expo-camera + snapshots periodiques + `detectFromUri`
- Mirror : mode `live` en development build quand le module natif est disponible ; Expo Go reste guided-only
- Dependance `signs-hand-landmarker` (file:), scripts `eas:dev:ios` / `eas:dev:android` / `start:dev-client`

**Comment tester :**
1. Compte Expo / Apple pour device iOS
2. `cd asl-app` puis `npm run eas:dev:ios` (ou android)
3. Installer le build sur le telephone
4. `npm run start:dev-client` et ouvrir Mirror sur une lecon Alphabet

**Verification :**
- `npx tsc --noEmit` : OK

**Limite :** Expo Go = guide seul. Live match = development build uniquement.

---

## 2026-08-07 | Branche `test/sdk-54-expo-go` | Rayann Sagnon

### Branche jetable Expo SDK 54 (Expo Go iPhone)

**Contexte :** Expo Go sur l'App Store iPhone est en SDK 54 ; `main`/`Rayann` restent en SDK 57.

**Actions :**
- Branche `test/sdk-54-expo-go` depuis `b4fe6b1`
- Downgrade `asl-app` vers Expo SDK 54 (RN 0.81 / React 19.1)
- Retrait du plugin invalide `expo-status-bar` dans `app.json`
- Fix TypeScript : `StyleSheet.absoluteFillObject` (PathNode / SignGlassFrame)

**Important :** Ne pas merger cette branche dans `main` ou `Rayann`.

**Statut :** Poussee sur `origin/test/sdk-54-expo-go` pour tests Expo Go.

---
## 2026-07-22 | Branche Steven | Steven Atchall
*Contenu Gen Z pour les reminders, avec streak dynamique façon Duolingo*

Contexte : Rayann avait déjà construit tout le système de reminders (lib/reminders.ts, lib/onboardingStorage.ts : permissions, programmation hebdomadaire par jour, toggle dans Profile) mais avec un seul message générique et statique ("Time for today's signs" / "Open SIGNS and complete your Daily Quiz."). Objectif : un ton Gen Z, et un comportement plus proche de Duolingo (contenu qui réagit au streak réel plutôt qu'un texte figé).

*Modifications dans lib/reminders.ts :*

Deux pools de messages séparés : ZERO_STREAK_MESSAGES (5 messages, streak à 0 — incite à démarrer) et ACTIVE_STREAK_MESSAGES (17 messages, streak > 0 — incite à protéger le streak existant)
Le vrai streak de l'utilisateur (calculateStreak() de lib/storage.ts) est injecté dans le texte via un placeholder {streak} (ex: "bestie your 7 day streak is calling 🔥")
Sélection aléatoire (Math.random()) dans le pool approprié à chaque programmation, pas un message fixe par jour de la semaine

*Modification dans app/index.tsx :*

Appel silencieux (fire-and-forget) à syncPracticeReminders() à chaque lancement de l'app, en plus des déclencheurs existants (fin d'onboarding, toggle dans Profile). Sans ça, le streak injecté dans les messages resterait figé à sa valeur du jour où l'utilisateur a activé les reminders, et ne se mettrait jamais à jour.

Limite structurelle assumée (pas un bug) : contrairement à Duolingo, il n'y a aucun backend ici — les notifications sont programmées localement à l'avance sur l'appareil. Le contenu (streak inclus) ne se rafraîchit qu'à l'ouverture de l'app, pas en temps réel. Si l'utilisateur n'ouvre pas l'app pendant plusieurs jours, le chiffre de streak affiché dans la prochaine notification programmée peut être légèrement obsolète jusqu'à la prochaine ouverture.

*Vérification :*

Syntaxe/typage validés (compilation TypeScript isolée) — aucune erreur
Non testé en conditions réelles de notification programmée au moment de la rédaction (nécessite d'attendre l'heure programmée sur l'appareil physique pour confirmer visuellement)

Statut : À tester sur appareil, puis committer et pousser sur origin/Steven.

## 2026-07-23 | Branche `Steven` | Steven Atchall

### Bug critique Expo Go/Android résolu : cause racine identifiée dans le code source d'expo-notifications

**Contexte :** Après l'ajout du contenu Gen Z (voir entrée précédente), un simple `import * as Notifications from 'expo-notifications'` faisait planter l'app en cascade sur Android via Expo Go — pas juste un warning, un vrai crash qui effaçait le `default export` de `app/index.tsx`, cassant toute la navigation (`Cannot read property 'ErrorBoundary' of undefined`).

**Diagnostic effectué en lisant le vrai code source du package** (téléchargé via `npm pack expo-notifications@57.0.8` pour inspection) :
- Le point d'entrée principal du package (`expo-notifications/build/index.js`) réexporte automatiquement `DevicePushTokenAutoRegistration.fx.js`
- Ce fichier appelle `addPushTokenListener()` au niveau racine du module, qui appelle `warnOfExpoGoPushUsage()`
- Sur Android, cette fonction fait `throw new Error(...)` **de façon synchrone**, dès que le module est évalué — même sans jamais appeler la moindre fonction push nous-mêmes
- C'est un comportement documenté d'Expo (push distant retiré d'Expo Go depuis le SDK 53), mais son déclenchement est plus agressif que prévu : il suffit d'importer le package, pas de l'utiliser

**Fix appliqué :** remplacement de l'import du barrel principal par des **imports profonds** ciblant directement les fichiers internes nécessaires, aucun desquels ne touche au fichier fautif (vérifié un par un dans le code source) :
```ts
import { requestPermissionsAsync } from 'expo-notifications/build/NotificationPermissions';
import { setNotificationHandler } from 'expo-notifications/build/NotificationsHandler';
import { scheduleNotificationAsync } from 'expo-notifications/build/scheduleNotificationAsync';
import { cancelScheduledNotificationAsync } from 'expo-notifications/build/cancelScheduledNotificationAsync';
import { SchedulableTriggerInputTypes } from 'expo-notifications/build/Notifications.types';
```

**Risque assumé et documenté dans le code :** ces chemins sont des détails d'implémentation interne du package, pas une API publique. Une future mise à jour d'`expo-notifications` pourrait réorganiser ces fichiers et casser ces imports silencieusement. Si `npm update` fait échouer la compilation sur ces lignes précises, c'est la première piste à vérifier — pas un signe que le reste du code est cassé.

**Fausses pistes explorées avant de trouver la vraie cause** (documentées pour éviter de les retenter) :
- Chargement dynamique (`await import(...)`) avec déballage `.default` — ne réglait qu'un symptôme différent (la forme du module), pas la cause
- `try/catch` autour de l'import dynamique — inefficace car l'erreur ne se déclenchait pas de façon synchrone dans le contexte attrapable, contrairement à ce qu'on pensait initialement
- Détection d'environnement Expo Go pour désactiver toute la fonctionnalité — aurait fonctionné mais désactivait aussi les notifications locales, qui restent pourtant supportées par Expo Go selon la doc officielle

---

### Refactor : annulation sélective des notifications par ID, pas globale

**Problème potentiel évité :** la première version utilisait `cancelAllScheduledNotificationsAsync()`, qui aurait supprimé **toutes** les notifications programmées de l'app entière à chaque resynchronisation — y compris celles d'une future fonctionnalité sans rapport avec les reminders de pratique.

**Fix :** les IDs de notification retournés par `scheduleNotificationAsync()` sont maintenant sauvegardés dans AsyncStorage (`@signs/practice-reminder-notification-ids`). L'annulation (`cancelPracticeReminders()`) ne touche plus qu'aux notifications appartenant réellement à SIGNS, une par une via `cancelScheduledNotificationAsync(id)`.

**Autres améliorations dans la même passe :**
- `exportLocalProgress()`/`resetLocalProgress()` utilisent `AsyncStorage.getAllKeys()` dynamiquement plutôt qu'une liste de clés codée en dur — évite qu'une nouvelle clé de stockage ajoutée ailleurs dans l'app soit oubliée dans l'export/reset
- `toExpoWeekday()` retourne `null` plutôt que de `throw` sur une valeur de jour invalide — un jour corrompu dans les données ne fait plus planter la synchronisation entière, juste sauter ce jour-là
- Nouvelle fonction `syncPracticeRemindersAfterQuiz()` — alias explicite pensé pour être appelé juste après `saveQuizResult()`, pour que le streak injecté dans les prochaines notifications reflète la progression immédiate plutôt que d'attendre le prochain lancement de l'app. **Pas encore câblée nulle part** — à faire si on veut vraiment ce comportement.

---

### Reminders activés par défaut

**Modifications :**
- `app/onboarding-setup.tsx` : l'étape "notifications" de l'onboarding affiche désormais "Yes" présélectionné (`useState<boolean | null>(true)` au lieu de `null`) — l'utilisateur garde la possibilité de choisir "No"
- `lib/onboardingStorage.ts` : le repli par défaut dans `getReminderSettings()` passe de `profile?.notificationsOptIn ?? false` à `?? true`, pour couvrir le cas où l'onboarding est sauté entièrement via `completeOnboardingWithoutProfile()`

**Verification (l'ensemble de la session) :**
- Syntaxe/typage validés (compilation TypeScript isolée) sur tous les fichiers touchés — aucune erreur
- Testé sur appareil Android réel via Expo Go : plus de crash, notifications locales fonctionnelles

**Statut :** À committer et pousser sur `origin/Steven`.
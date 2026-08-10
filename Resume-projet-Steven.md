# Resume projet : SIgns avec Steven

Document de cadrage pour Rayann Sagnon (@RayannSagnon) et Steven ATCHALL (@screadman).
Derniere mise a jour : 10 aout 2026.

---

## 1. Le projet en une phrase

**SIgns** (SIGNS) est une application mobile pour apprendre la langue des signes de facon gamifiee, inspiree de Duolingo : lecons courtes, quiz, progression, et pratique visuelle.

Vision affichee dans le README : rendre l'apprentissage de la langue des signes aussi accessible qu'une langue parlee, autour de deux piliers :

1. Dictionnaire visuel
2. Lecons structurees, pas a pas

---

## 2. L equipe

| Personne | GitHub | Role observe dans le repo |
|----------|--------|---------------------------|
| Steven ATCHALL | @screadman | Co-fondateur, owner du repo GitHub, forte contribution UI / onboarding / Home-Profil / assets |
| Rayann Sagnon | @RayannSagnon | Co-fondateur, fondations Expo, parcours Learn/Quiz, Mirror / MediaPipe, integration technique |

**Mode de travail :**
- Deux branches principales de travail : `Rayann` et `steven`
- Fusion periodique vers `main`
- ~6 h / semaine au depart (reunion mercredi + samedi), objectif de soumission stores autour du **25 aout 2026**

---

## 3. Ce que Steven a porte (historique Git)

Contributions typiques de Steven dans le depot :

- Creation initiale du repo et du README (vision produit)
- Onboarding : Get Started, slides, correctifs
- Composants UI de base (PrimaryButton, Card, TextInput, transitions)
- Redesign **Home** et **Profil** (identite, avatars / bustes)
- Assets : images de questions onboarding, images conversation
- Fixes UI (Pressable, conflits de merge)

En pratique, Steven pousse surtout le **produit visible** : premiere impression, ecrans d'entree, identite visuelle, contenu illustre.

---

## 4. Ce que Rayann a porte (historique Git)

- Initialisation Expo + navigation + theme
- Structure tabs, contenu alphabet / chiffres
- Parcours d'apprentissage (path, units, quiz, Daily Quiz)
- Practice Mirror + scaffolding hand-match + MediaPipe Hands (builds de developpement)
- Stabilisation Expo Go / bugs de quiz / polish technique
- Documentation wiki et workflow branches

En pratique, Rayann pousse surtout la **boucle d'apprentissage** et les **briques techniques avancees**.

---

## 5. Etat actuel du produit (aout 2026)

### Deja en place
- Onboarding personnalise
- Home / Practice / Profile (et Learn selon navigation)
- Alphabet A-Z + Numbers 0-9 (images locales)
- Modules conversation / dictionnaire (contenu en croissance)
- Quiz, Daily Quiz, resultats, progression locale (AsyncStorage)
- Modes pratique (flashcards, matching, fingerspelling, mirror)
- Pages legales (privacy / terms)
- Pas d'auth ni de backend pour cette version

### En cours / recent sur `Rayann`
- Practice Mirror guide + MediaPipe Hands landmarker (dev builds)
- Challenges / gauges / gems

### Pas encore livre
- Auth + comptes utilisateurs
- Backend (Supabase ou autre)
- Soumission App Store / Play Store
- Multi-langues des signes (LSQ / LSF) : ambition long terme, MVP = ASL

---

## 6. Ambitions (produit et duo)

### Ambition courte terme (deadline 25 aout)
Livrer une app **soumise** sur les stores, jouable de bout en bout :
apprendre, reviser, pratiquer, revenir chaque jour (Daily Quiz / streak).

### Ambition produit visible dans le projet
Ce que le README et le code laissent clairement entrevoir :

1. **Reference d'apprentissage ASL mobile** en Amerique du Nord (vision "un jour")
2. **Dictionnaire + lecons** comme double porte d'entree
3. **Gamification serieuse** : XP, streaks, badges, units, boss quizzes
4. **Pratique active** : pas seulement reconnaitre un signe, mais le produire (Mirror / camera)
5. **Conversation reelle** : grettings, courtesy, questions WH, culture Deaf
6. **Extension future** : LSQ / LSF, auth, sync cloud, plus de vocabulaire

### Ambitions "potentielles" du cote Steven (lues dans son travail, pas declarees)

Sans parler a sa place, son pattern de commits suggere un interet fort pour :

- La **premiere experience utilisateur** (onboarding, Get Started)
- L'**identite de marque** (Home, Profil, personnages / bustes)
- Le **contenu illustre** (questions, conversation)
- Un produit qui "parait fini" meme avant le backend

Hypothese de travail utile pour Rayann : Steven veut un produit **beau, clair, motivant** ; Rayann apporte la **profondeur pedagogique et technique**. Les deux ambitions se completent si Home/Profil/onboarding restent stables pendant que Learn/Practice/Mirror avancent.

---

## 7. Risques a surveiller ensemble

1. **Divergence de branches** (`Rayann` vs `steven`/`main`) avant la soumission
2. **Scope camera / MediaPipe** trop ambitieux pour la deadline stores
3. **Temps store** (comptes Apple/Google, builds EAS, review) sous-estime
4. **Deux visions de navigation** (tabs qui ont evolue) a figer avant polish final

---

## 8. Proposition de "One Thing" commune jusqu'au 25 aout

> Soumettre une version stable, belle, et complete sur le parcours Apprendre + Daily Quiz + Profil, avec Mirror en bonus seulement s'il est fiable sur device.

Tout le reste (auth, LSQ/LSF, sync cloud) = version suivante.

---

## Liens utiles

- Repo : https://github.com/screadman/SIgns
- Branche Rayann : https://github.com/screadman/SIgns/tree/Rayann
- Branche steven : https://github.com/screadman/SIgns/tree/steven
- Wiki contenu ASL : [Contenu ASL](Contenu-ASL)
- Journal : [Journal des modifications](Journal-des-modifications)

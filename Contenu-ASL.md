# Contenu ASL

## Format

Images PNG locales pour Alphabet et Numbers.
Autres modules vocabulaire : placeholders texte tant que les illustrations ne sont pas pretes.

## Alphabet A-Z

| Element | Detail |
|---------|--------|
| Origine | Wikimedia Commons |
| Auteur | wpclipart.com |
| Licence | Domaine public |
| Catalogue | [Category:ASL letters](https://commons.wikimedia.org/wiki/Category:ASL_letters) |
| Stockage | Local : `asl-app/assets/asl/letters/` |
| Mapping | `asl-app/constants/aslLetters.ts` (`ASL_LETTERS`) |
| Parcours | 4 unites : A-G, H-N, O-T, U-Z (`constants/alphabetUnits.ts`) puis boss |
| Session | MCQ lettre/signe + matching (`app/quiz/unit/[unitId].tsx`) |

## Chiffres 0-9

| Element | Detail |
|---------|--------|
| Origine | Wikimedia Commons |
| Source | [Asl alphabet gallaudet.png](https://commons.wikimedia.org/wiki/File:Asl_alphabet_gallaudet.png) |
| Licence | Domaine public |
| Stockage | Local : `asl-app/assets/asl/numbers/` |
| Mapping | `asl-app/constants/aslLetters.ts` (`ASL_NUMBERS`) |

## Conversation

Hello, Goodbye, Good morning, Meet you, Nice to meet you!, I'm fine, Excuse me, Thank you, You're welcome!, Please, Again, Yes, No.

Media: aucun pour l instant (placeholder).
Mapping: `asl-app/constants/conversation.ts`

## Questions (WH)

What?, Where?, When?, Who?, Why?, How?, What's your name?, How are you?

Mapping: `asl-app/constants/whQuestions.ts`

## Parcours d apprentissage

Home affiche les modules en iles (Alphabet, Numbers, Conversation, WH, etc.).
Dans Alphabet, le path montre les 4 unites + boss (plus une ile par lettre).
Browse A-Z reste disponible dans le module pour consulter une lettre.

## Practice

| Zone | Role |
|------|------|
| Daily Quiz | Rituel quotidien, protege le streak |
| Modes | Quiz, Flashcards, matching, Mirror, Challenges |

Nav: Home / Practice / Profile

## Attribution

Voir `asl-app/assets/asl/SOURCES.md`.

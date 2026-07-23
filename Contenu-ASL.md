# Contenu ASL

## Format

Images PNG locales pour Alphabet et Numbers.
Conversation et WH Questions: pas de media pour l instant (placeholder dans l app).

## Alphabet A-Z

| Element | Detail |
|---------|--------|
| Origine | Wikimedia Commons |
| Auteur | wpclipart.com |
| Licence | Domaine public |
| Catalogue | [Category:ASL letters](https://commons.wikimedia.org/wiki/Category:ASL_letters) |
| Stockage | Local : `asl-app/assets/asl/letters/` |
| Mapping | `asl-app/constants/aslLetters.ts` (`ASL_LETTERS`) |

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

## WH Questions

What?, Where?, When?, Who?, Why?, How?, What's your name?, How are you?

Mapping: `asl-app/constants/whQuestions.ts`

## Acces libre

Alphabet, Conversation, WH Questions et Numbers sont ouverts (pas de verrou module ni lecon par lecon).
La pratique est optionnelle (banniere module + modes Practice).

## Learn vs Practice

| Zone | Role |
|------|------|
| Learn | Parcourir les signes librement |
| Practice | Modes: Quiz, Flashcards, Sign matching, Alphabet matching |

Nav: Home / Learn / Practice / Profile (icone Practice: puzzle)

## Attribution

Voir `asl-app/assets/asl/SOURCES.md`.

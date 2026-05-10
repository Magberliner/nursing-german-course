# Interactive Course Building Reference

Use this reference when creating a new interactive learning website in another topic. The goal is to build a rich workbook-style course, not a shallow summary.

## Core Rule

Every module must contain 3 complete lessons.

Do not mark a module complete until lesson 1, lesson 2, and lesson 3 all include:

- 20 vocabulary words with English translation
- 20 verbs with English translation and example sentences
- Mission/situation
- Dialogue
- Reading text at B1-B2 or target level
- At least 10 reading questions
- Grammar or skill explanation with examples
- At least 12 quiz questions
- 15 sentence-building exercises
- Writing task with structure
- Model answer
- Master answer / answer key for all exercises

## Course Shape

Recommended rhythm:

- 10 modules
- 3 lessons per module
- 30 lessons total
- Each module has one clear professional theme
- Each lesson trains one realistic situation

Example module structure:

```text
Module 1: Foundations / Introduction
  Lesson 1.1: First core situation
  Lesson 1.2: Related planning or communication task
  Lesson 1.3: More difficult human/professional case

Module 2: Acute or high-priority situations
  Lesson 2.1
  Lesson 2.2
  Lesson 2.3
```

## Lesson Tabs

Each lesson should use the same tab structure:

```text
Mission
Vocab Lab
Verb Lab
Reading
Grammar Drill
Writing
Master Answer
Skill Check
```

This makes the course predictable. The learner should always know where to find words, grammar, writing, and answers.

## Lesson Data Template

Use this structure for every lesson:

```js
{
  title: "Course X.Y - Lesson title",
  warmup: [
    "Short task before learning.",
    "Mark or sort important information.",
    "Prepare one useful sentence."
  ],
  lexicon: [
    ["German word", "English translation", "category"]
  ],
  verbs: [
    ["German verb", "English translation", "Example sentence."]
  ],
  dialogue: [
    ["Speaker", "Line of dialogue."]
  ],
  form: [
    ["Field", "Information"]
  ],
  reading: "Short reading summary.",
  readingLong: "<p>Longer reading paragraph 1.</p><p>Paragraph 2.</p><p>Paragraph 3.</p>",
  readingQuestions: [
    ["Question?", "Answer."]
  ],
  grammarLesson: [
    {
      title: "1. Grammar topic",
      explanation: "Clear explanation.",
      examples: ["Example 1.", "Example 2.", "Example 3."]
    }
  ],
  grammarQuiz: [
    ["Sentence with ___.", "correct answer", ["option 1", "option 2", "option 3"]]
  ],
  sentenceExercises: [
    ["Prompt with word order help", "Full correct answer."]
  ],
  writingExample: {
    task: "Writing task and word count.",
    structure: [
      ["Part 1", "What to write."]
    ],
    model: "Complete model answer."
  },
  qualityCards: [
    ["Quality", "Why this answer works."]
  ]
}
```

## Content Depth Standard

A good lesson should feel like a workbook page plus an interactive website.

For each lesson, include:

- A realistic case
- A professional dialogue
- A vocabulary set
- A verb/action set
- A grammar lesson connected to the case
- Interactive practice
- Writing support
- Full answers

Avoid:

- Only giving a list of words
- Very short readings
- Grammar drills without explanation
- Writing tasks without model examples
- Missing answer keys
- Completing only lesson 1 of a module

## Vocabulary Pattern

Use 20 words per lesson.

Each word should include:

```text
German | English | category
```

Categories can be:

```text
document
symptom
risk
communication
care
planning
team
law
ethics
material
```

Include workbook-style exercises:

- Complete the word
- Fill sentences from a word bank
- Translate or explain in simple language

## Verb Pattern

Use 20 verbs per lesson.

Each verb should include:

```text
German verb | English | German example sentence
```

For professional topics, verbs should be action-based:

```text
dokumentieren
informieren
beobachten
einschätzen
weiterleiten
anleiten
begründen
vereinbaren
```

## Reading Pattern

Use 3 paragraphs:

1. Situation and problem
2. Details, risks, resources, or communication
3. Action, documentation, and follow-up

Then add at least 10 questions with answers.

## Grammar Pattern

Grammar must be taught, not only tested.

Each grammar section needs:

- Title
- Explanation
- 3 examples

Good grammar topics:

```text
weil / dass / wenn / obwohl
Passiv
Konjunktiv II
indirekte Fragen
Infinitiv mit zu
Adjektivendungen
Modalverben
Relativsätze
objektiver Stil
```

## Sentence Exercise Pattern

Each lesson needs 15 sentence-building exercises.

Example:

```text
Die Pflegekraft dokumentiert, ________.
(dass - die Patientin - Schmerzen - angibt)

Answer:
Die Pflegekraft dokumentiert, dass die Patientin Schmerzen angibt.
```

Mix:

- dass-Sätze
- weil-Sätze
- wenn-Sätze
- indirect questions
- passive sentences
- professional documentation sentences

## Writing Pattern

Every writing task needs:

- Clear task
- Word count
- Structure
- Model answer

Example structure:

```text
1. Situation
2. Problem / observation
3. Resource / risk
4. Measure
5. Follow-up / documentation
```

## Master Answer Pattern

The Master Answer section must include answers for:

- Vocabulary exercises
- Word bank exercises
- Reading questions
- Grammar quiz
- Sentence-building exercises
- Writing model

The learner should never need to guess whether an answer is correct.

## Design Pattern

For the website:

- Use a modern dashboard layout
- Show modules in a side navigation
- Use lesson cards
- Use tabs for each lesson part
- Use soft, friendly colors
- Keep typography easy to read
- Make buttons clearly active when clicked
- Use real photos where helpful
- Avoid making it look like a landing page

## Quality Checklist

Before saying a module is complete, check:

```text
[ ] Lesson 1 complete
[ ] Lesson 2 complete
[ ] Lesson 3 complete
[ ] Each lesson has 20 words
[ ] Each lesson has 20 verbs
[ ] Each lesson has reading text
[ ] Each lesson has 10 reading questions
[ ] Each lesson has grammar explanation
[ ] Each lesson has 12 quiz questions
[ ] Each lesson has 15 sentence exercises
[ ] Each lesson has writing model
[ ] Each lesson has master answers
[ ] Navigation shows complete lessons, not preview
[ ] Default/fallback HTML is not stale
```

## Reusable Prompt

Use this prompt to create a new course in another topic:

```text
Create an interactive workbook-style course for [TOPIC].

Course length:
- 10 modules
- 3 lessons per module
- 30 lessons total

For every lesson include:
- realistic situation
- dialogue
- 20 vocabulary words with English
- 20 verbs with English and example sentence
- long reading text
- 10 reading questions with answers
- grammar/skill explanation with examples
- 12 quiz questions
- 15 sentence-building exercises
- writing task with structure
- model answer
- master answer key for every exercise

Make it interactive as a website with:
- module sidebar
- lesson cards
- tabs: Mission, Vocab Lab, Verb Lab, Reading, Grammar Drill, Writing, Master Answer, Skill Check
- modern readable design

Important rule:
Do not complete only lesson 1 of each module. Every module must have all 3 lessons complete.
```

## Development Note

When building in HTML/JS, add a coverage check that confirms every lesson has:

```js
title
lexicon.length >= 20
verbs.length >= 20
readingQuestions.length >= 10
grammarQuiz.length >= 12
sentenceExercises.length >= 15
writingExample
vocabExercises
```

This prevents accidentally leaving lessons as previews.

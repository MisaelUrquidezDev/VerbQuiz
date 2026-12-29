<p align="right"><a href="README.md"><kbd>Español</kbd></a></p>

# VerbQuiz: an interactive English verb trainer

An educational web application for practicing the three main English verb forms: *present* (base form), *past simple* and *past participle*.

## Overview

VerbQuiz shows a verb in Spanish and asks the student to type its three English forms, one at a time. Unlike multiple choice, this format requires actively recalling each answer. The application gives immediate feedback, an explanation for each verb and the option to review mistakes at the end of a session.

## Objectives

- Strengthen memorization of regular and irregular verbs through active recall.
- Provide immediate feedback at every step.
- Support self-directed study, adapted to the student's time and level.
- Apply web development fundamentals without frameworks.

## Features

- **198-verb bank:** 65 irregular and 133 regular, each with an explanatory note.
- **Six practice modes:** in order, shuffled, irregular only, regular only, 25 random and 50 random.
- **Flexible checking:** ignores capitalization and extra spaces, and accepts variants such as *got* or *gotten*.
- **Hints:** grammar tips for the form being answered, with the option to reveal the answer.
- **Session tracking:** progress, correct answers, mistakes and streak.
- **Mistake review:** builds a new session from failed or skipped verbs.
- **Responsive interface:** desktop and mobile layout with supporting animations.

The application interface, hints and notes are in Spanish.

## Technologies

| Technology | Use |
|---|---|
| HTML5 | Screen structure |
| CSS3 | Responsive design, variables and animations |
| JavaScript (ES6+) | Quiz logic and DOM handling |
| Google Fonts | Nunito and JetBrains Mono typefaces |

## Installation

No dependencies or build step are required.

```bash
git clone https://github.com/misaelcuentuauwu-source/ingles_practice.git
cd ingles_practice
```

Open `index.html` in a modern browser. An internet connection is only needed to load the fonts.

## Usage

1. Select a practice mode and press **¡Comenzar!** (Start).
2. Type the requested form and press <kbd>Enter</kbd>.
3. Review the feedback and continue with the next verb.
4. At the end, check your results or practice your mistakes.

| Shortcut (in answer fields) | Action |
|---|---|
| <kbd>Enter</kbd> | Check the answer |
| <kbd>Shift</kbd> + <kbd>Enter</kbd> | Skip the verb |

## Project structure

```
ingles_practice/
├── index.html     # Interface, verb bank and logic
├── style.css      # Styles and animations
├── README.md      # Documentation (Spanish)
└── README.en.md   # Documentation (English)
```

## Limitations and future work

- Progress is lost on page reload; it could be saved with `localStorage`.
- Revealing an answer does not yet lower the score.
- Shuffling could be improved with the Fisher-Yates algorithm.
- The verb bank and logic could be moved to separate `.js` files.
- Spaced repetition could be added to prioritize difficult verbs.

## Author

**Misael Urquidez Arredondo**

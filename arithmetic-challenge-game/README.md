# Arithmetic Challenge Game

C Programming Team Mini-Project (U25RCSG01) — Team TTitans, KPRIET ECE, 2026–2027

A console-based application in C to practise basic arithmetic through short, repeatable quiz rounds.

## Features
- Personalised play: player name in welcome, result and goodbye messages
- Three difficulty levels: Easy (up to 10), Medium (up to 50), Hard (up to 100)
- Five operation choices: addition, subtraction, multiplication, division, mixed
- Ten random questions per round with instant feedback
- Revision list of wrongly answered questions
- Session summary: rounds played, total score, best score, overall percentage
- Input validation rejecting blank names, invalid choices and malformed answers
- Smart generation: subtraction never negative, division always whole-number

## Technical Details
- Language: C (ISO C99), single source file `arithmetic_challenge.c` (362 lines)
- Structure: 13 user-defined functions plus `main()`
- Concepts: arrays, strings, structures, pointers, loops, conditionals, `rand()`/`srand()`
- Compile: `gcc -Wall -Wextra -std=c99 -pedantic arithmetic_challenge.c -o ac`

## Testing
21/21 test cases passed, including boundary, input-validation and stress testing (45 rounds / 450 questions), with zero compiler warnings.

## Future Enhancements
- Timer with speed bonus
- File handling to save score history
- Graphical interface
- Adaptive question selection and leaderboard

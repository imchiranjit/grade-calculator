# CSL503 Grade Calculator

A lightweight, browser-based calculator for estimating a CSL503 weighted semester score.

## Grading components

| Component | Weight | Default maximum |
| --- | ---: | ---: |
| Mid Semester | 35% | 70 |
| End Semester | 45% | 100 |
| Lab | 10% | 200 |
| Quizzes & Lab Assignments | 10% | 900 |

## Usage

Open `index.html` in a web browser. Enter the obtained marks and, if needed, adjust the maximum marks for each component. The component scores and total update as you type.

Each component's weighted score is calculated as:

```text
(obtained marks / maximum marks) × component weight
```

Marks must be between zero and the entered maximum. Invalid values are indicated next to the affected component.

- **Reset marks** sets all obtained marks to zero and keeps the current maximums.
- **Restore defaults** resets obtained marks and restores the default maximums.

## Development

The calculator is implemented in a single HTML file with inline CSS and JavaScript. No build step or external dependencies are required.

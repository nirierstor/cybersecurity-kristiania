# PRO105 - Creative Web Project

Creative web project course focused on building websites with HTML and CSS.

## Assignments

Assignments are graded either A-F or Pass/Fail.

- [Assignment 1](assignments/assignment-1/website/): Individual assignment on the theme of outer space.
  Built a two-page website about black holes using only HTML and CSS: a landing page and a main page
  linked together.
  - **Planning:** Sketched both pages before coding (see [`dokumenter`](assignments/assignment-1/website/dokumenter/)).
  - **Layout:** Flexbox for the main layout, with relative and absolute positioning.
  - **Interaction and animation:** Hover and focus effects, transitions and `@keyframes` animations,
    including a rocket animation on the landing page.
  - **Code standards:** Followed a code-standards table and semantic HTML (`header`, `nav`, `main`, `footer`).
  - **Constraints:** No JavaScript, no frameworks, and only an approved list of HTML tags and CSS properties.

  **Grade:** Pass

## Exam

- **[Final exam](Exam/):** Group project on the theme of Edvard Munch. Each group member built one page
  of a five-page website using only HTML and CSS, linked together as a detective game where the user
  follows clues to find the stolen painting *The Scream*. I built page 5, the ending page, where a
  police officer returns the painting to the Munch Museum.
  - **Planning:** Sketched the page as a storyboard before coding, showing the animation sequence step by step.
  - **Animation:** A timed sequence using `@keyframes` and `animation-delay`: the officer walks in, hangs
    the painting on the wall, and turns to the user. Switching between three character images is done by
    fading one out while the next fades in.
  - **Confetti:** Built from empty `<span>` elements, with color classes, `nth-child` for individual
    position and timing, and CSS custom properties (`--landing`, `--snurr`) so one shared keyframe makes
    each piece land in a different spot on the floor.
  - **Interaction:** A speech bubble with a typewriter text effect, and a "back to start" button with a
    hover `transition` that appears after the animation finishes.
  - **Teamwork:** Shared navigation styles and folder structure across all pages. I also merged the pages
    and fixed broken image paths caused by renamed files and special characters (æøå).
  - **Constraints:** No JavaScript, no frameworks, and only an approved list of HTML tags and CSS properties.
    Use of AI is documented in comments in the code.

  **Grade:** Pending

## What I learned

- Build and structure websites with semantic HTML and CSS, using Flexbox and positioning.
- Create animations and interaction with pure CSS (`@keyframes`, transitions, custom properties).
- Plan before coding with sketches and storyboards.
- Work in a team with shared code, and handle merging and broken file paths.

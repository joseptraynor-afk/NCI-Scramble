# NCI Scramble — V1.5

A retro arcade game inspired by Konami's 1981 *Scramble*, named in homage to the National College of Ireland (NCI). Developed in December 2026 as an AI-assisted learning exercise. Exercise 1 covers iterative game development; Exercise 2 covers deployment using GitHub Pages.

## Play

[Launch the game](./index.html) on the deployed website, or download `index.html` and open it locally in a browser. HTML, CSS and JavaScript are contained in one file, with no external dependencies.

## Development history

Six development versions: one initial implementation and five subsequent revisions.

| Version | Changes |
|---|---|
| V1.0 | Initial game: green CRT graphics, scrolling terrain, enemies, fuel, scoring and three lives. |
| V1.1 | Added music and sound effects; revised bomb physics. |
| V1.2 | Removed excessive bomb drag, retained horizontal momentum and enhanced music. |
| V1.3 | Added reversible flight, backwards firing and revisiting missed targets. |
| V1.4 | Corrected the horizontal movement regression, added a dedicated reverse control and replaced the soundtrack. |
| V1.5 | Added simultaneous keyboard layouts and synthesised classical themes. |

## Prompt history

Condensed summary of the conversational prompts and feedback, not a verbatim transcript:

1. Create a playable retro arcade game inspired by Scramble, using green phosphor graphics, scrolling mountains, missiles, bombs, enemy spacecraft, fuel management and three lives. Deliver one self-contained HTML file.
2. Add 8-bit music and sound effects. Make bombs fall at an angle without overtaking the ship.
3. Correct excessive horizontal drag: bombs should inherit the ship's horizontal velocity and accelerate downwards. Make the music more dynamic.
4. Allow the ship to reverse, fire backwards and revisit missed enemies and fuel tanks.
5. Restore independent horizontal movement lost when reverse flight was introduced. Improve the music.
6. Add WASD controls while retaining arrow keys and provide alternative combat keys simultaneously.
7. Use recognisable public-domain classical compositions rather than the original generated soundtrack.
8. Implement the agreed final changes and conduct acceptance testing.

## Controls

| Function | Keys |
|---|---|
| Move up | W / Up arrow |
| Move down | S / Down arrow |
| Move left | A / Left arrow |
| Move right | D / Right arrow |
| Fire missiles | Space / J |
| Drop bombs | E / K / B |
| Reverse direction | Q / L / R |
| Pause / resume | Esc / P |
| Toggle music | M |
| Toggle sound effects | N |
| Start / restart | Enter |

## Soundtrack

Synthesised adaptations of public-domain classical themes using the Web Audio API, without external recordings:

- Title screen: Bach — Toccata and Fugue in D minor.
- Gameplay: Wagner — Ride of the Valkyries.
- Game over: Chopin — Funeral March.

The adaptations have not been independently checked against the original scores.

## Acceptance testing

V1.5 was manually playtested by the author, who reported that everything worked and the game was playable.

| Test | Result |
|---|---|
| Four-directional movement using both keyboard layouts | PASS |
| Reverse flight and backwards firing | PASS |
| Bomb trajectory in both flight directions | PASS |
| Revisiting missed fuel tanks | PASS |
| Music quality and sound effects | PASS |
| Fuel consumption and replenishment | PASS |
| Collision detection and three lives | PASS |
| Pause, game over and restart | PASS |

**8/8 acceptance checks passed.** Testing was manual and qualitative, not exhaustive automated software validation.

## Learning outcomes

- Generative AI can rapidly produce functional software from natural-language instructions.
- Initial outputs require evaluation and refinement.
- Specific human feedback improves subsequent outputs.
- New features can introduce regressions: reverse flight in V1.3 compromised horizontal movement, which was restored in V1.4.
- Human judgement and acceptance testing remain important for gameplay, physics, usability and audio quality.

## AI use declaration

OpenAI ChatGPT was used extensively to generate the software code, implement modifications, troubleshoot issues and assist with documentation. The author defined the concept, functional requirements, visual style and gameplay mechanics, conducted practical playtesting, identified deficiencies, provided corrective feedback and approved the final version. Acceptance criteria were developed with AI assistance.

The software code was generated and revised by AI under human direction. This README was also prepared with AI assistance. The author takes responsibility for the final submitted work and its evaluation.

## Project status

- Final release: V1.5
- Development versions: 6
- Revision cycles after initial development: 5
- Manual acceptance checks passed: 8/8
- External dependencies: None

## Acknowledgements

Inspired by the original 1981 arcade game *Scramble*, developed by Konami. This independent educational project is not affiliated with Konami or an official NCI software product.

# cart470
Git Repository for the course CART470-Capstone Prototyping for Concordia University


==============================================================================

# Maze Mosaic — CART 470 Capstone Prototype

Maze Mosaic is a large-crowd exhibition game concept developed by Team BEACH
for Concordia University's CART 470 Capstone Prototyping course, in
collaboration with client Jonathan Lessard. Visitors use their phones as
controllers while sharing a game displayed on a large projected screen.

The project was developed as a foundation for further work in the CART 415
Winter game studio.

## Project overview

The original brief called for a game that visitors could join quickly by
scanning a QR code, without creating an account or waiting in a lobby. It
needed to accommodate people joining and leaving throughout the exhibition,
work with both a single player and a crowd of roughly 20–30, and remain easy
to understand at a glance.

Team BEACH explored several concepts before selecting **Maze Mosaic** for
further development. Its central objective is to find square paint tiles
throughout a labyrinth and use them to fill a mosaic at its center.

The team designed and prototyped the game concept, shared-screen experience,
visual direction, and phone controller. The repository also documents the
team's research, decisions, weekly progress, and reflections.

## Team

Team BEACH:

- Bianca Gauthier
- Emma Beldick
- Alexandre Casanova-Frascarella
- Cheuk Ling Wong
- Hubert Sia

**Client:** Jonathan Lessard

## Phone controller prototype

The browser-based Pixel Controller provides a landscape-oriented interface
with:

- An analog joystick for movement
- A and B action buttons
- A randomly selected avatar and matching controller colors
- A hold-to-highlight interaction for identifying your avatar
- A background hold interaction intended to highlight other players
- A map with zoom and pan controls
- An in-app tutorial and disconnect confirmation

The controller's tutorial describes **A** as opening doors and **B** as placing
pine cone bombs. These are intended game actions, not actions performed by the
standalone controller page.

### Try it locally

Keep `index.html`, `style.css`, and `controller.js` together, then open
`index.html` in a modern browser. On a phone, rotate to landscape orientation.

No build step is required. The standalone page is a **local interface
prototype**: it does not send inputs to a game server. Player markers on its
map are placeholders, and confirming disconnect only changes the displayed
status. Integration points for sending movement, button presses, and the peek
state are marked with TODO comments in `controller.js`.

## Design process

The team began by investigating how to make a persistent, asynchronous
multiplayer experience approachable in an exhibition setting. Key questions
included how players identify their characters, understand the goal, receive
feedback, and leave without interrupting others.

Concepts explored during ideation included collective dot movement, territory
painting, tower building, an ecosystem, and cooperative puzzle solving. The
team later presented three shortlisted directions—Tower Game, Soccer Game,
and Maze Mosaic—to Jonathan Lessard. Following client feedback, the team
selected and refined Maze Mosaic.

Weekly journals in this repository document that progression, including
controller designs, presentations, visual references, and the final
documentation phase.

## Exhibition reflection

The team's final reflection reports that the exhibition attracted many
players and received positive feedback on its gameplay, technical work, and
visual artwork. It also identifies improvements for future iterations:
consider more accessible controller layouts, including inverted controls, and
make the tutorial more visible because visitors may overlook the `?` button.

## Project resources

- [Phone controller repository](https://github.com/HubertSia/controller_unity)
- [Controller Figma prototype](https://www.figma.com/design/OBTyB4e1kwqnBKJAUMB0YF/CART470-Controller-Prototype?node-id=1-3&t=5DcvncTtsZjmeXEh-1)
- [Game visual reference](https://www.figma.com/design/pv2OrKGXdlFEZEOUXlOwH4/Untitled?node-id=0-1&t=193IUh9R1YnIfFUb-1)
- [Controller development documentation](https://docs.google.com/document/d/1hcMARY5cFdo2zS4pUX4tfr3l3VwcYrSktbRDWkATm1g/edit?usp=sharing)

## Repository contents

- `Journal_Week2.md`–`Journal_Week12.md` — Weekly project notes and progress
- `Final_Toughts.md` — Post-exhibition reflection
- `index.html`, `style.css`, `controller.js` — Standalone phone controller
  prototype, if included in this repository
- `Controller.txt` — Controller feature notes, if included
- `link_to_figma.md` — Controller design link, if included
- `QR-Code_Controller.png` — Controller QR code image, if included

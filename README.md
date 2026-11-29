# Apartment layout

A 3D walkthrough and top-down room planner for the apartment, built as a single self-contained web page with Three.js.

## Open it

Open `index.html` in any modern browser. Everything is in that one file; it only needs an internet connection to load Three.js from a CDN.

## Controls

**Walk view**
- **WASD** or **arrow keys** to walk (left/right arrows turn)
- **Trackpad scroll** to look up and down
- **Shift** to walk faster
- **E**, or click a door, to open or close it
- On a phone or tablet: swipe to look around, **double-tap** to step forward, tap a door to open it (furniture can't be moved by touch, so you won't knock things around)

**Top bar**
- **Start over**: jump back to the front door in daytime, with curtains open, the table round and the planned colours (furniture you've moved stays put, and anything from the standard layout that has gone missing is put back)
- **Walk / Plan**: switch between the walkthrough and the top-down floor plan
- **Furniture**: open the furniture catalog to add pieces
- **Curtains** (**C**): open or close every curtain in the house
- **Night** (**N**): switch to evening, with the daylight off and the lamps and candles on
- **Table leaf** (**L**): open the dining table from a 54″ round to 54″ × 72″ with six chairs
- **Planned colours / Current colours**: flip the walls between today's paint (red dining room, purple bedroom 1) and the planned colours
- **Render photos**: save rendered views of the rooms

**Plan view on a phone:** pinch to zoom, drag with one finger to move around.

**Moving furniture (living and dining rooms)**
- Drag pieces in plan view, or select one and use **Move with keys (G)**
- The selected-item panel has rotate, duplicate, delete, colour and exact-position controls

Your furniture layout is saved in your browser, so it's still there next time you open the page.

## Rooms

Living room, dining room, kitchen, laundry, bathroom, hall, bedroom 1 and bedroom 2 (with walk-in closet), sized from measurements of the real apartment.

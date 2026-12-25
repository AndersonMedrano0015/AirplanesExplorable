# ✈️ How Do Airplanes Fly?
 
An explorable about the four forces of flight: **lift, weight, thrust and drag**. Move the sliders and see what the airplane does.
 
**Live demo:** [_add your Netlify link here_](https://airplanes-explorable.netlify.app/)
 
## Features
 
- **Flight simulation:** sliders for thrust, weight, drag and lift, with the current velocity in km/h
- **Intensity colors:** red (high), orange (medium), yellow (low), blue (none) for thrust, drag and lift
- **Flight timeline:** flashcards that flip when you tap them
- **More to explore:** links to NASA simulations
 
## How the simulation works
 
| What | Equation |
|---|---|
| Horizontal motion (Newton's second law) | a = (T − D) / m |
| Mass from weight | m = W / g |
| Drag and lift | grow with v² |
 
- If **thrust > drag**, the plane speeds up. If drag > thrust, it slows down.
- If **lift > weight**, the plane climbs. If weight > lift, it descends.
- When both pairs are balanced, it cruises at constant velocity and altitude.
 
It starts at 800 km/h with T = D = 40 kN and L = W = 700 kN.
 
### Simplifications
 
This is a learning model, not a real flight simulator. Time runs 8× faster, the climb angle is only visual, and stall and angle of attack are not included. The values are illustrative.
 
## Built with
 
HTML, CSS and JavaScript (Canvas). No libraries, no installation.
 
## Run it
 
Download the project and open `index.html` in your browser.
 
## Use of AI
 
The idea, sketches and page structure are mine (Anderson). Claude (AI) wrote the simulation, timeline and styling code, helped with some of the text, and drafted this README.
 

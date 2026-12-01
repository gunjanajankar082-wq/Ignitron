# Bengaluru: City Life — Build a Better Bengaluru

## Team IGNITRON
- Prajwal MS — Team Leader
- Manoj S
- Sonakshi
- Gunjan

Hackathon: OUTLIER — Play for a Purpose. Proposed category: Open Innovation (confirm official selection).

## Overview
A fictional Bengaluru-inspired 3D open-world life and SDG simulator. Players begin with ₹500 and a rented room, explore the city, interact with residents, earn simulated wages and complete civic missions. Intended audience: students and citizens.

## Play
After enabling GitHub Pages from the main branch/root, use the repository's Pages URL. Alternatively run `python -m http.server 8000` in this folder and open http://localhost:8000. Internet access and a WebGL-capable browser are required.

## Controls
WASD or arrows: move; mouse: look; E: interact/enter/exit; Shift: run; Esc: release mouse. Touch movement and USE buttons are available on coarse-pointer devices. The on-screen jump instruction is not implemented.

## Missions
| Mission | SDG | Simulated reward |
|---|---|---|
| Clear blocked drain | 6 | ₹250 |
| Report dangerous pothole | 11 | ₹300 |
| Waste segregation drive | 12 | ₹280 |
| Community health camp | 3 | ₹350 |
| Safer school crossing | 4 | ₹320 |

## Technology
HTML5, CSS, JavaScript ES modules, Three.js 0.160.0 (loaded from jsDelivr), WebGL and Canvas minimap. Three.js is MIT licensed: https://github.com/mrdoob/three.js/blob/dev/LICENSE. City objects are procedurally generated in the supplied code. Confirm any additional contributor/tool credits before submission.

## Limitations
Missions complete via an acceptance dialog rather than detailed task simulation. Earnings and impact are fictional; no real-world impact is measured. No persistent accounts or progress storage. Some vehicle prompts conflict with implemented driving; interior movement and collision require further testing. The supplied game has not been browser-tested as part of this submission packaging.

## Presentation
[Five-slide presentation](IGNITRON_Presentation.pptx)

## Demo video
Record and add a public viewing link before submission.

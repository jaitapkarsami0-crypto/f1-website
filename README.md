# Formula 1 brake cooling

My mechanical engineering dissertation at Anglia Ruskin University compared an unducted, ventilated carbon–carbon disc with two brake ducts. The question was whether changing where the air arrives can improve cooling even when less air reaches the disc.

[Full engineering portfolio](https://mosami10.github.io/) · [Interactive brake rig](https://mosami10.github.io/v2/)

## What the simulation showed

| Duct geometry | Simulated equilibrium disc temperature |
| --- | ---: |
| Three-outlet dome | 516.5 K |
| Single-outlet scoop | 407.6 K |

The scoop ran about **109 K cooler with 39% less mass flow**. I used a 278 mm disc with 24 radial vanes, an inlet speed of 20 m/s and a rotational speed of 1,500 rpm. I compared heat transfer in ANSYS Fluent and used conjugate heat transfer to resolve the solid temperature. These are steady numerical results. They do not predict an entire braking lap.

[View the supporting case study data and figures](https://github.com/mosami10/mosami10.github.io/blob/main/v2-src/src/data.js)

## About this repository

This is the original presentation prototype. The results panels and example contact address in the prototype are placeholders. For the completed case study, use the portfolio links above.

Open `index.html` in a browser to view the original. The page uses `style.css` and `script.js` with no build step.

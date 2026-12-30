# Intelligent Blind Stick: the glove

**A glove that lets a blind person feel how close an obstacle is, and on which side.**

It belongs to the Intelligent Blind Stick, our graduation project: a cane that notices obstacles and people, and a glove that turns the warning into vibration. We built it as a team of four at Wrocław University of Science and Technology in the summer semester of 2021/2022, together with the software company Comarch.

<img src="docs/glove.svg" width="100%" alt="Three motors on the glove. Thumb: left. Index finger: front. Little finger: right.">

## Why a glove

Traffic, voices and other sounds already fill a blind person's ears. So the glove uses touch: three small motors sit on the thumb, the index finger and the little finger, and the rhythm shows the distance.

<img src="docs/vibration.svg" width="100%" alt="The closer the obstacle, the stronger the vibration. Over 60: off. Up to 60: low. Up to 30: medium. Up to 20: constant.">

This repo holds the glove's code. It runs on an M5Stack Atom Lite, an ESP32 board of only 24 × 24 mm. This version drives one motor from the front distance; the left and right distances are read but not used yet.

## How it works

```mermaid
flowchart LR
  O([Obstacle]) -.-> A
  A["Cane<br/>3 proximity sensors, camera,<br/>Raspberry Pi"] -- "distances over WiFi" --> B["Glove<br/>M5Stack Atom Lite"]
  B --> C["Vibration"]
  B --> D["Status light"]
```

1. The glove joins the same WiFi network as the cane.
2. It keeps asking the cane for the distances to the front, left and right.
3. It picks a vibration level from the front distance.

The light on the board shows the connection: **red** means no WiFi, **green** means connected.

## What the glove and the cane say to each other

The cane runs a small web server on the Raspberry Pi. The glove calls three addresses on it:

| Address | When | Purpose |
| --- | --- | --- |
| `/sayConnectedGlove` | once, after joining WiFi | tells the cane that the glove is ready; the cane says "Connected glove" out loud |
| `/getDistances` | every second or two | returns the distances as JSON: `f` front, `l` left, `r` right |
| `/sayHello` | when the button is pressed | sends a signal to the cane |

## Built with

- **Board:** M5Stack Atom Lite (ESP32)
- **Language:** C++ with Arduino
- **Libraries:** M5Atom, Arduino_JSON, and the ESP32 WiFi, HTTPClient and Ticker libraries

The code is in one file, [`atomProgram`](atomProgram).

## Award

The project received an award in the vote of company representatives at the university's 2022 Team Projects Conference, where students presented more than 20 projects.

## In the news

- [Comarch on LinkedIn](https://www.linkedin.com/posts/comarch_comarch-comarchpoland-projects-activity-6948562270197063680-UBzy) (in English): describes the cane and says the blind person who tested it found it innovative and very helpful.
- [The university's story in 2022](https://pwr.edu.pl/uczelnia/aktualnosci/poznaj-najlepsze-projekty-zespolowe-studentow-w4-i-w12-12526.html) (in Polish): the team, the award, a word from Comarch and photos of the glove and the cane.
- [The university in 2023](https://pwr.edu.pl/uczelnia/aktualnosci/studenckie-projekty-dla-przemyslu-12953.html) (in Polish): names the cane among the best projects of the previous year.
- [The university in 2026](https://pwr.edu.pl/uczelnia/aktualnosci/inzynieria-jutra-w-rekach-studentow-14194.html) (in Polish): gives the cane, with its GPS, camera and vibrating glove, as an example from past years.
- [MIR, a foundation for blind people](https://mir.org.pl/2022/06/29/inteligentna-laska-dla-niewidomych-czy-kamera-do-wykrywania-upadkow-takie-ciekawe-projekty-realizuja-studenci-politechniki-wroclawskiej/) (in Polish): the university's press release.

The project began as a topic Comarch proposed, listed among the [2022 topics from companies](https://kpz.pwr.edu.pl/tematy-od-firm-2022/).

## Design

I drew the first design of the cane in April 2022: a soft grip that vibrates, a keypad for the menu, a speaker, and a body that extends at the push of a button, like an umbrella. The prototype we tested was simpler, and the vibration moved from the handle to the glove.

<img src="docs/design-sketch.png" width="520" alt="Hand-drawn sketches of the cane handle from the front and back, its end with the charging port, and the extended cane.">

## Presentation, poster and brochure

[![Four slides from the presentation](docs/slides.png)](docs/project/presentation.pdf)

- **Presentation:** [PDF](docs/project/presentation.pdf) or [PowerPoint](docs/project/presentation.pptx).
- **Poster:** [PDF](docs/project/poster.pdf)
- **Brochure:** [PDF](docs/project/brochure.pdf)

<a href="docs/project/poster.pdf"><img src="docs/poster.png" width="380" alt="Project poster with a superhero holding a smart cane"></a>

I drew the superhero for the poster, the brochure and the slides.

## What Mr. Marek said

<img src="docs/feedback.svg" width="100%" alt="Illustration of Mr. Marek using the cane and the glove, with his quote: You have built a device I dreamed of.">

Mr. Marek is blind and a former Computer Science student at Wrocław University of Science and Technology. He tried the cane and the glove, and told us two more things:

- It should be called an "intelligent assistant", because it is much more than a blind stick.
- Recognizing doors would be even more useful than recognizing faces.

## The rest of the project

- **GPS:** the prototype also had a working GPS. Its code is not in this repository.
- **Face detection:** the cane's camera notices people in the way. Its Python code is in [juliettechesneau/intelligent_blindstick](https://github.com/juliettechesneau/intelligent_blindstick).
- **Testing:** a blindfolded teammate walked around the Comarch building with the prototype and could tell where the obstacles were and how close.
- **Way of working:** Scrum, with weekly sprints planned in Taiga.

## Team

Helin Duygu Uçar, Ankit Yadav, Juliette Chesneau-Snella and Pedro Díaz Padilla. Supervised by Jakub Klikowski, in collaboration with Comarch.

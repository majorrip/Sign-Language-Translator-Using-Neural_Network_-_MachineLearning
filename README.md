# Sign Language Translator (Browser ML)

![JavaScript](https://img.shields.io/badge/JavaScript-ES2017-f7df1e.svg)
![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-MobileNet%20%2B%20KNN-ff6f00.svg)
![ml5.js](https://img.shields.io/badge/ml5.js-0.3.1-purple.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

A web app that runs entirely in the browser. It recognises hand signs from a webcam with **transfer learning on MobileNet**, and translates typed English phrases into **Indian Sign Language (ISL)** GIFs. No server or GPU is needed, and nothing leaves the user's machine.

> **Credit:** This is my **CSE 499 capstone** adaptation of the open-source
> Sign Language Translator by **Abhishek Gupta, Ansh Chhadva, Gladina Raymond and
> Abdul Azim Rajmohamed** (Fr. Conceicao Institute of Technology, 2020–21), released under the
> MIT License (see [LICENSE](LICENSE) and the in-app *About* page). The core models and UI are theirs.

![Demo](docs/Videos/SLT-Practice-GIF.gif)

## Features

| Page | What it does | How |
|------|--------------|-----|
| **Home** (`index.html`) | Type a phrase or click a common one to see the ISL sign; finger-spell any word letter by letter | Keyword lookup into a GIF library (`static/ISL_Gifs`, `static/letters`) |
| **Practice** (`templates/Model.html`) | Sign in front of the webcam and get live predictions for 21 supported signs (A–Y letters, *Hello*, *Good*, *Bad*, *I love you*…) | ml5.js `featureExtractor('MobileNet')` with a pre-trained classification head (`model.json` + `model.weights.bin`) |
| **Train** (`templates/Training.html`) | Create your own sign classes, capture examples from the webcam, and train a classifier in seconds | TensorFlow.js MobileNet embeddings + `knn-classifier`; the trained model can be downloaded |

## How the recognition works

1. **Feature extraction:** each webcam frame is passed through MobileNet (pre-trained on ImageNet) and its penultimate-layer activations serve as an image embedding.
2. **Few-shot classification:** a lightweight head learns from a handful of examples per sign. Practice mode uses a small trained neural head; Train mode uses k-nearest neighbours over the embeddings.
3. **Inference:** predictions and confidence update live, all client-side in WebGL.

## Run locally

The webcam needs a secure context, so serve the folder over `localhost` rather than opening the file directly:

```bash
git clone https://github.com/majorrip/sign-language-translator.git
cd sign-language-translator
python -m http.server 8000
# open http://localhost:8000
```

## Project structure

```text
.
├── index.html               # Home: text → ISL GIF translator
├── templates/
│   ├── Model.html           # Practice: live webcam recognition
│   ├── Training.html        # Train your own signs (MobileNet + KNN)
│   ├── About.html           # Original project team
│   ├── js/                  # tutorial.js, train.js, main.js
│   ├── model.json           # Pre-trained classifier head
│   └── model.weights.bin
├── static/
│   ├── ISL_Gifs/            # Phrase GIFs
│   ├── letters/             # A–Z finger-spelling GIFs
│   └── js/sketch.js         # ml5.js practice-mode logic
├── docs/                    # Images and demo GIFs used by the site
└── temp/                    # Earlier experiments (Python speech-to-sign prototype)
```

## Known limitations

* Only 31 of the 86 phrase GIFs are included, so some quick-phrase buttons on the home page show no animation. Letter finger-spelling works for every word.
* Recognition is per-frame image classification, so dynamic, multi-frame signs are out of scope.
* Accuracy depends heavily on lighting, background and how similar your hand is to the training examples.

## License

MIT, © 2020 Abhishek Gupta and contributors. See [LICENSE](LICENSE).

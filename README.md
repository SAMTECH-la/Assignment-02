# TuteDude Assignment-02 · CSS Learning

[View the deployed page on GitHub Pages](https://samtech-la.github.io/Assignment-02/)

This assignment recreates the supplied Sippline landing page in HTML and CSS. The layout pairs an orange gradient with a photograph cropped from the assignment reference.

## How the clipping works

In `style.css`, `.hero-art` uses `clip-path: polygon(...)` to create the white angular frame. A second polygon clips the photograph inside it. Percentage coordinates keep the edges aligned when the illustration scales. On narrow screens, the navigation wraps and the photograph moves below the text.

## Run locally

Open `index.html` in a browser. The image and Montserrat font are bundled with the project. The font license is in `assets/Montserrat-OFL.txt`.

The shopping buttons open an Amazon India product search. This page is a visual coursework exercise.

# Real 3D Digital Organism

Interactive browser-based generative artwork built as a real-time 3D digital organism made from points, lines, mesh ribbons, procedural fibers, and animated particle structures.

## Play the app

👉 **[Open Real 3D Digital Organism](https://De-Dur.github.io/3D-digital-organism/)**

Replace this link with your final GitHub Pages link after publishing.

## What this project does

Real 3D Digital Organism creates a living synthetic creature directly in the browser.  
The artwork is generated as a real 3D point-and-line structure with a segmented body, moving fibers, head protrusions, side fins, tail fibers, and procedural underwater motion.

The app allows the organism to be shaped, rotated, scaled, exported, and animated in real time.  
It works as a small browser-based generative art tool for creating digital bio-structures with a Houdini-like procedural feeling, but directly inside an HTML file.

## Why this project is useful

This project is useful as:

- a browser-based 3D generative artwork
- a mobile-friendly interactive visual app
- a procedural organism simulator
- a creative coding prototype
- a digital sketching tool for bio-inspired forms
- a lightweight alternative to previewing procedural structures in 3D software
- a visual experiment for social media, exhibitions, or portfolio documentation

Instead of producing one fixed image, the app keeps the organism alive through real-time movement, randomization, direct camera interaction, color changes, and export options.

## Features

- real-time 3D digital organism simulation
- WebGL / Three.js-based rendering
- dotted body articles forming the central 3D structure
- side protrusion fibers inspired by underwater organisms
- head fibers / whisker-like protrusions
- adjustable tail fibers
- hybrid, dots, and fine display modes
- transparent bottom control panel
- two-column parameter menu
- phone-friendly interface
- mouse and touch 3D navigation
- soft procedural movement
- adjustable digital grid look
- adjustable body scale up to 300
- adjustable X / Y composition position
- adjustable tilt
- adjustable head and tail position
- adjustable head fiber amount and length
- adjustable side fiber amount and length
- adjustable tail fiber length
- **Randomize** button for quick variations
- **Color** button for cycling organism colors
- **Export PNG** button for still-image capture
- **Export .MP4** button for a 15-second animation sequence
- **Export .GLB** button for 3D export
- **Export .OBJ** button for Houdini-friendly geometry export
- single-file browser app

## Controls

Use the bottom transparent control panel to reshape and export the organism.

Main actions:

- **Export .MP4** — records a 15-second animation sequence
- **Export PNG** — saves the current frame as a still image
- **Export .OBJ** — exports Houdini-friendly geometry
- **Export .GLB** — exports the 3D point/line organism
- **Randomize** — creates a new organism variation
- **Color** — cycles through available organism colors

Display modes:

- **Hybrid** — combines dots and connecting lines
- **Dots** — shows the organism as a pure point structure
- **Fine** — creates a lighter and more delicate digital structure

Important sliders:

- **Digital Grid** — controls how strongly the geometry snaps to a digital grid
- **Tilt** — rotates the organism
- **Scale** — changes the size of the whole organism, up to 300
- **Center X / Center Y** — moves the composition on screen
- **Head Position** — shifts where head protrusions grow from
- **Tail Position** — shifts where tail fibers grow from
- **3D Depth** — increases or decreases spatial depth
- **3D Orbit** — controls automatic orbit intensity
- **Body Articles** — changes the number of segmented body sections
- **Dots Per Article** — changes density across the body
- **Fiber Amount** — controls general fiber density
- **Fiber Dots** — changes the detail along each fiber path
- **Head Fibers Amount** — controls how many head protrusions are generated
- **Head Fibers Length** — controls how long the head protrusions become
- **Tail Fibers Length** — controls how long the tail fibers become
- **Side Fibers Amount** — controls how many side protrusions grow from the body
- **Side Fibers Length** — controls how far side fibers extend outward
- **Body Thickness** — changes the width of the central body
- **Fin Spread** — controls how far the fins and fibers spread
- **Asymmetry** — makes the organism more irregular and organic
- **Movement** — changes animation speed
- **Curl** — controls curvature and wave motion
- **Dot Size** — changes the visible size of particles
- **Brightness** — controls particle brightness
- **Contrast** — increases or softens contrast

## Mouse and touch navigation

### Desktop / PC

- **Left click + hold + drag** — orbit the organism in 3D
- **Mouse wheel scroll** — zoom in and out
- **Middle mouse button + hold + drag** — move the organism left, right, up, or down

### Phone / touch screen

- **One finger drag** — orbit the organism
- **Two fingers pinch close / apart** — scale the organism

## Exporting images, video, and geometry

### Export PNG

Click **Export PNG** to save the current view as a still image.

This is useful for:

- still artworks
- Instagram posts
- presentation images
- thumbnails
- visual documentation

### Export .MP4

Click **Export .MP4** to record a 15-second animation sequence.

The app records the 3D WebGL view through a hidden 2D recording canvas to improve phone compatibility.  
If MP4 is not supported by the browser, the app may export WEBM instead.

For best results:

- use Chrome, Edge, or Safari
- keep the browser tab active during recording
- wait until the download starts
- reduce density if the phone becomes slow

### Export .GLB

Click **Export .GLB** to save the organism as a 3D file.

The GLB export is best for preserving the visible point/line organism structure in apps that support GLB.

### Export .OBJ

Click **Export .OBJ** to save Houdini-friendly geometry.

The OBJ export converts the organism into geometry that Houdini can read more reliably:

- dots become tiny triangular mesh particles
- fibers and connecting lines become thin mesh ribbons
- the result can be loaded through a Houdini File SOP

This export is useful when GLB is not available in your Houdini setup.

## Mobile use

The app is designed for phone screens.

The bottom menu stays transparent so the organism remains visible behind the controls.  
The parameters are arranged in two columns to make the menu shorter and easier to use on mobile.

If performance becomes slow on a phone:

- reduce **Fiber Amount**
- reduce **Fiber Dots**
- reduce **Side Fibers Amount**
- reduce **Head Fibers Amount**
- reduce **Dots Per Article**
- reduce **Scale**
- switch to **Fine** or **Dots** mode

## Files

- `index.html` — main interactive app file
- `README.md` — project description and usage guide
- `LICENSE` — license file

## Browser support

For the best experience, use a modern browser such as Chrome, Edge, Safari, or Firefox.

PNG export works in most modern browsers.  
Video export depends on browser support for canvas recording and video encoding.  
GLB and OBJ export depend on browser memory and device performance.

If MP4 export does not work, the app may save a WEBM file instead.

## Houdini workflow note

For Houdini Apprentice, use **Export .OBJ** when GLB import is not available.

Suggested workflow:

1. Open the app in a browser.
2. Adjust the organism with sliders and mouse/touch orbit.
3. Click **Export .OBJ**.
4. In Houdini, create a **File SOP**.
5. Load the exported `.obj` file.
6. Use Houdini tools such as PolyWire, Sweep, Attribute Wrangle, Copy to Points, or material shaders to continue developing the form.

## Creative concept

The artwork explores a hybrid between:

- underwater life
- procedural geometry
- digital biology
- synthetic creatures
- point-cloud sculpture
- computational drawing
- generative motion
- Houdini-inspired parametric systems

The organism is not modeled as a traditional static creature.  
It is constructed from animated 3D points, fibers, line structures, mesh export conversions, and procedural movement, giving it a semi-organic and semi-digital presence.

## Maintainer

Created and maintained by **Denisa Durica**.

## Contributing

This repository is primarily an art and interaction design project.  
If you adapt or extend it, please keep the original artistic credit attached.

## License

This project is licensed under the MIT License.

## Attribution

Created by **Denisa Durica**.  
Please keep credit when sharing, remixing, or adapting this project.

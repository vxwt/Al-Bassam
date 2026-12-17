# AL-BASSAM CHEMVERSE

**Discover. Combine. Understand.**

An interactive 3D chemistry universe in a single web page. Explore all 118 elements, look inside atoms, build molecules and watch atoms rearrange in real chemical reactions.

Made by **Ali ALSAWAD**.

## Features

- **Periodic Table** — all 118 elements, with search by name, symbol or atomic number, category filters, property heat maps (electronegativity, mass, density, melting point, state, discovery year) and a full profile for every element, including a real photograph where one exists.
- **Atom Explorer** — four 3D views of every atom:
  - **Atomic structure**: protons and neutrons in the nucleus, with electron shells and counts.
  - **Bohr model**: clearly marked as a simplified model.
  - **Electron cloud**: probability density you can cut open, with a radial distribution chart.
  - **Orbitals**: s, p, d and f orbital surfaces, coloured by phase.
- **Molecular Lab** — ten featured molecules (water, carbon dioxide, methane, ammonia, oxygen, nitrogen, hydrogen peroxide, ethanol, glucose and a sodium chloride ion lattice). A free 3D builder adds bond-rule checks, VSEPR shapes, bond types, polarity and recognition of about 65 named molecules.
- **Reaction Simulator** — 12 verified, automatically balanced reactions with an atom-conservation tally, a mass check and an animation of bonds breaking and forming. Includes a reactant mixer that never invents products, and a free equation balancer.
- **Learning Centre** — 10 topics (atomic structure, the periodic table, bonding, molecular geometry, reactions, acids and bases, states of matter, solutions, organic chemistry, equations). Each has a live demonstration and a knowledge check.
- **Challenges** — nine question types, three difficulty levels, XP, streaks and achievements.

## Running it

Open `index.html` in a modern browser, or visit the GitHub Pages site for this repository.

- **Internet connection:** needed for the 3D library ([Three.js](https://threejs.org/) 0.160, loaded from jsDelivr) and the fonts (Manrope and Unbounded, from Google Fonts). Without it, everything except the 3D views still works.
- **WebGL:** the 3D views need a browser and device with WebGL. Graphics quality adapts automatically and can be set to Low, Medium or High at the bottom of the home page.
- **Element photos:** loaded live from each element's Wikipedia article (images hosted on Wikimedia Commons), with the photographer and licence shown under each photo. Elements of which no visible amount has ever been made have no photo.
- **Saved progress:** challenge progress is stored only in your own browser (localStorage).

## How it is built

Everything — HTML, CSS and JavaScript — is in the one `index.html` file, so there is no build step. The 3D code loads on demand, which means the rest of the site keeps working if the 3D library cannot load.

## Scientific notes

- **Atomic weights:** follow IUPAC's abridged standard atomic weights.
- **Physical properties:** commonly cited reference values. Small differences between sources are normal. Values that are unknown or only predicted are labelled as such.
- **Orbitals:** hydrogen-like orbitals with Slater effective nuclear charges — a good approximation, not an exact many-electron calculation.
- **Molecular shapes:** from VSEPR and typical bond lengths. Stereochemistry (the left- or right-handedness of molecules) is not modelled.
- **Reaction animations:** show which atoms end up where. They do not show the real reaction mechanism or timescale.
- **Home page:** the glow, rings and stars are artistic.

## Credits

Made by Ali ALSAWAD.
Element photographs come from [Wikimedia Commons](https://commons.wikimedia.org/) and are credited to their photographers under their own licences (shown with each photo).
Uses [Three.js](https://threejs.org/) (MIT licence) and the Manrope and Unbounded typefaces (SIL Open Font License).

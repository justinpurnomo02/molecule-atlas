# The Molecule Atlas

An illustrated encyclopedia of the molecules that shape human experience.

## File structure

```
molecule-atlas/
├── index.html                    ← Homepage
├── catalog.html                  ← Browse all entries
├── about.html                    ← About the project
├── caffeine.html                 ← Entry 001
├── ibuprofen.html                ← Entry 002
├── assets/
│   ├── css/
│   │   └── style.css             ← All shared styles
│   └── illustrations/            ← Drop sister's illustrations here
│       ├── caffeine-hero.png     ← Entry 001 illustration (placeholder)
│       └── ibuprofen-hero.png    ← Entry 002 illustration (placeholder)
└── README.md
```

## Adding a new molecule entry

1. Duplicate `caffeine.html` and rename it (e.g. `dopamine.html`)
2. Update the content — title, formula, lede, mechanism steps, facts, papers, ADMET
3. Generate the RDKit SVG by running: `python3 generate_svg.py dopamine "SMILES_STRING_HERE"`
4. Paste the SVG output into the `mol-sidebar` div in your new file
5. Add a card for it in `catalog.html` and `index.html`
6. Push to GitHub — the site updates automatically

## Adding your sister's illustrations

When an illustration is ready, save it as a PNG or SVG and drop it into `assets/illustrations/`.
Then in the entry HTML, replace the `ill-placeholder` div with:

```html
<img class="ill-image" src="assets/illustrations/caffeine-hero.png" alt="The impostor at the gate">
```

## Deploying to Netlify

1. Push this folder to a GitHub repository
2. Go to netlify.com → "Add new site" → "Import from Git"
3. Select your repository
4. Build command: leave blank (static site, no build needed)
5. Publish directory: leave blank (or set to `/`)
6. Click Deploy

Every time you push a change to GitHub, Netlify rebuilds automatically.

## Generating molecule SVGs with RDKit

Install RDKit: `pip install rdkit`

Then run:
```python
from rdkit import Chem
from rdkit.Chem import AllChem
from rdkit.Chem.Draw import rdMolDraw2D
import re

smiles = "YOUR_SMILES_HERE"
mol = Chem.MolFromSmiles(smiles)
AllChem.Compute2DCoords(mol)

drawer = rdMolDraw2D.MolDraw2DSVG(380, 320)
opts = drawer.drawOptions()
opts.bondLineWidth = 2.2
opts.clearBackground = False
opts.padding = 0.12
opts.updateAtomPalette({
    7: (0.102, 0.314, 0.784),  # N = blue
    8: (0.784, 0.102, 0.102),  # O = red
    6: (0.08, 0.08, 0.08),     # C = near black
})
drawer.DrawMolecule(mol)
drawer.FinishDrawing()
svg = drawer.GetDrawingText()
svg = svg.replace("width='380px' height='320px'", "width='100%' height='auto'")
print(svg)
```

Paste the output directly into the `mol-sidebar` div in your HTML file.

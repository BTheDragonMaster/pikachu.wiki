PIKAChU has 6 main drawing functions:

```
draw_smiles(smiles, options=None)
draw_structure(structure, options=None)

svg_from_smiles(smiles, svg_out, options=None)
svg_from_structure(structure, svg_out, options=None)

png_from_smiles(smiles, png_out, options=None)
png_from_structure(structure, png_out, options=None)
```

All these drawing functions have an optional 'options' parameter. When this parameter is set to None, PIKAChU's default drawing settings will be used. Alternatively, these can be fully customised by generating an Options object from scratch and giving it as input to the drawing function. For instance, bond thickness can be customised:

```
from pikachu.general import draw_smiles

draw_smiles(r"CN1C=NC2=C1C(=O)N(C(=O)N2C)C")

```
[[https://github.com/BTheDragonMaster/pikachu/blob/main/example_images/default_bonds.png|alt="default_bonds"]]
```
from pikachu.drawing.drawing import Options
options = Options()
options.bond_thickness = 1 # Default value is 2
draw_smiles(r"CN1C=NC2=C1C(=O)N(C(=O)N2C)C", options=options)
```

[[https://github.com/BTheDragonMaster/pikachu/blob/main/example_images/thin_bonds.png|alt="thin_bonds"]]


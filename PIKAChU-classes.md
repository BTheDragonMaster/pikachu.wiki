# class Structure

# class Atom

Instances of class Atom contain a number of features uniquely describing an atom and its position in a structure.

```
from pikachu.general import read_smiles
from pprint import pprint

smiles = 'c1cccc(O)c1'
structure = read_smiles(smiles)

pprint(structure.atoms)
-----------------------
{0: C_0,
 1: C_1,
 2: C_2,
 3: C_3,
 4: C_4,
 5: O_5,
 6: C_6,
 7: H_7,
 8: H_8,
 9: H_9,
 10: H_10,
 11: H_11,
 12: H_12}
```

The easiest way to access an atom is to look it up by atom number in the atoms dictionary.

```
atom = structure.atoms[5]

print("Atom type:", atom.type)
print("Atom number:", atom.nr)
print("Hybridisation:", atom.hybridisation)
-------------------------------------------
Atom type: O
Atom number: 5
Hybridisation: sp3


atom = structure.atoms[4]

print("Atom type:", atom.type)
print("Atom number:", atom.nr)
print("Hybridisation:", atom.hybridisation)
-------------------------------------------
Atom type: C
Atom number: 4
Hybridisation: sp2

```

### Attributes

### Methods

## class AtomProperties

### Attributes

### Methods

## class AtomDrawProperties

### Attributes

###Methods

# class Bond

# class Shell

# class Orbital

# class Electron

# class LonePair




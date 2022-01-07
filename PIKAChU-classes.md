# class Structure

Instances of class Structure contain four primary attributes:

```
from pprint import pprint

from pikachu.general import read_smiles
smiles = 'c1ccccc1'

structure = read_smiles(smiles)

```

The first is the graph, which describes atom connectivity, and is a dictionary with atom objects as keys and lists of atom objects as values.

```
pprint(structure.graph)
-----------------------
{C_0: [C_1, C_5, H_6],
 C_1: [C_0, C_2, H_7],
 C_2: [C_1, C_3, H_8],
 C_3: [C_2, C_4, H_9],
 C_4: [C_3, C_5, H_10],
 C_5: [C_0, C_4, H_11],
 H_6: [C_0],
 H_7: [C_1],
 H_8: [C_2],
 H_9: [C_3],
 H_10: [C_4],
 H_11: [C_5]}
```

As you can see, each atom is labelled with its type (e.g.: C) and its number (e.g.: 0). No two atoms in a graph may have the same atom number, as the atom number is the atom's hash which uniquely identifies an atom. Also note that implicit hydrogens are automatically generated.

The second attribute is 'atoms': a dictionary with atom numbers as keys and atom objects as values.

```
pprint(structure.atoms)
-----------------------
{0: C_0,
 1: C_1,
 2: C_2,
 3: C_3,
 4: C_4,
 5: C_5,
 6: H_6,
 7: H_7,
 8: H_8,
 9: H_9,
 10: H_10,
 11: H_11}
```

The third attribute is 'bonds': a dictionary with bond numbers as keys and bond objects as values. 

```
pprint(structure.bonds)
-----------------------
{0: aromatic_0:C_0_C_1,
 1: aromatic_1:C_1_C_2,
 2: aromatic_2:C_2_C_3,
 3: aromatic_3:C_3_C_4,
 4: aromatic_4:C_4_C_5,
 5: aromatic_5:C_0_C_5,
 6: single_6:C_0_H_6,
 7: single_7:C_1_H_7,
 8: single_8:C_2_H_8,
 9: single_9:C_3_H_9,
 10: single_10:C_4_H_10,
 11: single_11:C_5_H_11}
```

Similarly to atoms, each bond within a structure has a unique bond number and a type (aromatic, single, double, triple or quadruple). It also contains information on its atom neighbours (e.g. C_0 and C_1).

The fourth and last primary attribute is bond_lookup: a dictionary of dictionaries, with atom objects pointing to atom objects pointing to a bond object.

```
pprint(structure.bond_lookup)
-----------------------------
{C_0: {C_1: aromatic_0:C_0_C_1, C_5: aromatic_5:C_0_C_5, H_6: single_6:C_0_H_6},
 C_1: {C_0: aromatic_0:C_0_C_1, C_2: aromatic_1:C_1_C_2, H_7: single_7:C_1_H_7},
 C_2: {C_1: aromatic_1:C_1_C_2, C_3: aromatic_2:C_2_C_3, H_8: single_8:C_2_H_8},
 C_3: {C_2: aromatic_2:C_2_C_3, C_4: aromatic_3:C_3_C_4, H_9: single_9:C_3_H_9},
 C_4: {C_3: aromatic_3:C_3_C_4,
       C_5: aromatic_4:C_4_C_5,
       H_10: single_10:C_4_H_10},
 C_5: {C_0: aromatic_5:C_0_C_5,
       C_4: aromatic_4:C_4_C_5,
       H_11: single_11:C_5_H_11},
 H_6: {C_0: single_6:C_0_H_6},
 H_7: {C_1: single_7:C_1_H_7},
 H_8: {C_2: single_8:C_2_H_8},
 H_9: {C_3: single_9:C_3_H_9},
 H_10: {C_4: single_10:C_4_H_10},
 H_11: {C_5: single_11:C_5_H_11}}
```

### Attributes

_**self.graph**: dictionary with instances of class Atom as keys and lists of instances of class Atom as values. Atoms point to the atoms it is connected to in a structure through a covalent bond._

_**self.bonds**: dictionary with bond numbers as keys and instances of class Bond as values._

_**self.atoms**: dictionary with atom numbers as keys and instances of class Atom as values._

_**self.bond_lookup**: dictionary of dictionaries of {atom: {atom: bond, ->}, ->}, with atom instances of class Atom and bond instances of class Bond. Atom pairs point at the bond existing between the atom pair. If there is no bond between two atoms, trying to look up to atom pair will give a KeyError._


### Methods

_**self.print_graph()**: Print the structure graph, showing how atoms connect to one another._

_**self.print_atoms()**: Print all atoms in the structure and their numbers. Atoms are represented as atomType_atomNr._

_**self.print_bonds()**: Print all bonds in the structure and their numbers. Bonds are represented as bondType_bondNr:atom1_atom2._

_**self.find_substructures(substructure, check_chiral_centres=True, check_chiral_double_bonds=True)**: Finds all occurrences of a substructure (class Structure) in the current structure object. Returns a list of instances of class Match. Atom matchings and bond matchings (child to parent) can be found under match.atoms and match.bonds. Chirality matching of chiral centres and stereobonds can be independently toggled._

#### Methods useful for _in silico_ reactions

_**self.add_atom(atom_type, neighbours, chiral=None, charge=0, aromatic=False)**: Add a new atom to a structure of type atom_type (a string, the abbreviation of the atom according to the periodic table). Neighbours is a list of instances of class Atom, containing the neighbours in the existing structure to which the atom will be attached. Chirality (None, 'clockwise' or 'counterclockwise', charge (integer), aromaticity (boolean) can also be defined._

_**self.remove_atom(atom_to_remove)**: Removes an atom (instance of class Atom) from the structure, breaking all bonds between that atom and its neighbours. Note that this usually leaves a radical end product, unless the structure is further processed by adding electrons or new bonds._

_**self.make_bond(atom_1, atom_2, bond_nr)**: Create a bond between atom 1 and atom 2, both instances of class Atom. Also requires bond_nr, an integer, representing the bond number you want to assign to this bond. The next available bond number can be found with self.find_next_bond_nr()._

_**self.refresh_structure()**: Reinitiates self.graph, self.bonds, self.atoms, self.bond_lookup, as well as all the bonds and atoms in the structure. Often used to overcome unexpected aliasing problems._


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

### Methods

# class Bond

# class Shell

# class Orbital

# class Electron

# class LonePair

# class Match

# class BondDefiner

# class GroupDefiner



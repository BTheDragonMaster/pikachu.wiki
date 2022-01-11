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

_**self.break_bond(bond)**: Break the bond represented by the Bond instance passed._

_**self.get_atom(atom)**: Retrieve the atom that has the same number of the Atom instance passed. Extremely useful when building reactions: if atoms move to different structures, this is the way to keep track of them._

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

_**self.nr**: integer, a number uniquely identifying the atom. As this number is used for internal hashing, no two atom instances within a single structure should have the same nr attribute._

_**self.type**: string, the type of atom according to the abbreviations of the periodic table._

_**self.chiral**: 'clockwise', 'counterclockwise', or None. The direction should be read as follows: looking at the current atom from the first atom in self.neighbours, which are ordered by their nr attribute, the remaining atoms are positioned clockwise or counterclockwise in a plane behind the atom. For instance, if self.neighbours is a list of [C\_0, C\_1, H\_5, O\_6], and the direction is 'clockwise', then atoms C\_1, H\_5 and O\_6 should be drawn in clockwise orientation when looking at the atom from C\_0._

_**self.charge**: integer, with positive integers a positive charge and negative integer a negative charge._

_**self.aromatic**: bool, True if the atom is part of an aromatic system, False if it is not._

_**self.hybridisation**: string representing the hybridisation state of an atom, .e.g. 'sp3', 'sp2', 's', 'sp3d'. Hybridisation state is calculated from the steric number when a structure is instantiated, and can be recalculated using self.reset_hybridisation()._

_**self.lone_pairs**: a list of instances of LonePair, representing the lone pairs of electrons surrounding the atom._


_**self.valence_shell**: an instance of class Shell representing the outermost electron shell of an atom. The Shell instance contains information on orbitals and the electrons contained in them. The valence shell can be printed with the method 'print_shell()':_

```
atom = structure.atoms[4]
atom.valence_shell.print_shell()
--------------------------------
2sp21
[C_4_2sp21_-0.5, C_6_2sp23_0.5]
2p1
[C_4_2p1_0.5*]
2sp22
[C_4_2sp22_-0.5, O_5_2sp34_0.5]
2sp23
[C_4_2sp23_0.5, C_3_2sp22_-0.5]
```

_**self.bonds**: a list of bond instances, representing the bonds neighbouring the atom._

_**self.neighbours**: a list of atom instances, representing the atom's neighbours in order of their nr attribute._

_**self.draw**: an instance of AtomDrawProperties, containing information important for visualising the atom in a drawing. Changing the colour of an atom is easily done by accessing this attribute:_

```
atom.draw.colour = 'red'
```

[[https://github.com/BTheDragonMaster/pikachu/blob/main/example_images/red_atom.png|alt="red_atom"]]

_Or, using hex codes:_

```
atom.draw.colour = '#ffce30'
```

[[https://github.com/BTheDragonMaster/pikachu/blob/main/example_images/yellow_atom.png|alt="yellow_atom"]]

### Methods

_**self.in_ring(structure)**: returns a bool, True if the atom is in a ring, False if it is not. Requires the Structure instance of the parent structure as input._

#### Methods useful for _in silico_ reactions

_**self.get_bonds()**: returns a shallow copy of the bonds. Useful to iterate over if you want to break all bonds attached to an atom._

_**self.get_non_hydrogen_neighbours()**: returns a list of all atom neighbours that are not hydrogens. Useful if you are only interested in heavy atoms._

_**self.get_non_hydrogen_bonds()**: returns a list of all bonds that connect the current atom to non-hydrogen neighbouring atoms._

_**self.get_neighbour(atom_type)**: returns the first Atom instance of type atom_type (str) that it finds in the list of neighbours._

_**self.has_neighbour(atom_type)**: returns bool, True if the atom is neighboured by an atom of type atom_type (str), False if not._

## class AtomProperties

The class AtomProperties contains raw data on different atom types, such as molecular weight, valence, atomic number, radius, electron shell number, and other information that can usually be found in or inferred from the periodic table. This class is automatically instantiated upon import pikachu, and can be accessed by running the following code:

```
from pikachu.chem.atom_properties import ATOM_PROPERTIES
```

### Attributes

_**self.element_to_valences**: dictionary of {element: [valence, ->], ->}, with element string (e.g.: 'C', 'Cl') and valence an integer representing a possible valence for that atom. Currently, not all atoms occur in this dictionary._

_**self.element_to_atomic_nr**: dictionary of {element: atomic_nr, ->, with element string and atomic_nr an integer._

_**self.element_to_amu**: dictionary of {element: atomic_weight, ->}, with element string and atomic_weight float._

_**self.element_to_radius**: dictionary of {element: covalent_radius, ->}, with element string and covalent radius float measured in angstrom._

_**self.element_to_valence_electrons**: dictionary of {element: valence_electrons, ->}, with element string and valence electrons int. Currently, not all atoms occur in this dictionary._

_**self.element_to_shell_nr**: dictionary of {element: shell_nr, ->}, with element string and shell_nr int, representing the number of electron shells that atom has around its nucleus._

_**self.shell_to_electron_nr**: dictionary of {shell_nr: electron_nr, ->}, with shell_nr (int) the level of the shell around the atom, and electron_nr (int) the number of electrons that shell can hold._

_**self.shell_to_orbitals**: dictionary of {shell_nr: [orbital_name, ->], ->}, with shell_nr (int) the level of the shell around the atom, and orbital_name the name of an orbital occurring in that shell, e.g. '2s' for shell_nr 2._

_**self.orbital_order**: list of [orbital_name, ->], with orbital_name string (e.g. 2s), the order in which orbitals are filled with electrons. This is not always intuitive. For instance, 4s orbitals, if present, are filled before 3d orbitals._

_**self.orbital_type_to_orbital_number**: dictionary of {orbital_type: orbital_number, ->}, with orbital_type string (e.g. s) and orbital_number the number of these orbitals that are present per shell in which they occur. For instance, there are 3 p-orbitals in each shell that has p-orbitals._

_**self.metal_to_charge**: dictionary of {element: [charge, ->], ->}, with element string (always a metal such as 'Fe') and charge int. This is for a future implementation of automated structure correction. Often, ionic bonds are defined as covalent bonds in SMILES. Currently, PIKAChU does not accept such SMILES, resulting in errors on a lot of erroneous SMILES that attempt to show the coordination of a molecule with metal ions._

_**self.element_to_electronegativity**: dictionary of {element: electronegativity, ->}, with element string and electronegativity float. This property is particularly useful for building your own reactions._


## class AtomDrawProperties

### Attributes

### Methods

# class Bond
### Accessing Bond instances in a structure
Instances of class Bond contain a number of features uniquely describing a chemical bond and its position in a structure. Bond instances are automatically initialized when creating or updating molecular structures, by constructing a Structure instance from a SMILES string using `structure = read_smiles(smiles_string)` or adding a new atom to the structure through `structure.add_atom('atom_type', [atom_neighbours]`, respectively. The total collection of Bond instances in an instance of class Structure can be accessed through two methods: using either 'Structure.bonds' or 'Structure.bond_lookup'.
```
from pikachu.general import read_smiles
smiles_formaldehyde = 'C=O'
struct_formaldehyde = read_smiles(smiles_formaldehyde)
```
```
print(struct_formaldehyde.bonds)
--------------------------------
{0: double_0:C_0_O_1,
 1: single_1:C_0_H_2,
 2: single_2:C_0_H_3}
```
The Structure.bonds attribute of class Structure contains a dictionary with Bond numbers as keys and the corresponding Bond instance as values. This dictionary may be used to access a specific Bond instance within a Structure instance, using its unique Bond number (which is stored in the self.nr attribute of the Bond object). E.g., the carbonyl bond in the example structure can be accessed through:
`bond = struct_formaldehyde.bonds[0]`.
The  Bond numbers in a structure instance must be unique, as the bond number is the bond's hash which uniquely identifies the bond. 
```
print(struct_formaldehyde.bond_lookup)
--------------------------------------
{C_0: {O_1: double_0:C_0_O_1, H_2: single_1:C_0_H_2, H_3: single_2:C_0_H_3},
 O_1: {C_0: double_0:C_0_O_1},
 H_2: {C_0: single_1:C_0_H_2},
 H_3: {C_0: single_2:C_0_H_3}}
```
The Structure.bond_lookup attribute of class Structure contains a dictionary with Atom instances inside the structure as keys and nested dictionaries containing the atom neighbors with associated Bond instances as key:value pairs, as values. This dictionary may be used to access a specific Bond instance within a structure, using the two unique Atom instances of the two atoms participating in the bond as keys. Bond instances are printed as `'{bond_type}_{bond_nr}:{atom_1_bond}_{atom_2_bond}'`. 

Instances of class Bond contain five primary attributes:
```
carbonyl_bond = struct_formaldehyde.bonds[0]
```
The first is the bond nr stored in 'nr', which is used as the identifier of a Bond instance inside a structure. The bond nr of a Bond instance should be unique in a structure, as the bond number is the bond's hash which uniquely identifies the bond. 
```
print(carbonyl_bond.nr)
-----------------------
0
```
In this case, the bond nr of the carbonyl bond in the example structure is 0.

The second primary attribute is 'type', which describes the bond type of the Bond instance. 
```
print(carbonyl_bond.type)
-------------------------
double
```
In this example, the bond type is double.

The attributes 'atom_1', 'atom_2' and 'neighbours' can be used to access (one of) the Atom instances of the atoms participating in the bond.

```
print(carbonyl_bond.atom_1)
print(carbonyl_bond.atom_2)
print(carbonyl_bond.neighbours)
-------------------------------
C_0
O_1
[C_0, O_1]
```
As you can see, either atom participating in the bond can be accessed using the 'atom_1' and 'atom_2' attributes. 'neighbours' refers to a list containing both Atom instances of the atoms participating in the bond. 

### Attributes

_**self.nr**: bond nr as integer._

_**self.type**: bond type as string, either 'single', 'double', 'triple', 'quadruple', 'aromatic' or 'ionic'._

_**self.atom_1**: Atom instance of the first atom participating in the bond._

_**self.atom_2**: Atom instance of the second atom participating in the bond._

_**self.neighbours**: list of both Atom instances participating in the bond._

_**self.chiral**: bool, True if bond is a chiral bond in the structure._

_**self.chiral_symbol**: string defining cis/trans configuration of the bond, either '/' or '\\'._


### Methods

_**self.get_connected_atom(atom)**: returns the Atom instance of the atom participating in the bond that is not the input atom._

_**self.get_neighbouring_bonds()**: returns the Bond instances of the other bonds connected to the two atoms participating in the bond._

_**self.make_aromatic()**: changes the bond type to aromatic and adjusts the Orbital- and Electron instance attributes of the electrons that participate in the bond accordingly._

_**self.break_bond()**: removes the shared electrons between the two atoms participating in the bonds, leaving behind two radicals._

# class Shell

# class Orbital

# class Electron

# class LonePair

# class Match

# class BondDefiner

# class GroupDefiner



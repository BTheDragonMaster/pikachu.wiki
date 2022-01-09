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


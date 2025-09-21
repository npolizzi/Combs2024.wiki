A chemical group is a functional group derived from part of an amino acid. The currently available chemical groups are:

<img src="https://i.imgur.com/OoihW7i.png" width="800"/>

### Atom naming

Some of the chemical groups are derived from more than one amino acid; for example the `conh2` group ("carboxamide") is found in the side chains of asparagine and glutamine, and the `bb_cco` group is found in *all* of the amino acids (but the vdM database is only derived from Gly, Ala, and Pro). If there are multiple amino acid matches, you have to be a careful when describing which atoms are which, because the name might depend on which amino acid it's from:

| Asn | Gln |
|-----|-----|
| CB  | CG  |
| CG  | CD  |
| OD1 | OE1 |
| ND2 | NE2 |

Notice that an atom in a chemical group has no *single unambiguous* atom name. The way COMBS accounts for this is by storing *both* the `resname` (amino acid name) and the `name` (atom name) of a chemical group. The ligand.txt file format currently requires you to specify *all* the amino acids that a chemical group is derived from.

To access the detailed information about which amino acids and which atoms the chemical groups are derived from, you can use the [cg_dicts.txt](https://github.com/npolizzi/Combs2024/blob/main/combs2/files/cg_dicts.txt). There is also a pickle file in that directory with the same information.


### Symmetry

Some of the chemical groups are symmetric; a list of these can be found in [`constants.cgs_that_flip`](https://github.com/npolizzi/Combs2024/blob/main/combs2/design/constants.py). The atom correspondences can also be found in that file in the variables  `constants.flip_names`, `constants.flip_sets`, `constants.flip_dict`, or `constants.cg_flip_dict`.

The ligand.txt format currently requires you to include both of the symmetry-related atom assignments and to assign them distinct `CG_group` identifiers.

### Matching ligand atoms to chemical group atoms

To tell combs which atoms on your ligand are part of which chemical groups, you can use the ligand.txt. Instructions for formatting this file can be found at [Reference: ligand.txt specification](./Reference:-ligand.txt-specification).

Ben has created an [easy-to-use tool](https://github.com/polizzilab/graph-search-ligand-approximation) to automatically generate ligand.txt files for a ligand. It matches the atom connectivity graph of the ligand to each of the chemical groups and determines which ligand atoms correspond to which chemical group atoms. The tool is well-documented and thoroughly tested. Try it out! Please note that it doesn't necessarily catch everything, and it's outputs should be thoroughly examined!

It is advisable to manually inspect the output from the graph matcher tool and add any necessary *artisinal touches* before proceeding with design.
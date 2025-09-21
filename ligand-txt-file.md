A "ligand.txt" file specifies where chemical groups are found on the ligand. Specifically, it tells combs which atoms of the ligand correspond to which atoms of [chemical groups](https://github.com/npolizzi/Combs2/wiki/Chemical-groups).

### Specification

A ligand.txt file contains a series of lines. Each line is an entry describing how one atom on the ligand corresponds to one atom in (an amino acid of) a chemical group. All lines beginning with the character `#` are ignored.

An entry contains seven required fields followed by optional flags. All fields and flags are whitespace delimited. The seven required fields are:

| field              | description            | example | type | length | notes |
|--------------------|------------------------|---------|------|--------|-------|
| `lig_resname`        | three-letter code for the ligand | `BTN`   | str  | 3      | This field is the same (!) for every entry in the file. |
| `lig_name`           | name of the atom on the ligand | `O12`   | str  | <= 4    | You should check that the atom name is present in the ligand pdb file.      |
| `resname`            | three-letter amino acid residue name | `GLU`   | str  | 3      |       |
| `name`               | name of the atom in the amino acid | `OE2`   | str  | <= 4    |       |
| `CG_type`            | the name of the chemical group | `coo`        | str  |        | The resname, name, and CG_type must have an entry in the [cg_dicts.txt](https://github.com/npolizzi/Combs2/blob/master/combs2/files/cg_dicts.txt)|
| `CG_group`           | a unique identifier for a way that chemical group atoms map onto a ligand | `1`        | int  |        | CG mappings which are symmetry-related and map onto the same set of atoms still require a *distinct* `CG_group` identifiers. |
| `CG_ligand_coverage` | (deprecated) an identifier for which `CG_group`s correspond to the same set of atoms | `1`        | int  |        | Combs no longer uses this information internally. "it is vestigal. but roughly speaking it was a number that was assigned to a specific region of the ligannd. if a cg mapping was related by symmetry, they would get different cg_groups but the same cg_ligand_coverage number`"|

The optional flags are the following. You can include more than one optional flag in a line if you want.

| flag | description |
| -----|-------------|
| `no_rmsd` | Indicates that this atom should not be used when calculating rmsd. This is typically for hydrogen atoms. |
| `is_acceptor` | This influences the vdMs loaded for this chemical group instance by filtering to only the vdMs that donate a H-bond to this atom. Nick says: "I tend to not really use the is_donor / is_acceptor flags (because you can say you want certain hbond only vdms with the resfile), but I do use the “is_not_donor / is_not_acceptor” flags" |
| `is_donor` | similar to above |
| `is_not_acceptor` | similar to above.  |
| `is_not_donor` | similar to above. This is useful if the actual chemical group can act as a donor but the corresponding atoms in the ligand cannot. For example, if your ligand has a methoxyphenyl and you want to approximate it using the phenol chemical group, it wouldn't make much sense to use vdMs where the phenol acts as an H-bond donor because the ligand chemical group can't. |

An example ligand.txt file can be found [here](https://github.com/npolizzi/Combs2/blob/master/tutorials/files/HPC_scripts/biotin/conformers/ligand.txt). Please observe the following:

* The `CG_group` identifier can be re-used if you have a different `CG_type`; e.g. it is permissible to have both a `coo 2` and a `bb_cnh 2` in the same ligand referring to separate sets of atom.
* If you are using a chemical group which is derived from more than one amino acid, you must list each ligand atom *multiple times*, once for each source amino acid. These repetitions share the same `CG_group` identifier.
* If you are using a symmetrical chemical group, you must repeat the *entire* block for each of the symmetry-related partners and provide a *unique* `CG_group` identifier for each block. This means that:
    * `coo`, `phenol`, `csc`, `isopropyl`, `gn` each get two blocks
    * `ph` can have up to twelve blocks (if you want to account for all possible D6 symmetry transformations)
* Whitespace and comments can be included to help with readability.
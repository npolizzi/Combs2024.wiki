## Constraints files

Each line in the constraint file represents one or more constraints. Fields are:
1. Constraint group number (integer)
2. Ligand residue name (can be "_" for any)
3. Ligand atom name (can be "_" for any)
4. List of constraints (see below)

All constraints on a line are OR'ed together.  
All constraints with the same `cst_group` number are OR'ed together.  
Each of the `cst_groups` are AND'ed together.

|                             | Code | Value                       | When applied?                                       | Notes                                                                                                                                                                    |
|-----------------------------|------|-----------------------------|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Distance Buried             | DB   | `>0.5` or `<-1`, etc.       | Step 2: candidate ligand placement                  | distance to hull; positive mean more buried<br>e.g. `>0.5`                                                                                                               |
| COntact                     | CO   | `hb`, `cc`, or `wc`         | Step 3: pose creation<br>Step 4a: vdM scoring       | You can also do `cc` or `wc` contact types, but we haven't used these before                                                                                             |
| Has Van der Mer             | HVM  | `CGt bb_cnh CGgr 1,2`, etc. | Step 2b: candidate ligand placement neighbor lookup | CGt means chemical group type, CGgr means chemical group number in the ligand.txt file (comma-separated)                                                                 |
| Has Van der Mer in the pose | HVMp | CG_ligand_coverage          | Step 3: pose creation                               | This is same as HVM, but is applied after the vdms which clash with a ligand are removed. This uses the 'vesitigial' `CG_ligand_coverage` column in the ligand.txt file. |
| Atom Distance               | AD   | `27 A CA >3.5 <6.5`         | Step 2: candidate ligand placement?                 | fields are: resname/chain/name of template, lower bound, upper bound.                                                                                                    |

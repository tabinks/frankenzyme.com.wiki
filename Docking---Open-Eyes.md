Before
------
- Turn off all sync and Time Machine
- Pause Dropbox, etc.
- Change date to Pre Feb. 2013

Get Zinc Smiles File
--------------------
Pick a subset

`wget http://zinc.docking.org/db/bysubset/11/usual.mol2.csh`

Generate Conformers
-------------------
`/Applications/OpenEye/arch/osx-10.7-x64/oedocking/3.0.1/mpi/bin/mpirun -np 16 /Applications/OpenEye/arch/osx-10.7-x64/omega/2.4.6/bin/omega2 -in 11_p0.smi -out 11.oeb.gz -progress percent`

PDB File Preparation
--------------------
Clean the Pdb file

`python /Users/tbinkowski/Box\ Sync/xScripts/Proteinworks/bin/pdb_clean.py -pdb_in apc114168-cur_out.pdb -prefix test -chains ['A']`

Generate Surfaces using FPocket
-------------------------------
All PDB entries should be in "/Volumes/Alpha/BackpocketLint/Pdb/".  If not you can update `Backpocket` or just generate that file:
```
/Users/tbinkowski/Box\ Sync/xDevelopment/fpocket2/bin/fpocket -f --pdb file_name
python create_pockets.py
```

Create the Receptor
-------------------
 echo "4kwu" | awk '{print "/Applications/OpenEye/arch/osx-10.7-x64/oedocking/3.0.1/receptor_setup -protein "$1"_out.pdb -box pockets/pocket0_atm.pdb -receptor "$1"_receptor.oeb.gz"}' | sh

Dock
----
/Applications/OpenEye/arch/osx-10.7-x64/oedocking/3.0.1/mpi/bin/mpirun -np 16 /Applications/OpenEye/arch/osx-10.7-x64/oedocking/3.0.1/fred -receptor receptor.oeb -dbase zinc97_metabolites.oeb.gz -docked_molecule_file outputfil_mpi.sdf -hitlist_size 1000
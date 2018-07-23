Welcome to the NAMD wiki!

  1. 5OQV in waterbox (10 Å buffer) Temp 300K

/home/vardhans/qchem/cranad/abeta/namd

  2. MD_trial

/home/vardhans/qchem

  3. Processing ligand files with antechamber (skip this step in case of no ligands)

/home/panxl/amber16/bin/antechamber -i charged_ligand.pdb -fi pdb -nc -1 -m 1 -o chanrged_ligand.mol2 -fo mol2 -c bcc -s 2

/home/panxl/amber16/bin/antechamber -i ligand.pdb -fi pdb -nc 0 -m 1 -o ligand.mol2 -fo mol2 -c bcc -s 2

Note: -nc (charge) , -m (multiplicity)

/home/panxl/amber16/bin/parmchk -i ligand.mol2 -f mol2 -o ligand.frcmod

  4. Running tleap

/home/panxl/amber16/bin/tleap -s -f tleap.in

  5. Running VMD in order to apply constraints

/home/panxl/.local/bin/vmd -dispdev text -e conskfile.tcl

  6. Revise step4.00_equilibration.inp
        Periodic boundary conditions such as box size. (refer step3_pbcsetup.inpcrd)
        Run time

    Set up and submit namd.slurm script for appropriate slurm queue (example. GPU)



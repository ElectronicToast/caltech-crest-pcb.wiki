Welcome to the caltech-crest-pcb wiki!

This is a collection of PCB keychains with symbols or crests from the house system at Caltech. 

# Gerber Panelizing with KiCad

Most of the keychains are intended to be produced in panels of 4 with mousebites, to save fabrication costs in low volumes. The excellent [PCB Panelizer and Gerber Tool Suite](http://blog.thisisnotrocketscience.nl/projects/pcb-panelizer/) by Stijn Kuipers is used to accomplish the paneling. 

1. Locate your PCB relative to the absolute origin, __not__ the auxiliary origin. 
2. Export Gerbers with Protel filename extensions, using absolute origin.
3. Export drill files (separate PTH and NPTH files), using absolute origin.
4. Import filesets into PCB Panelizer, add mousebites, etc., and export merged Gerbers and drill files. 
5. Delete the `.gm1` file. The `.GKO` file produced is the board edge. The `.drl` file is the PTH drill file, and the `.txt` file is the NPTH drill file.


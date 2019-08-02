Frequently (or at least sometimes) asked questions about MDAnalysis. 

Feel free to add to this file.

# Installation
## How do I use the "development version"?
Sometimes on the mailing list we tell you that a certain feature or fix is "in the development version". You can install the development version by following the instructions under [[DevelopmentBranch]].

# Reading and Writing files

# Working with groups of atoms
## How do I add a new chain ID to a PDB file?
Based on [user list: Add chain IDs to protein files](https://groups.google.com/forum/#!topic/mdnalysis-discussion/yCbFpAPCYZI).

For MDAnalysis 0.19.2:

Load the PDB file:
```python
U = mda.Universe("protein.pdb")
```

Then create a new segment ('T' in this example) and assign the segment to the atoms of interest:
```python
newseg = U.add_Segment(segid='T')
U.select_atoms('bynum 1201:2400').residues.segments = newseg
```

When you write out the atoms as a PDB file, MDAnalysis will set the ChainID to the segment identifier (or the first letter if you used more than one letter)
```python
U.atoms.write("relabeled.pdb")
```

##Platynereis's brain

###dataset file 
This is a dataset representing brain cells (each point is a cell) in a little marine worm called _Platynereis dumerilii_ : 
- [download JSON dataset file](https://raw.github.com/jbogp/bioWeb3D/master/examples/platynereis.json)
- [download CSV dataset file](https://raw.github.com/jbogp/bioWeb3D/master/examples/platynereisCSV.json)

###information layer file
This is the result of a clustering to put the brain cells together based on their gene expression patterns (DNA expression) at the first and last 
step of the algorithm : 
- [download JSON information layer file](https://raw.github.com/jbogp/bioWeb3D/master/examples/20Clustbeta0Rand.json)
- [download CSV information layer file](https://raw.github.com/jbogp/bioWeb3D/master/examples/20Clustbeta0RandCSV.json)


## Ion channel protein 

###dataset file
This dataset contains the 3D position of each carbon atom of the main carbon chain in a protein called "Bacterial pentameric ligand-gated ion channel" (ref PDB: 3EAM). Because proteins are sequential, we set the "chain" parameter of this dataset to _true_. [Download JSON dataset file](https://raw.github.com/jbogp/bioWeb3D/master/examples/CChain-3EAM.pdb.json)

As the CSV format does allow sequential visualisation we encourage you to use the JSON format

###information layer file
This information layer file contains the secondary structure of each of the atoms in the main carbon chain. (alpha-helix, beta-sheet or other) [Download JSON information layer fle](https://raw.github.com/jbogp/bioWeb3D/master/examples/CChain-struc-3EAM.pdb.json)
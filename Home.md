### You have any 3D dataset biological or not that you would like to see in your browser without having to install any program or send data to a distant server ? You're in the right place.


## FAQ

##What do I need to do before I begin ?
- You may want to read this short [Getting started page](https://github.com/jibooo/bioWeb3D/wiki/Getting-started)

##Where can I find examples ?
- You can find example data files [here](https://github.com/jibooo/bioWeb3D/wiki/Example-data)
- You can see the application running directly with example datasets
  - [3D brain of _Platynereis dumerilii_](http://www.ebi.ac.uk/~jbpettit/bioWeb3D/?dataset=examples/platynereis.json&cluster=examples/20Clustbeta0Rand.json)
  - [3D structure of a protein](http://www.ebi.ac.uk/~jbpettit/bioWeb3D/?dataset=examples/CChain-3EAM.pdb.json&cluster=examples/CChain-struc-3EAM.pdb.json)

## What type of data can be viewed ?
Any really, the data you have to input to the program is separated in two types of files :
- the dataset files which contain the 3D coordinates of the data points
- the "information layers" which contain classes information about the points defined in the dataset files

## Does this application safely stores my data ?
Don't worry about your data, it is at no time sent to any distant server. the data is read locally thanks to HTML5 FileReader() technology

##I prefer CSV files to JSON, can I use them ?
No, you can not but we provide with easy to use [converters from CSV to JSON format](https://github.com/jibooo/bioWeb3D/wiki/CSV-converters).

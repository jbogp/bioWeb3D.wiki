###What are the converters for ?
Much data generated in the biological sciences is stored within CSV files. Converting CSV document to the JSON format [used in this application](https://github.com/jibooo/bioWeb3D/wiki/Getting-started) is not always trivial. In order to facilitate this process, we provide scripts written in Perl to perform the conversion. 

###What do you need to use these converters ?
At the moment the converters are written in the Perl programming language, so you need Perl. If you don't have Perl yet, you can easily get it from [here](http://www.perl.org/get.html)


###CSV to dataset file
To use the [`csv_to_dataset.pl`](http://www.ebi.ac.uk/~jbpettit/bioWeb3D/utils/CSV_converters/csv_to_dataset.pl) converter, the input CSV file must contain only the points coordinates. Each line represents a point and the three coordinates on each line must be separated by `tabulation` characters. Example :
```
0.5	100	-50.5
200	10	0.0
3	250.15	15
```
The syntax to use the converter is the following :
```
perl csv_to_dataset.pl [csv file] [dataset name] [Chain parameter : true if the points should be linked, false otherwise]
```
For example, if the previous CSV file is named `example.csv`, and the points should be linked, then the command line will be:
```
perl csv_to_dataset.pl example.csv my_dataset true
```
The result file named `example.csv.json` will contain :
```json
{ "dataset" : {
      "name" : "my_dataset",
      "chain" : true,
        "points" : [
          [
            0.5,
            100,
            -50.5
          ],
          [
            200,
            10,
            0.0
          ],
          [
            3,
            250.15,
            15
          ]
        ]
     }
}
```
Download the converter [here](http://www.ebi.ac.uk/~jbpettit/bioWeb3D/utils/CSV_converters/csv_to_dataset.pl)
###CSV to information layer file
o use the [`csv_to_information_layer.pl`](http://www.ebi.ac.uk/~jbpettit/bioWeb3D/utils/CSV_converters/csv_to_information_layer.pl) converter, each column of the CSV file should contain one information layer. The first element of each column will be the name of the information layer, and the rest of the column represents in which class each point belongs. The separation character between columns must be a `tabulation`. for example :
```
clustering_algo_1	clustering_algo_2
1	1
1	2
2	3
```
The syntax to use the converter is the following :
```
perl csv_to_information_layer.pl [csv file]
```
For example if, the previous CSV file is named `example_information_layer.csv`, then the command line will be:
```
perl csv_to_information_layer.pl example_information_layer.csv
```
The result file named `example_information_layer.csv.json` will contain :
```json
{ "information" :
  [
    {
      "name": "clustering_algo_1",
      "numClass": "2",
      "values": [
        1,
        1,
        2
      ]
    },
    {
      "name": "clustering_algo_2",
      "numClass": "3",
      "values": [
        1,
        2,
        3
      ]
    }
  ]
}
```
Please note that at the moment it is not possible to use the `labels` property with this converter.

[Download the converter CSV to information layer](http://www.ebi.ac.uk/~jbpettit/bioWeb3D/utils/CSV_converters/csv_to_information_layer.pl)
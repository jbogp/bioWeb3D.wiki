The trickiest part of using Bio3D is to generate the files that the application can read.
The format of those files is JSON, a standard structured syntax for data widely used across the web you can lookup the [official website](http://json.org/).

##Raw data file
When the user adds a new _Dataset_ file, a new Dataset section is created in the "Data" panel of the application. One raw data file contains one dataset. The dataset is composed only of 3D coordinates (x,y,z) along with a small amount of additional information (e.g., an optional name, an optional "chain" that has to be set to true to link the points together). Below is an example of a minimal 3 point dataset file:
```json
{ "dataset" : {
      "name" : "my superb dataset",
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


##Cluster information files
The _Information layer_ file contains information about the points described in the Dataset file. The information entered in this file has to be inputted in the same order as the points defined in the Dataset file. Multiple information layers can be defined in the same file as follows:: 
- a `name` 
- a number of categories called `numClass`
- A list of `labels` for the clusters (optional)

For example coming back to the 3 points defined previously, two information layers could correspond to:
- one clustering algorithm that puts the first two points together in class one and the third point alone in a second class
- a second clustering algorithm that puts each point in a separate class

In this case the Information layer file would look like:
```json
{ "information" :
  [
    {
      "name": "clustering algo 1",
      "numClass": "2",
      "labels" : [
        "Category 1",
        "Category 2"
      ],
      "values": [
        1,
        1,
        2
      ]
    },
    {
      "name": "clustering algo 2",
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

##I use CSV files to store my data, how can I convert it to JSON?
Much data generated in the biological sciences is stored within CSV files. Converting CSV document to the JSON format used in this application is not always trivial. In order to facilitate this process, we provide scripts written in Perl to perform the conversion. We describe hereafter the CSV formats handled by the converters.
###CSV to dataset file
To use the `csv_to_dataset.pl` converter, the input CSV file must contain only the points coordinates. Each line represents a point and the three coordinates on each line must be separated by `tabulation` characters. Example :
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
###CSV to information layer file
o use the `csv_to_information_layer.pl` converter, each column of the CSV file should contain one information layer. The first element of each column will be the name of the information layer, and the rest of the column represents in which class each point belongs. The separation character between columns must be a `tabulation`. for example :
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




## Do I have to put everything in two files ?
No, you can upload separately different datasets and multiple cluster sets.

## Where can I find example files ?
Here ! 
- This is a dataset representing brain cell in a little worm called Platynereis : [download JSON raw data file](https://raw.github.com/jibooo/bio3D/master/test-dataset.json)
- This is the result of a clustering to put the brain cells together at each step of the algorithm : [download JSON information file](https://raw.github.com/jibooo/bio3D/master/10Clustbeta0Rand.json)
The trickiest part of using BioWeb3D is to generate the files that the application can read (and it's not that bad !).
The format of those files is up to you, you can choose :
- A quick and easy approach with less options (CSV)
- A structured approached a bit more complicated but with more options (JSON [official website](http://json.org/)).

##dataset files
When the user adds a new _Dataset_ file, a new Dataset section is created in the "Data" panel of the application. One dataset file contains one dataset. The dataset is composed only of 3D coordinates (x,y,z) along with a small amount of additional information (e.g., an optional name, an optional "chain" that has to be set to true to link the points together). Below is an example of a minimal 3 point dataset file:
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


##Information layer files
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
See the [`CSV converters page`](https://github.com/jbogp/bioWeb3D/wiki/CSV-converters) to download the scripts


## Do I have to put everything in two files ?
No, you can upload separately different datasets and multiple cluster sets.

## Where can I find example files ?
[Here !](https://github.com/jbogp/bioWeb3D/wiki/Example-data)
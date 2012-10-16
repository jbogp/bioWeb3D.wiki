The trickiest part of using Bio3D is to generate the files that the application can read.
The format of those files is JSON, a standard structured syntax for data widely used across the web you can lookup the [official website](http://json.org/).

##Raw data file
When you add a raw data file, a new Dataset section is going to be created in the "Data" panel of the application.
One raw data file contains one dataset. The dataset is composed only of 3D coordinates (x,y,z) along with a few information about the dataset (optional name). Here what a minimal 3 points dataset file should look like :
  ```
{ "dataset" : {
      "name" : "my superb dataset",
        "points" : [
          [
            136.531,
            85.449,
            10
          ],
          [
            103.478,
            130.521,
            13
          ],
          [
            115.497,
            127.516,
            16
          ]
        ]
     }
}
``` 


##Cluster information file
//TODO
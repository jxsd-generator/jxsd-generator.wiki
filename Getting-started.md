# Table of content

* [Table of content](https://github.com/jxsd-generator/jxsd-generator/wiki/Getting-started#table-of-content)
* [How to use](https://github.com/jxsd-generator/jxsd-generator/wiki/Getting-started#how-to-use)

# How to use

1. Checkout the project ([with eclipse for example] (https://github.com/jxsd-generator/jxsd-generator/wiki/Contributions))
2. Change the value of `dir.in` and `dir.out` params in the `src/main/resources/application.properties` file
3. Run `maven install` command, it will build a fat jar
4. Push the CSV files and the `version.txt` file in the `dir.in` directory
5. Run the fat jar
6. Get your XSD in the `dir.out` directory

Here is the format of the version file:
* Name : `version.txt`
* content: the number of version

Here is the format of the CSV file:
* Name: the name of root element with `.csv`
* Example of content:

```
﻿Name;Description;Min;Max;Format;Length;Nullable;Values
Id;Identifier;1;1;N;8;;
SUBOBJECT;Sub object;0;1;;;;
```
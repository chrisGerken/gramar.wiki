A Gramar consists of a number of files, including:
* a configuration file (gramar.config)
* some number of text templates
* other files, such as models and binary files

These files are arranged within a set of nested directories, as defined by the gramar author and can be deployed in an extendable number of ways:
* as a zip file (named \<id\>.zip)
* as a set of independent files on a file system
* as a jar file (named \<id\>.jar), especially when packaged with gramar extensions such as tag handlers or path functions
## Introduction 
This tools is designed with an idea of finding usage of the jar in the source code. F
For e.g. soap.jar is now deprecated jar and we want to update with the latest version of the jar. Now the first doubt comes, how to ensure things will work fine after updating the jar. So we need to identify the usage of each class and its method in the source code. This tool precisely does the job. 
## How to use
This tool can do job command line as well as the GUI(Swing). Simply download the latest jar and executes following command 
``java -jar jarusage.jar``

To use this tool command line use following command 

``java -jar jarusageclt.jar -src.dir <java_source_folder> -jar.file <jarfile location>``

Both execution prints following output for reference. 
---------------------------------------------------------------------------------------------
Started Searching
Java Source Folder:- c:\dev-teamsite\main\javautils\src\javautil\sharedutils
Jar File:- c:\workspace\libraries\jars\commons-lang3-3.8.1.jar
Collecting Files from Source - Keep Patience
-------


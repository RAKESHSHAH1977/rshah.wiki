## Introduction 
This tools is designed with an idea of finding usage of the jar in the source code. F
For e.g. soap.jar is now deprecated jar and we want to update with the latest version of the jar. Now the first doubt comes, how to ensure things will work fine after updating the jar. So we need to identify the usage of each class and its method in the source code. This tool precisely does the job. 
## How to use
This tool can do job command line as well as the GUI(Swing). Simply download the latest jar and executes following command 
``java -jar jarusage.jar``

To use this tool command line use following command 

``java -jar jarusageclt.jar -src.dir <java_source_folder> -jar.file <jarfile location>``
<br>Output follows.</br>
<br>

Started Searching <br>
Java Source Folder:-\dev-teamsite\main\javautils\src\javautil\sharedutils<br>
Jar File:-\workspace\libraries\jars\commons-lang3-3.8.1.jar<br>
Collecting Files from Source - Keep Patience<br>
-------<br>
Total Files are 175 Total Time taken  214 miliseconds <br>
Usage of class: org.apache.commons.lang3.StringUtils follows.<br>
10: "org.apache.commons.lang3.StringUtils" is found in c:\dev-teamsite\main\javautils\src\javautil\sharedutils\com\interwoven\sharedutils100\http\BaseRequestBuilder.java<br>
Usage of class:org.apache.commons.lang3.StringUtils ends.<br>
        Method usage of class:org.apache.commons.lang3.StringUtils follows. +++++<br>
        53: "StringUtils.isNotBlank(" is found in c:\dev-teamsite\main\javautils\src\javautil\sharedutils\com\interwoven\sharedutils100\http\BaseRequestBuilder.java<br>
        Method usage of org.apache.commons.lang3.StringUtils ends.<br>
++++++++++++++++++++++++++++++++++++++++++++++++++<br>
Usage of class: org.apache.commons.lang3.ArrayUtils follows.<br>
61: "org.apache.commons.lang3.ArrayUtils" is found in c:\dev-teamsite\main\javautils\src\javautil\sharedutils\com\interwoven\sharedutils100\mail\Mailer.java<br>
Usage of class:org.apache.commons.lang3.ArrayUtils ends.<br>
        Method usage of class:org.apache.commons.lang3.ArrayUtils follows. +++++<br>
        153: "ArrayUtils.isEmpty(" is found in c:\dev-teamsite\main\javautils\src\javautil\sharedutils\com\interwoven\sharedutils100\mail\Mailer.java
        Method usage of org.apache.commons.lang3.ArrayUtils ends.<br>
++++++++++++++++++++++++++++++++++++++++++++++++++<br>
.<br>
.<br>
.<br>
++++++++++++++++++++++++++++++++++++++++++++++++++<br>
Usage of class: org.apache.commons.lang3.StringUtils follows.<br>
35: "org.apache.commons.lang3.StringUtils" is found in c:\dev-teamsite\main\javautils\src\javautil\sharedutils\com\interwoven\sharedutils100\xml\Log4jConfigXml.java<br>
Usage of class:org.apache.commons.lang3.StringUtils ends.<br>
        Method usage of class:org.apache.commons.lang3.StringUtils follows. +++++<br>
        186: "StringUtils.isBlank(" is found in c:\dev-teamsite\main\javautils\src\javautil\sharedutils\com\interwoven\sharedutils100\xml\Log4jConfigXml.java<br>
        Method usage of org.apache.commons.lang3.StringUtils ends.<br>
++++++++++++++++++++++++++++++++++++++++++++++++++<br>
Search Completed for 175 in 1676 miliseconds<br>
Total time Consumed  1890 miliseconds<br>

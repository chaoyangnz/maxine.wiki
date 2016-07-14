```
Usage: maxvm [-options] [class | -jar jarfile]  [args...]
where options include:
    -X            Print help on non-standard options
    -agentlib:<libname>[=<options>]
                  load native agent library <libname>, e.g. -agentlib:hprof
                   see also, -agentlib:jdwp=help and -agentlib:hprof=help
    -agentpath:<pathname>[=<options>]
                  load native agent library by full pathname
    -client       ignored (present for compatibility)
    -cp <class search path of directories and zip/jar files>
    -classpath <class search path of directories and zip/jar files>
                  A : separated list of directories, JAR archives, and ZIP
                  archives to search for class files.
    -d64          Selects the 64-bit data model if available. Currently ignored.
    -ea[:<packagename>...|:<classname>]
    -enableassertions[:<packagename>...|:<classname>]
                  enable assertions
    -da[:<packagename>...|:<classname>]
    -disableassertions[:<packagename>...|:<classname>]
                  disable assertions
    -esa | -enablesystemassertions
                  enable system assertions
    -dsa | -disablesystemassertions
                  disable system assertions
    -help         Prints this help message.
    -jar <value>  Executes main class from jar file.
    -javaagent:<jarpath>[=<options>]
                  load Java programming language agent, see java.lang.instrument
    -noverify     suppress all verification
    -server       ignored (present for compatibility)
    -showversion  print product version and continue
    -verbose[:class|gc|jni|comp|props]
                  Enables verbose output.
    -version      print product version and exit
    -vmextension:<jarpath>[=<options>]
                  load a VM extension
```
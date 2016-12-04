# Simple Stock System Application - Java

The project is a basic POC for a very simple stock system.

Also a POC written in Java Spring Boot (based on the current project code) can be found at [https://github.com/accexpert/simple-stocks-system-spring-boot/wiki](https://github.com/accexpert/simple-stocks-system-spring-boot/wiki)

In order to compile and run the project, Java 8 and Maven is required. Linux is the preferred OS.
Compiling the project (from the project root):

`mvn clean install`

Running application (from the project root):

`java -jar target/stocks-1.0-SNAPSHOT-jar-with-dependencies.jar`

**Application usage:**

The initial screen displays supported options accepted from the command line:

    --------------------------------------------------------------------------------------------------------------------------------------------
    Available options
    Quit application: q
    Calculate data for stock: c
          Example: c TEA
    Display stocks: s
          Example: s -> show all stocks records
          Example: s TEA -> show TEA record
    --------------------------------------------------------------------------------------------------------------------------------------------
    Select option: 


**Sample calculation screen:**

    --------------------------------------------------------------------------------------------------------------------------------------------
    Stock symbol   Dividend Yield      P/E ratio           Geometric Mean      Stock Price         
    --------------------------------------------------------------------------------------------------------------------------------------------
    TEA            0.0                 0.0                 1.0510606529664281  52.43062690183143   
    --------------------------------------------------------------------------------------------------------------------------------------------

**Sample display stocks screen:**

    --------------------------------------------------------------------------------------------------------------------------------------------
    Stock symbol   Stock type     Last Dividend  Fixed Dividend Par Value      Share Quantity Created                  Last Updated             
    --------------------------------------------------------------------------------------------------------------------------------------------
    TEA            COMMON         0.0            0.0            100.0          75             2016-12-04 10:13:34      2016-12-04 10:13:34      
    POP            COMMON         8.0            0.0            100.0          80             2016-12-04 10:13:34      2016-12-04 10:13:34      
    ALE            COMMON         23.0           0.0            60.0           70             2016-12-04 10:13:34      2016-12-04 10:13:34      
    GIN            PREFERRED      8.0            2.0            100.0          85             2016-12-04 10:13:34      2016-12-04 10:13:34      
    JOE            COMMON         13.0           0.0            250.0          95             2016-12-04 10:13:34      2016-12-04 10:13:34      
    --------------------------------------------------------------------------------------------------------------------------------------------


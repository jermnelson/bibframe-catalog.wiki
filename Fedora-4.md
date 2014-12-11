The [BIBFRAME Search and Display Catalog][BFC] project core linked-data
functionality and durability is provided by [Fedora 4][FF].

## Administration

### Quickstart
The quickest way to get [Fedora][FF] up and running is download the one-click
WAR file 
(https://github.com/fcrepo4/fcrepo4/releases/download/fcrepo-4.0.0/fcrepo-webapp-4.0.0-jetty-console.war) 

The current version of [BIBFRAME Catalog][BFC] uses the first 4.0.0 production release
located at (https://github.com/fcrepo4/fcrepo4/releases/download/fcrepo-4.0.0).

#### Starting Fedora 4
From the command-line, change directories to the fedora in bibframe directory.
`cd bibframe-catalog/fedora` (for Windows `cd bibframe-catalog\fedora`) 

1.  Start `java -jar -server -Dfcrepo.modeshape.configuration=file:/path/to/bibframe-catalog/fedora/repository.json fcrepo-webapp-4.0.0-jetty-console.war --headless`

To run Fedora without the BIBFRAME specific Content models:  

1.  Start `java -jar -server fcrepo-webapp-4.0.0-jetty-console.war --headless`



#### Stopping Fedora 4

1.  If the one-click version of [Fedora 4][FF] is being run in the foreground,
    the `ctrl-c` command will close down the running Java process. 


[BFC]: https://github.com/jermnelson/bibframe-catalog
[FF]: http://fedora-commons.org/

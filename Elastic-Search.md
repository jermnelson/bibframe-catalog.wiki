Search functionality for this project's HTML5 views and administrative utilities 
uses [Elastic Search][ES], an open-source Apache foundation full-text search and
analytics technology stack based on Lucene.   

## Administration

### Manual Installation and Set-up

1.  Download the latest version of 
    [Elastic Search](http://www.elasticsearch.org/overview/elkdownloads/)
    Untar or un-zip the file into a temporary location.

1.  Copy the `bin` and `lib` directories into the 
    [BIBFRAME Search and Display Catalog][BFC] `search` directory.

1.  Running [Elastic Search][ES] for the first time will create a `data`
    directory where the BIBFRAME index is stored.

### Starting Elastic Search
From the command-line, change directories to the `cd bibframe-catalog/search/bin`
(or `cd bibframe-catalog\search\bin` on Microsoft Windows) directory.

From Linux or MacOS launch:
`$ ./elasticsearch `

From Windows Command-line:
`elasticsearch.bat`

To run [Elastic Search][ES] in the background, pass the `-d` parameter. 

### Shutting Down Elastic Search
If [Elastic Search][ES] is running in the foreground, doing a `ctrl-c` 
command will send a shut-down signal and you'll be prompted to shut-down
the server.

[BFC]: https://github.com/jermnelson/bibframe-catalog
[ES]: http://www.elasticsearch.org/

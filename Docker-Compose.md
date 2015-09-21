# Running [BIBCAT][BC] and Supporting Applications with Docker Compose
The easiest way to run the [BIBCAT][BC] stack is to use [Docker Compose][DC] to launch a BIBCAT Catalog Docker container that connects to a running [BIBFRAME][BF] [Elasticsearch][ES] Docker container and a Semantic Server made up of an [Tomcat](http://tomcat.apache.org/) application server running [Fedora 4.3][FF] and [Blazegraph][BG] as a [Linked Data Platform](http://www.w3.org/TR/2015/REC-ldp-20150226/) and a triple-store providing a SPARQL endpoint. The Semantic Server offers a light-weight API for automating common 

## Installing
1. Install [Docker](https://docs.docker.com/installation/ubuntulinux/) on your host server. [Bibcat][BC] runs on the [Ubuntu LTS 14.04](http://www.ubuntu.com/server) distribution.
1. Install [Docker Compose][DC].
1. Either clone the [BIBCAT](https://github.com/jermnelson/bibframe-catalog/) git repository or download and extract the latest [zip file](https://github.com/jermnelson/bibframe-catalog/archive/development.zip).

## Running BIBCAT with Empty Semantic Server and Search Index
The quickest way to get [BIBCAT][BC] running on port 80 is to run the following command `docker-compose up` from inside the bibcat directory. This will first download the latest Docker images for [BIBCAT Image](https://hub.docker.com/r/jermnelson/bibcat/), [BIBFRAME Search](https://hub.docker.com/r/jermnelson/bibframe-search/), and [Semantic Server Core](https://hub.docker.com/r/jermnelson/semantic-server-core/) to your host and then launch four Docker containers. up the following ports
 

[BC]: http://bibcat.org
[BF]: http://bibframe.org/
[BG]: https://www.blazegraph.com/
[DC]: https://docs.docker.com/compose/
[ES]: https://www.elastic.co/products/elasticsearch
[FF]: http://fedora-commons.org/
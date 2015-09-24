# Running [BIBCAT][BC] and Supporting Applications with Docker Compose
The easiest way to run the [BIBCAT][BC] stack is to use [Docker Compose][DC] to launch a BIBCAT Catalog Docker container that connects to a running [BIBFRAME][BF] [Elasticsearch][ES] Docker container and a Semantic Server made up of an [Tomcat](http://tomcat.apache.org/) application server running [Fedora 4.3][FF] and [Blazegraph][BG] as a [Linked Data Platform](http://www.w3.org/TR/2015/REC-ldp-20150226/) and a triple-store providing a SPARQL endpoint. All of the default settings can be adjusted by customizing the [docker-compose.yml](https://github.com/jermnelson/bibframe-catalog/blob/development/docker-compose.yml) YAML file

## Installing
1. Install [Docker](https://docs.docker.com/installation/ubuntulinux/) on your host server. [Bibcat][BC] runs on the [Ubuntu LTS 14.04](http://www.ubuntu.com/server) distribution.
1. Install [Docker Compose][DC].
1. Either clone the [BIBCAT](https://github.com/jermnelson/bibframe-catalog/) git repository or download and extract the latest [zip file](https://github.com/jermnelson/bibframe-catalog/archive/development.zip).

## Running BIBCAT with Empty Semantic Server and Search Index
1. Navigate to the main directory of the extracted file from step 3 above.
1. Run the following command line `sudo docker-compose up` This will execute the docker-compose.yml file.

This is the quickest way to get [BIBCAT][BC] running on port 80. This will download the latest Docker images for [BIBCAT Image](https://hub.docker.com/r/jermnelson/bibcat/), [BIBFRAME Search](https://hub.docker.com/r/jermnelson/bibframe-search/), and [Semantic Server Core](https://hub.docker.com/r/jermnelson/semantic-server-core/) to your host and then launches three containers with the following services on these host ports:
* Webserver [nginx](http://nginx.org/en/) on port 80 using [Flask]() micro web framework as middle-ware.
* [Fedora 4][FF] accessible through Tomcat at [http://localhost:8080/fedora](http://localhost:8080/fedora) . This Docker container saves its data to a mounted volume on the Docker daemon host at `/opt/semantic_server/fcrepo4-data`.
* [Blazegraph][BG] accessible through Tomcat at [http://localhost:8080/bigdata](http://localhost:8080/bigdata), SPARQL endpoint is available at [http://localhost:8080/bigdata/sparql](http//:localhost:8080/bigdata/sparql). Blazegraph saves it data to a mounted volume on the Docker daemon at `/opt/semantic_server/blazegraph`.
* [Elasticsearch 1.7][ES]  running on [http:localhost:9200](http:localhost:9200) with the search index located on a mounted volume on the Docker daemon at `/opt/elasticsearch/data`.
 
Running an empty Bibcat instance is useful for testing and for a quick and small local catalog and digital repository. 

## Running BIBCAT with Library of Congress *Mark Twain* and *Bible* Sample Set
To run [BIBCAT][BC] with a working sample set of converted MARC21 to BIBFRAME RDF graphs using the Library of Congress [marc2bibframe](https://github.com/lcnetdev/marc2bibframe) converter, follow these directions before running `sudo docker-compose up` command:

1. Download the gzipped tar file [loc-search-2015-06-03.tgz](https://drive.google.com/file/d/0B_w6vMpHL8o_MFA3VExIRkljNEU/view?usp=sharing)
1. Extract the zip file to a local directory: `tar xvf loc-search-2015-06-03.tgz` which should create a new **search** directory.
1. Move the `search/data` directory to the `/opt/elasticsearch/data` directory on your Docker host
1. Change directories to the main BIBCAT directory and then run `sudo docker-compose up`

[BC]: http://bibcat.org
[BF]: http://bibframe.org/
[BG]: https://www.blazegraph.com/
[DC]: https://docs.docker.com/compose/
[ES]: https://www.elastic.co/products/elasticsearch
[FF]: http://fedora-commons.org/
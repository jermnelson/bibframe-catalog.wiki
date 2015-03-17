# BIBCAT - Source Deployment
If you are interested in developing or customizing your instance of BIBCAT,
the best option is to use follow these directions for running BIBCAT from
source code-repository.

## Installing BIBCAT and BIBFRAME Datastore from source

1.  Clone the [BIBFRAME Catalog](https://github.com/jermnelson/bibframe-catalog) 
    project to a local directory.

1.  Clone [BIBFRAME Datastore](https://github.com/jermnelson/BIBFRAME-Datastore.git)
    to second, local directory and following 
    [these directions](https://github.com/jermnelson/BIBFRAME-Datastore/wiki/Installing) to 
    download Fedora, Elasticsearch, and Fuseki.
    


## Running BIBCAT
To run BIBCAT from the command-line in *development* mode, run the following command:
`python runserver.py` which will run BIBCAT on port 8000 with debug enabled for Flask.

For running BIBCAT in *production*, [uwsgi](https://uwsgi-docs.readthedocs.org/en/latest/)
is used to create a socket that requests are forwarded to from your webserver 
([nginx](http://wiki.nginx.org/Main) is used in development and on the 
[official demo](http://bibcat.org) for the project).

`uwsgi -s /tmp/uwsgi.sock -w catalog:app --chmod-socket=666 &`




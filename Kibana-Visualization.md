# Kibana Visualization
The current [BIBCAT][BC] pilot is paired with a separate running [Digital Ocean](https://www.digitalocean.com/) droplet running a [Docker](https://www.docker.com) [Kibana][KIBANA] container is available at [http://104.131.39.41:5601](http://104.131.39.41:5601).

## Current Implementation

## Future Directions
We want to start capturing and indexing [BIBCAT][BC] [Elasticsearch][ES] query logs into a separate Elasticasearch index that also includes a copy of the production BIBCAT search index.

[BC]: http://bibcat.org/
[ES]: https://www.elastic.co/products/elasticsearch
[KIBANA]: https://www.elastic.co/products/kibana

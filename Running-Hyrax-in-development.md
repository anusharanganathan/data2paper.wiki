1. Spin up the servers Hyrax needs
```
bin/rails hydra:server
```

2. You can Run (Start and stop) each of the services individually.
   * Recommend using screen
   * To start Fedora ```fcrepo_wrapper```
   * To start Solr ```solr_wrapper```
   * To start the rails server ```Bundle exec rails s```

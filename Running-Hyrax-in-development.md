You can Run (Start and stop) each of the services individually.

Recommend using screen to run all of the services in development mode interactively

## Fedora
To start Fedora from the console (using the Fedora packaged with Hyrax)
```
cd ~/data2paper
fcrepo_wrapper
```
_Note: If the application has [[Fedora 4 Installed|Install Fedora 4.7.1]] and [[integrated|Integrate Production Fedora 4 installation with Hyrax]], you do not need to start Fedora 4 in screen_

## Fedora test
To start Fedora from the console (using the Fedora packaged with Hyrax) for test environment
```
fcrepo_wrapper -v --config config/fcrepo_wrapper_test.yml
```

## Solr
To start Solr from the console (using the Solr packaged with Hyrax)
```
cd ~/data2paper
solr_wrapper
```
_Note: If the application has [[Solr Installed|Install Solr 5.x]] and [[integrated|Integrate Production Solr installation with Hyrax]], you do not need to start Solr in screen_

## Solr test
To start Solr from the console (using the Solr packaged with Hyrax) for test environment
```
solr_wrapper -v --config config/solr_wrapper_test.yml
```

## Rails server
To start the rails server from the console
```
cd ~/data2paper
bundle exec rails s
```
_Note: If the application is configured for [[Running Rails app with Puma and Nginx with SSL certificate]], you do not need to start the rails server in screen_

## Sidekiq
```
cd ~/data2paper
sidekiq
```
__Note__ This may require bundle exec depending on how you use Ruby


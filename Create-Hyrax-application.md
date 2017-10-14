Steps to create a Hyrax application for data2paper phase 4, with the aim of upgrading the application from Sufia to Hyrax.

1. [Create a Linux virtual machine with the Azure portal](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal)
   * 4 cores, 16 GB RAM, OS: Ubuntu 16.04
   * Open port 80

2. [Create a new user for the application](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) called _appuser_ and ssh as that user

3. [Install Ruby on Rails with rbenv](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-16-04)
   * Installed Ruby 2.4.2 ```rbenv install 2.4.2```
   * Rails 5.1.4 (Did not run ```echo "gem: --no-document" > ~/.gemrc``` as I didn't want to skip the docs)
   * Node.js for javascript runtime

4. Install [Hyrax pre-requisites](https://github.com/samvera/hyrax/#prerequisites)
   1. Solr version >= 5.x 
      * [Install Solr 5.5.4](https://www.digitalocean.com/community/tutorials/how-to-install-solr-5-2-1-on-ubuntu-14-04)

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
   __NOTE: Solr and Fedora are not needed for dev mode.__ 
   1. [Solr version >= 5.x](https://github.com/anusharanganathan/data2paper/wiki/Install-Solr-5.x)
   2. [Fedora version >= 4.5.1](https://github.com/anusharanganathan/data2paper/wiki/Install-Fedora-4.7.1)
   3. Install Redis ```sudo apt-get install redis-server && sudo systemctl enable redis-server.service```
   4. Install Sqlite ``` sudo apt-get install sqlite3 libsqlite3-dev```
   5. Install Fits
      - Download Fits
        ```
        cd /home/appuser 
        wget http://projects.iq.harvard.edu/files/fits/files/fits-1.0.5.zip
        unzip fits-1.0.5.zip
        ```
      - Make fits.sh an executable 
        ```
        cd fits-1.0.5/
        chmod a+x fits.sh
        ```
      - Test fits.sh -h return a value 
        ```
        ./fits.sh -h
        ```
      - Add full path for fits.sh to $PATH
        Add the full path for fits.sh to $PATH
        ```
        PATH=/home/appuser/fits-1.0.5/fits.sh:$PATH
        ```
        Add this to the file ~/.profile
        ```
        vim ~/.profile
        ```
        After modifications, my path in the looks like
        ```
        PATH="$HOME/bin:$HOME/.local/bin:$PATH:$HOME/fits-1.0.5/fits.sh"
        ```
      - Also modify config/initializers/hyrax.rb and set the full path for fits in it
        ```
        config.fits_path = "/home/appuser/fits-1.0.5/fits.sh"
        ```
   6. Install Libre office for derivtaives    
        If ```which soffice``` returns a path, you're done. if not,install libre office    
        ```
        sudo apt install libreoffice-common
        ```
        Test ```which soffice``` returns a path
5. Generate the rails app
```rails _5.1.4_ new data2paper -m https://raw.githubusercontent.com/samvera/hyrax/v2.0.0.rc1/template.rb```

6. Fetch Solr, Fedora and start the application
```
bundle exec rails hydra:server
```
7. [Install and configure Sidekiq](https://github.com/samvera/hyrax/wiki/Using-Sidekiq-with-Hyrax/7ba419c98b744c0f6db10aa055d7beedd41625bf)
   * Restart the rails server (or puma service) and then visit [/sidekiq](http://localhost/sidekiq) to see the Sidekiq web app

8. See [[Running Hyrax in development]] to run the application

Next [Configure SSL certificate using Lets Encrypt with NGinx](https://github.com/anusharanganathan/data2paper/wiki/Running-Rails-app-with-Puma-and-Nginx-with-SSL-certificate)
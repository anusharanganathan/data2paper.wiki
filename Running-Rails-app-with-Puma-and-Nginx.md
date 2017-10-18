Reference:    
    [https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-puma-and-nginx-on-ubuntu-14-04]()    
    [https://stackoverflow.com/questions/42217660/cannot-run-puma-upstart-script-on-ubuntu-16-04]()    
    [https://github.com/puma/puma/blob/master/docs/systemd.md]()    

## Install rbenv-vars Plugin
```
cd ~/.rbenv/plugins
git clone https://github.com/sstephenson/rbenv-vars.git
```
Create a rake secret
```
cd ~/data2paper
rake secret
```
Copy the secret key that is generated, then open the .rbenv-vars and paste it in there
```
vim .rbenv-vars
```
Add the line to the file, save and exit
```
SECRET_KEY_BASE=your_generated_secret_which_you_copied
```


### Add the file .rbenv-vars to .gitignore
```
vim .gitignore
```
Add the line to the file, save and exit
```
.rbenv-vars
```

## Configure Puma
__Note: Puma is already installed in Hyrax__
See [https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-puma-and-nginx-on-ubuntu-14-04#configure-puma]()

The configuration file after all the changes, looks like [https://github.com/anusharanganathan/data2paper/blob/hyrax/config/puma.rb]()

Create the shared directories mentioned in the puma config
```
cd ~/data2paper
mkdir -p shared/pids shared/sockets shared/log
```

## Create systemd scripts and enable the service
copy the files ~/data2paper/docs/puma.service and ~/data2paper/docs/puma.sock to /etc/systemd/system/ 
```
sudo cp docs/puma* /etc/systemd/system/ 
```

After installing or making changes to either puma.socket or puma.service, reload the systemctl daemon
```
sudo systemctl daemon-reload
```

Enable both socket and service so they start on boot.  
```
sudo systemctl enable puma.socket puma.service
```

Initial start up. The Requires directive in puma.service ensures the socket is started before the service.
```
sudo systemctl start puma.socket puma.service
```

Check status of both socket and service.
```
sudo systemctl status puma.socket puma.service
```

Visit the web page http://data2paper_dev_ip_address

## Add a DNS entry to the VM (for example dev.data2paper.org)

1. Get the public IP address from the Azure portal. 

2. Visit Google domains and add a custom resource record for the data2paper domain.    
For example `dev    A    1h    52.166.126.144`

3. Edit the site in Ngnix, add the server name, save and exit    
```sudo vim /etc/nginx/sites-enabled/data2paper```    
Replace the line `server_name localhost;` with `server_name dev.data2paper.org;`    

4. Restart Nginx    
```sudo systemctl restart nginx.service```

5. Visit http://dev.data2paper.org and test that the page is being served

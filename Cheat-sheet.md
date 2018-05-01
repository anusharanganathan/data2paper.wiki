To re-index all items from the rails console
```
ActiveFedora::Base.reindex_everything
```
Whenever you install a new version of Ruby or a gem that provides commands, like Rails does, you should run:
```
rbenv rehash
```
**Puma**    
Rails restart enabled with puma
```
rails restart
```
To restart puma
```
sudo systemctl restart puma.socket puma.service
```

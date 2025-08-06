## Downloading files from mounted remote folder

Files from sites/default/files folder:  
```sh
platform mount:download -m web/sites/default/files --target=web/sites/default/files
```

When `drush cpull` does not work and fails with next error

```sh
./vendor/bin/drush cpull @site-aliases.some-site.master @self

...

  In RsyncCommands.php line 83:                                                                                                                                
                                                                                                                                                               
    [Exception]                                                                                                                                                
    Could not rsync from some-site.platform.sh                                                                                
    :/app/drush-backups/config-import-export/20250806115556/ to ~/pr                                                                                
    ojects/some-site/config_sync 

...
```

This means that config is exported on remote in `/app/drush-backups/config-import-export/20250806115556/` but rsync failed. We can copy exproted configs manualy like this

```sh
platform mount:download -m drush-backups --target=drush-backups
cp drush-backups/config-import-export/20250806115556/ config_sync
ddev drush cim
rm -rf drush-backups
```

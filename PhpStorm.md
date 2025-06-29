## Make it faster

- Go to 'Help > Edit Custom VM Options...' enter
  ```
  -Xms512m
  -Xmx2048m
  -XX:ReservedCodeCacheSize=512m
  -XX:+UseG1GC
  -XX:+UseStringDeduplication
  -Djava.net.preferIPv4Stack=true
  -Dawt.useSystemAAFontSettings=lcd
  -Dsun.java2d.renderer=sun.java2d.marlin.MarlinRenderingEngine
  -Dawt.java2d.opengl=true
  ```

- Go to 'Settings > Plugins' and disable all plugins you do not use.

- Go to 'Settings > PHP > Composer', disable 'Check for available package updates', disable 'Show composer.hson top panel with quick actions'

- Go to 'Settings > Directories' and in 'Exclude files' input fields add next pattern `.ddev;.platform;.tmp_staging;_www;*.sql;*.map;node_modules;files`. **NOTE** that sadly this needs to be done per project :(  
  As alternative, because you probably have all this in .gitignore, go to 'Settings > Version Control > Git', enable 'Automatically exclude ignored directories from indexing'

Restart PhpStorm.

Resources
- https://stackoverflow.com/questions/23842924/phpstorm-very-slow-and-sluggish-on-netbook-optimize-ide-for-responsiveness
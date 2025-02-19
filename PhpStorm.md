## Make it faster

- Go to 'Help > Edit Custom VM Options...' enter
  ```
  -Xmx4096m
  -Djava.net.preferIPv4Stack=true
  -Dawt.useSystemAAFontSettings=lcd
  -Dsun.java2d.renderer=sun.java2d.marlin.MarlinRenderingEngine
  -Dawt.java2d.opengl=true
  ```

- Go to 'Settings > PHP > Composer', disable 'Check for available package updates', disable 'Show composer.hson top panel with quick actions'

- Go to 'Settings > Directories' and in 'Exclude files' input fields add next pattern `.ddev;.platform;.tmp_staging;_www;*.sql,*.map`. **NOTE** that sadly this needs to be done per project :(

Restart PhpStorm.

Resources
- https://stackoverflow.com/questions/23842924/phpstorm-very-slow-and-sluggish-on-netbook-optimize-ide-for-responsiveness
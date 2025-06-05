## Access DDEV project from other hosts in local network without additional software

Usefull if you do not use ngrok, or seting up local proxy server.

- Edit `.ddev/config.yaml` and add next lines
  ```
  host_webserver_port: 8080
  host_https_port: 8443
  bind_all_interfaces: true
  ```
  Where 8080 abd 8443 needs to be a free port - use what ever you want that is not already used.
- Restart ddev `ddev restart`
- Alternative to previous step is to just execute `ddev config --host-webserver-port=8080 --host_https_port=8443 --bind-all-interfaces`.
- Figure your local IP address `hostname -I`.
- Make sure you disabled firewall or open port you setup for ddev.
- Access your ddev web project from other local machine like http://your-ip:8080 or https://your-ip:8443

Resources:
- https://stackoverflow.com/a/78892039
- https://ddev.readthedocs.io/en/stable/users/topics/sharing/#exposing-a-host-port-and-providing-a-direct-url
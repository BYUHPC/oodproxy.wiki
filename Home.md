Code is broken up into various directories for the various components:
- `client` - code for desktop/laptops to launch the VNC/RDP client program
- `compute_node/spank_oodproxy` - Slurm SPANK plugin to generate TLS certs and create `allowed_destinations` (see [https://github.com/BYUHPC/oodproxy/wiki/spank_oodproxy](https://github.com/BYUHPC/oodproxy/wiki/spank_oodproxy))
- `ood_web` - code and configs to be run from the main OnDemand web server(s) (Apache)
- `proxy_server` - the OODProxy server setup itself
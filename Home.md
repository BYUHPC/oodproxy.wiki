Code is broken up into various directories for the various components:
- `client` - code for desktop/laptops to launch the VNC/RDP client program
- `compute_node/spank_oodproxy` - Slurm SPANK plugin to generate TLS certs and create `allowed_destinations` (see [https://github.com/BYUHPC/oodproxy/wiki/spank_oodproxy](https://github.com/BYUHPC/oodproxy/wiki/spank_oodproxy))
- `ood_web` - code and configs to be run from the main OnDemand web server(s) (Apache)
- `proxy_server` - the OODProxy server setup itself

Relevant diagrams:
![Overview](https://github.com/user-attachments/assets/b4722d44-1236-49a5-915a-1b1ea135fca4)

![Workflow](https://github.com/user-attachments/assets/b7947c6f-b5d0-4306-b5e0-ddb357a31921)

![Apache Reverse Proxy](https://github.com/user-attachments/assets/56fafeb5-0f97-4a5e-8669-bf82d3784734)
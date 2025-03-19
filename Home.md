Code is broken up into various directories for the various components:
- `client` - code for desktop/laptops to launch the VNC/RDP client program
- `compute_node/spank_oodproxy` - Slurm SPANK plugin to generate TLS certs and create `allowed_destinations` (see [https://github.com/BYUHPC/oodproxy/wiki/spank_oodproxy](https://github.com/BYUHPC/oodproxy/wiki/spank_oodproxy))
- `ood_web` - code and configs to be run from the main OnDemand web server(s) (Apache)
- `proxy_server` - the OODProxy server setup itself

Presentation at Global Open OnDemand Conference 2025:
- [Google Slides](https://docs.google.com/presentation/d/1wJRPr30OO8qhHPfV76XMBSPA21qJKvwzHNUdRWFPGY8/edit?usp=sharing)
- Video will be linked as soon as it's posted by GOOD

Relevant diagrams:
![Overview](https://github.com/user-attachments/assets/b4722d44-1236-49a5-915a-1b1ea135fca4)

![Workflow](https://github.com/user-attachments/assets/b7947c6f-b5d0-4306-b5e0-ddb357a31921)

![Apache Reverse Proxy](https://github.com/user-attachments/assets/56fafeb5-0f97-4a5e-8669-bf82d3784734)

Demo:
![VNC Direct Demo](https://github.com/user-attachments/assets/87d515d4-960e-436a-a511-392a0b583cba)

This video is real time with no cuts, it's not sped up, and it was recorded on a 4K screen at 4K but converted to a 15 FPS animated GIF. I.e. it's even better performance in real life.

You can even remove one of the clicks by selecting "Always Open Similar Files" in the right click menu of the downloads list in the Firefox interface or "Always open files of this type" in Chrome.
# Accessing Desktops via Open OnDemand

Open OnDemand allows users to access Linux or Windows desktops through the web without needing to install any software. However, **if you want to connect directly from your local computer** using VNC or RDP, you'll need to install a few additional tools.

## Table of Contents

- [Linux Installation](#linux-installation)
- [Windows Installation](#windows-installation)
  - [Installing Stunnel](#installing-stunnel)
  - [Installing TurboVNC](#installing-turbovnc)
  - [Installing the oodproxybyu Client](#installing-the-oodproxybyu-client)
- [Using the oodproxybyu Client](#using-the-oodproxybyu-client)

---

## Linux Installation

> **Coming soon...**

---

## Windows Installation

To access VNC or RDP desktops directly from Windows, install the following:

- [Stunnel for Windows](#installing-stunnel)
- [TurboVNC](#installing-turbovnc)
- [oodproxybyu Client](#installing-the-oodproxybyu-client)

---

### Installing Stunnel

Stunnel is used to establish a secure encrypted connection to the HPC cluster.

1. Download the installer from the [Stunnel Downloads Page](https://www.stunnel.org/downloads.html).
   - Look for a file named like `stunnel-latest-win64-installer.exe`.
2. Run the installer.
3. During installation, a prompt may ask for certificate details:
```
Country Name (2 letter code) [PL]:
```
- You can simply hit **Enter** repeatedly or close the prompt, as this certificate will not be used.
4. Choose whether to install for **all users (admin privileges)** or **just the current user**.

---

### Installing TurboVNC

TurboVNC is the VNC client used to connect to Linux desktops.

1. Download TurboVNC from the [TurboVNC Releases](https://github.com/TurboVNC/turbovnc/releases).
- The file name will look like `TurboVNC-<version>.exe`.
2. Run the installer.
- Installation requires **administrator privileges**.
- Follow the standard installer prompts.

---

### Installing the oodproxybyu Client

The oodproxybyu client downloads a configuration file from the Open OnDemand server and launches a secure connection using VNC or RDP.

1. Download the client from the [BYU HPC GitHub Repo](https://github.com/BYUHPC/oodproxy/blob/main/client/windows/ood_proxy_byu_setup.exe) by  clicking the download button as highlighted here in red:
![github_highlighted_download](https://github.com/user-attachments/assets/7222effc-395e-4b21-b197-f2754b809cda)
2. Double-click the installer.
- Ensure **Stunnel** and **TurboVNC** are already installed.
- The installation is quick and straightforward.

---

## Using the oodproxybyu Client

Once installed, follow these steps to use the oodproxybyu client:

1. Launch a desktop job (Linux or Windows) through your HPC cluster’s Open OnDemand interface.
- The job must be configured to work with the **oodproxybyu-enabled proxy**.
2. You will see an Open OnDemand job card similar to the following:

![rdp_card](https://github.com/user-attachments/assets/a2235dfa-f614-495a-8aa7-6eed5319fa42)


3. Click the **“VNC”** or **“RDP”** button on the card as highlighted here in red.
4. Your browser will download a `.oodproxybyu` config file.
5. Click the downloaded config file in your browser’s download menu as highlighted in red below.

![oodproxybyu_download](https://github.com/user-attachments/assets/906bc217-f456-4b9e-8bb3-791899c1533f)

6. The oodproxybyu client will:
- Create a secure encrypted tunnel.
- Launch TurboVNC or your system's RDP client.
- Connect you directly to your desktop session.



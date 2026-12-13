# noomr

See the network you're on in 3D: your devices, who talks to whom, and what's reaching in from outside.

**Mac or Linux**, paste into Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/galahaddad/noomr-dl/main/noomr-install.sh | bash
```

**Windows**, paste into PowerShell:

```powershell
irm https://raw.githubusercontent.com/galahaddad/noomr-dl/main/noomr-install.ps1 | iex
```

It installs into your home folder, asks for your password once (to listen to network traffic), and opens the view in your browser. After that, just type `noomr`. It updates itself. `noomr --uninstall` removes it.

Only use noomr on networks you own or have permission to test.

This repo only holds the installers; noomr's source lives elsewhere.

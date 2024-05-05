Welcome to the common-ctf wiki!

## General Links (to be grouped)
* [Rot13](https://rot13.com/)
* [ASCII Table](https://www.asciitable.com/)
* [Extended Euclidian Algo](https://planetcalc.com/3298/)
* [Integer Factorisation](https://www.alpertron.com.ar/ECM.HTM)
* [Forensics information](https://trailofbits.github.io/ctf/forensics/)
* [Python3 unicode bytes vs string](https://betterprogramming.pub/strings-unicode-and-bytes-in-python-3-everything-you-always-wanted-to-know-27dc02ff2686)
* [Command line commands - multi-OS](https://ss64.com/)
* [Living off the land - Windows OS](https://lolbas-project.github.io/)
* [Payloads and lots of tools](https://github.com/swisskyrepo/PayloadsAllTheThings)
* [Reverse Shell cheat sheet](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Methodology%20and%20Resources/Reverse%20Shell%20Cheatsheet.md)
* [Website for MD5 hash cracking (lookup, non-salted)](https://crackstation.net/)
* [RSA CTF tool] (https://github.com/RsaCtfTool/RsaCtfTool)



## Tools
* [Cyberchef](https://gchq.github.io/CyberChef/)

## Learning Platforms
* [OTW Wargames](https://overthewire.org/wargames/)
* [TryHackMe](https://tryhackme.com/dashboard)
* [picoCTF](https://www.picoctf.org/)

## Binary Exploitation
* [C calling conventions](https://wiki.osdev.org/Calling_Conventions)
* [x86 calling conventions](https://en.wikipedia.org/wiki/X86_calling_conventions)
* [Reverse Engineering cracks](https://crackmes.one/)
* [Intel Software Development Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
* [x86 Instruction Set reference](https://kernfunny.org/x86/)
* [Exploit education](https://exploit.education/)
* [VX Underground - !!take care here!!](https://www.vx-underground.org/index.html)

## Terminal oh-my-zsh instructions
* Install Windows Terminal via the Windows Store or use any terminal on Linux
* Install zsh via `sudo apt install zsh`
* Install curl via `sudo apt install curl`
* Install git via `sudo apt install git`
* Install oh-my-zsh via `sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`
* Or use wget `sh -c "$(wget -O- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`
* Set theme in `.zshrc` to "refined"
* When using agnoster theme add fonts - `sudo apt install fonts-powerline`
* Set default shell for user via `chsh -s $(which zsh)`
* [See for instance this site for more detail (not the best one)](https://dong-xia.medium.com/installing-and-setting-up-oh-my-zsh-terminal-on-windows-9d7320dd9354)

## VSCode setup instructions
* Python extension - extension ID: ms-python.python
* WSL remote extension - extension ID: ms-vscode-remote.remote-wsl
* Start Code from WSL in current folder - `code .`
* Find local Windows 'folder' in WSL - `explorer.exe .`
* Add GIT to WSL - Ubuntu: `sudo apt install git-all`

## Nessus start
* /bin/systemctl start nessusd.service
* https://localhost/8834
* logon local

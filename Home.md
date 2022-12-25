
![banner](https://user-images.githubusercontent.com/109678331/209453578-c0ca5ef6-a167-460b-869f-b4c268f95427.png)

## Introduction
As a pentester, a handy environment for testing purposes is key. I decided to dive into the creation of a laboratory in a similar way as [GOAD (Game of Active Directory)](https://github.com/Orange-Cyberdefense/GOAD) was made. Since I wanted to customize as much as possible what I wanted to test, I decided to create breakingbAD for that matter.

Do note that only Windows machines with Active Directory are used within the laboratory.

### How does it work?
Briefly, virtual machines are created with minimal configurations. The main goal after that is to configure them to have the necessary dependencies for the vulnerabilities to be added smoothly. This is what I call a "base build".

Once the base build is setup, machines are ready to receive vulnerabilities, either one by one or all at once. Adding vulnerabilities is not necessary, you may just want to have the necessary Active Directory dependencies (ADDS, ADCS...) to test your own stuff. This idea of building a base independently was motivated by the need to have a plateform that is ready in a fast way.

For each vulnerability, you'll have 3 possibilities.

**Enable**

Enable the vulnerability (installing or creating what it needs to work).

**Disable**

Disable the vulnerability (uninstalling or removing what it needs to not work anymore).

**Trigger**

Trigger a reaction for the vulnerability to manifest itself (for example a network request using a protocol like LLMNR).

### What are the technologies used?
The laboratory make use of Python, Vagrant, Ansible and VirtualBox.

## Content
### Installation
See [installation](https://github.com/KenjiEndo15/breakingbAD/wiki/Installation).

### Launching the laboratory
See [launch](https://github.com/KenjiEndo15/breakingbAD/wiki/Launch).

### Understanding and running the vulnerabilities
See [vulnerabilities](https://github.com/KenjiEndo15/breakingbAD/wiki/Vulnerabilities).

### Inventory
See [inventory](https://github.com/KenjiEndo15/breakingbAD/wiki/Inventory).
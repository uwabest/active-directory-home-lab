# Active Directory Home Lab: Windows Server 2022

A hands-on lab where I built a Windows domain in VMware Workstation and used it to manage users' file access, desktops and operating system deployment.

## Lab environment

| Component | Detail |
|---|---|
| Hypervisor | VMware Workstation |
| Server | Windows Server 2022 Datacenter |
| Domain | `Emmy-link.com` |
| Server IP | `192.168.10.10` |
| Clients | Windows 10 and Windows 11 VMs |
| Tools | AD DS, DNS, DHCP, Group Policy, SMB shares, Windows Admin Center, WDS, MDT, Windows ADK |

## Contents

1. [Setting up the domain](#1-setting-up-the-domain)
2. [Configuring DHCP](#2-configuring-dhcp)
3. [Joining a computer to the domain](#3-joining-a-computer-to-the-domain)
4. [Group Policy: desktop control and restrictions](#4-group-policy-desktop-control-and-restrictions)
5. [File shares](#5-file-shares)
6. [Drive mapping and folder redirection](#6-drive-mapping-and-folder-redirection)
7. [Remote management with Windows Admin Center](#7-remote-management-with-windows-admin-center)
8. [OS deployment with WDS (Windows 10)](#8-os-deployment-with-wds-windows-10)
9. [Automated deployment with MDT (Windows 11)](#9-automated-deployment-with-mdt-windows-11)

## 1. Setting up the domain

I set up the `Emmy-link.com` domain on Windows Server 2022.

### Step 1: Signing in to the domain as `EMMY-LINK\Administrator`

I signed in as `EMMY-LINK\Administrator`. The domain prefix shows that this is a domain account, not a local one.

![domain sign in](images/01-domain-sign-in.png)

## 2. Configuring DHCP

I added the DHCP Server role to the server.

### Step 2: Installing the DHCP Server role

I added the DHCP Server role, the service that hands out IP addresses to computers on a network.

![dhcp install](images/02-dhcp-install.png)

## 3. Joining a computer to the domain

A Windows 11 client (`WDS-PC1`) being joined to `Emmy-link.com`.

### Step 3: Domain join with administrator credentials

On `WDS-PC1`, I entered the domain `Emmy-link.com` and administrator credentials to join it to the domain.

![domain join](images/41-domain-join.png)

## 4. Group Policy: desktop control and restrictions

I used GPOs to standardise the desktop and restrict what users can do.

### Step 4: Setting a desktop wallpaper from a network share

I enabled the Desktop Wallpaper policy and pointed it to an image in a hidden network share.

![wallpaper gpo](images/42-wallpaper-gpo.png)

### Step 5: Custom wallpaper on the Windows 10 client

The Windows 10 client shows the custom wallpaper.

![wallpaper applied](images/43-wallpaper-applied.png)

### Step 6: Hiding all desktop items

I enabled "Hide and disable all items on the desktop" to remove desktop icons.

![hide desktop items](images/44-hide-desktop-items.png)

### Step 7: Start menu policy settings

In the Start Menu and Taskbar policies, I selected the setting that removes the All Programs list.

![start menu gpo](images/45-start-menu-gpo.png)

### Step 8: Client view: no power options available

On the client, the Start menu reports that no power options are available.

![power options removed](images/46-power-options-removed.png)

### Step 9: Client view: sign-in method not allowed

A sign-in attempt was refused with the message that this sign-in method is not allowed.

![sign in blocked](images/47-sign-in-blocked.png)

### Step 10: Client view: action blocked by policy

An action on the client was cancelled with a restrictions message telling the user to contact the administrator.

![restriction message](images/48-restriction-message.png)

### Step 11: Creating an AppLocker deny rule for an executable

I began an AppLocker executable rule set to Deny for Everyone. AppLocker controls which programs are allowed to run.

![applocker rule](images/49-applocker-rule.png)

## 5. File shares

I created departmental SMB shares for IT and HR, plus a hidden share for folder redirection.

### Step 12: SMB share created successfully

Using the New Share Wizard, I created an SMB share and set its permissions. A share lets users reach a server folder over the network.

![share created](images/03-share-created.png)

### Step 13: `IT-SHARE`, `HR-SHARE` and `Folder-Redirection$` in Server Manager

Server Manager lists my shares: `IT-SHARE`, `HR-SHARE` and `Folder-Redirection$`. The `$` hides a share from normal network browsing.

![shares list](images/04-shares-list.png)

## 6. Drive mapping and folder redirection

A Group Policy Preference maps the IT drive, using item-level targeting so only members of `IT_USERS` receive it. A separate GPO handles folder redirection for the `ADMIN` OU.

### Step 14: The `IT_FOLDER` GPO

I opened a Group Policy Object (GPO) named `IT_FOLDER`. A GPO applies settings to users or computers from one central place.

![it folder gpo](images/05-it-folder-gpo.png)

### Step 15: Drive Maps preference

Under User Configuration > Preferences > Windows Settings, I opened Drive Maps to set up the mapped drive.

![drive maps](images/06-drive-maps.png)

### Step 16: Enabling item-level targeting

On the Common tab, I turned on item-level targeting, which limits a setting to the people who meet a condition.

![item level targeting](images/07-item-level-targeting.png)

### Step 17: Selecting the `IT_USERS` group

I chose the `IT_USERS` security group as that condition.

![select group](images/08-select-group.png)

### Step 18: Targeting rule: user is a member of `IT_USERS`

The rule now reads that the user must be a member of `IT_USERS`, so other users do not get the drive.

![targeting rule](images/09-targeting-rule.png)

### Step 19: Result: `IT_DRIVE` appears on the Windows 11 client

On the Windows 11 client, `IT_DRIVE` appears under Network locations. This confirms the mapping works.

![drive mapped](images/10-drive-mapped.png)

### Step 20: Folder redirection GPO linked to the `ADMIN` OU

I linked a folder redirection GPO to the `ADMIN` OU. Folder redirection stores users' folders on the server instead of on one PC.

![folder redirection gpo](images/11-folder-redirection-gpo.png)

## 7. Remote management with Windows Admin Center

I installed Windows Admin Center to manage the server from a browser.

### Step 21: Setup wizard

I started the Windows Admin Center installer. This tool manages servers from a web browser.

![wac setup](images/12-wac-setup.png)

### Step 22: Installation in progress

The setup extracted and installed the files as a Windows service.

![wac installing](images/13-wac-installing.png)

### Step 23: Web sign-in

I opened the web address of the server and reached the sign-in page.

![wac sign in](images/14-wac-sign-in.png)

### Step 24: Server added as a connection

After signing in, the server appeared in the list of connections.

![wac connections](images/15-wac-connections.png)

### Step 25: Server overview

The overview page shows the server's domain, operating system, memory, disk space and uptime.

![wac overview](images/16-wac-overview.png)

## 8. OS deployment with WDS (Windows 10)

I used Windows Deployment Services to install Windows 10 over the network (PXE boot).

### Step 26: Selecting the WDS role services

In Add Roles and Features, I selected Windows Deployment Services (WDS) with its Deployment and Transport Server components.

![wds role](images/17-wds-role.png)

### Step 27: Installing WDS

I installed the role. WDS lets computers install Windows over the network.

![wds install](images/18-wds-install.png)

### Step 28: Windows 10 install images added

I added four Windows 10 install images, all showing as online.

![wds images](images/19-wds-images.png)

### Step 29: Client loading `boot.wim` from the server

A client booted from the network (PXE) and downloaded `boot.wim` from the server at `192.168.10.10`.

![wds pxe boot](images/20-wds-pxe-boot.png)

### Step 30: Windows Setup through WDS

Windows Setup started through WDS, with no DVD or USB drive.

![wds setup](images/21-wds-setup.png)

### Step 31: Authenticating to the deployment server

The client asked for domain credentials before continuing with the installation.

![wds credentials](images/22-wds-credentials.png)

## 9. Automated deployment with MDT (Windows 11)

I added the Windows ADK, the WinPE add-on and Microsoft Deployment Toolkit, then built a task sequence that installs Windows 11 with 7-Zip.

### Step 32: MDT installed

I installed Microsoft Deployment Toolkit (MDT), which automates Windows deployment.

![mdt installed](images/23-mdt-installed.png)

### Step 33: Windows ADK setup

I installed the Windows Assessment and Deployment Kit (ADK), which provides the deployment tools MDT relies on.

![adk setup](images/24-adk-setup.png)

### Step 34: WinPE add-on installed

I added the Windows PE add-on. Windows PE is the small environment a computer boots into before Windows is installed.

![winpe addon](images/25-winpe-addon.png)

### Step 35: Deployment Workbench and deployment share

In Deployment Workbench, I set up a deployment share to hold operating systems, applications and task sequences.

![deployment workbench](images/26-deployment-workbench.png)

### Step 36: Importing an operating system

I started the Import Operating System wizard and chose a full set of source files.

![import os](images/27-import-os.png)

### Step 37: Windows 11 Home and Pro imported

Windows 11 Home and Pro were now available in the deployment share.

![os imported](images/28-os-imported.png)

### Step 38: Adding 7-Zip as an application

I added 7-Zip as an application so that it installs as part of the deployment.

![add application](images/29-add-application.png)

### Step 39: Silent install command

I entered a quiet install command, so 7-Zip installs without anyone clicking through it.

![silent install](images/30-silent-install.png)

### Step 40: Creating the task sequence

I created a task sequence, the ordered list of deployment steps, and selected the Windows 11 image.

![task sequence](images/31-task-sequence.png)

### Step 41: Adding the LiteTouch boot image to WDS

I added `LiteTouchPE_x64.wim` to the WDS boot images, which connects WDS to MDT.

![lite touch boot image](images/32-lite-touch-boot-image.png)

### Step 42: Client PXE boot prompt

The client received an address and was prompted to press Enter for network boot.

![pxe prompt](images/33-pxe-prompt.png)

### Step 43: Lite Touch Windows PE in the boot menu

The boot menu offered Lite Touch Windows PE (x64).

![boot manager](images/34-boot-manager.png)

### Step 44: Loading the boot image

The client downloaded the LiteTouch boot image from the server.

![loading winpe](images/35-loading-winpe.png)

### Step 45: MDT welcome screen

The MDT welcome screen loaded, and I ran the Deployment Wizard.

![mdt welcome](images/36-mdt-welcome.png)

### Step 46: Deployment wizard

I chose not to capture an image, because this was a normal deployment.

![capture option](images/37-capture-option.png)

### Step 47: Reviewing settings before deployment

I reviewed the settings, including the 7-Zip application, before starting.

![ready to deploy](images/38-ready-to-deploy.png)

### Step 48: Deployment running

MDT ran the installation from the task sequence.

![deploying](images/39-deploying.png)

### Step 49: Deployment completed (the summary reported 1 error and 0 warnings)

The deployment completed successfully. The summary also reported 1 error and 0 warnings.

![deployment complete](images/40-deployment-complete.png)

**Bootstrap.ini (credentials removed)**

```ini
[Settings]
Priority=Default

[Default]
DeployRoot=\\WIN-9SF77I9S52A\DeploymentShare$
UserID=<deployment-account>
UserDomain=Emmy-link.com
UserPassword=<removed>
KeyboardLocalePE=0809:00000809
SkipBDDWelcome=YES
```

> Storing a password in `Bootstrap.ini` exposes it in plain text. In production, use a dedicated low-privilege deployment account, or leave the password out and enter it at deployment.

## Skills demonstrated

- Windows Server and Active Directory administration
- Organisational units, security groups and Group Policy
- File sharing, drive mapping and folder redirection
- Network OS deployment with PXE, WDS and MDT
- Endpoint restrictions and application control
- Remote server management

## Author

**Idioha Emmanuel Uwaoma**, Cybersecurity Analyst, Network and System Administrator

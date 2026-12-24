# 02 – Control Node Setup

## Objective
Prepare the Ansible Control Node by updating the Ubuntu package index and installing Ansible.

## Step 1: Connect to the Control Node

Connected to the Control Node EC2 instance from Windows PowerShell using SSH.

```bash
ssh -i "Ansible-main-keypair.pem" ubuntu@<CONTROL_NODE_PUBLIC_IP>
```

**Explanation:**
- `ssh` establishes a secure connection to the remote EC2 instance.
- `-i` specifies the private key file used for authentication.
- `ubuntu` is the default username for the Ubuntu EC2 instance.
- `<CONTROL_NODE_PUBLIC_IP>` is the public IP address of the Control Node.


## Step 2: Update the Package Index

Executed:

```bash
sudo apt update
```

**Explanation:**
- `sudo` executes the command with administrative privileges.
- `apt` is Ubuntu's package management tool.
- `update` refreshes the local package index with information about available packages and their versions.

This ensures the system has up-to-date package information before installing Ansible.

![alt text](Ansible-update.webp)

## Step 3: Install Ansible

Executed:

```bash
sudo apt install ansible
```

**Explanation:**
- Installs Ansible and its required dependencies on the Control Node.
- `sudo` provides the administrative privileges required for installation.

Ansible needs to be installed on the Control Node because this is where we execute Ansible commands and playbooks.

![alt text](Ansible-install.png)

## Step 4: Verify Ansible Installation

Executed:

```bash
ansible --version
```

**Explanation:**

Displays the installed Ansible version and configuration details. This confirms that Ansible was successfully installed.

**Installed Ansible version:** 2.20.1

![alt text](Ansible-version.png)

## Outcome

- Successfully connected to the Ubuntu Control Node.
- Updated the package index.
- Installed Ansible.
- Verified the installation using `ansible --version`.

The Control Node is now ready for the next stage: configuring passwordless SSH authentication with the Target Node.
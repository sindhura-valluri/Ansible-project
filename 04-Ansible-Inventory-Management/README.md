# 04 – Ansible Inventory Management

## Objective

Create an Ansible inventory file on the Control Node to define and organise the managed hosts that Ansible will connect to.

## Step 1: Create the Ansible Project Directory

On the Control Node, created a directory named `ansible`:

```bash
mkdir ansible
```

Moved into the directory:

```bash
cd ansible
```

**Explanation:**
- `mkdir ansible` creates a directory named `ansible`.
- `cd ansible` changes the current working directory to that directory.

## Step 2: Create the Inventory File

Created an empty file named `inventory`:

```bash
touch inventory
```

Opened it using Vim:

```bash
vim inventory
```

Initially, added the Target Node's private IP address:

```ini
172.31.33.62
```

Saved the file.

**Explanation:**

An inventory file tells Ansible which machines it should manage. It can contain individual IP addresses, hostnames, and groups of hosts.

## Step 3: Verify the Inventory File

Displayed the inventory file contents:

```bash
cat inventory
```

This confirmed that the Target Node's private IP address was listed.

![alt text](Verify-inventory.png)

## Step 4: Organise Hosts into Groups

Later, modified the inventory file to organise hosts into groups:

```ini
[webservers]
172.31.33.62

[dbservers]
172.31.33.100
```

**Explanation:**
- `[webservers]` defines a group named `webservers`.
- `172.31.33.62` is the actual Target Node.
- `[dbservers]` defines another group named `dbservers`.
- `172.31.33.100` was added as a sample IP address for practising inventory grouping; it was not an actual EC2 instance.

Host groups allow us to execute Ansible commands against specific sets of machines instead of targeting every host.

![alt text](Grouping-inventory.png)

## Outcome

- Created an Ansible working directory on the Control Node.
- Created and verified an inventory file.
- Added the Target Node's private IP address.
- Practised organising hosts into inventory groups.

The inventory is now ready to be used with Ansible ad-hoc commands and playbooks.
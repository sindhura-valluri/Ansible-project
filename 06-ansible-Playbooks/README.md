# 06 – Ansible Playbooks: Installing and Starting NGINX

## Objective

Learn how to use Ansible Playbooks to automate software installation and service management on remote Linux servers.

In this exercise, created a YAML playbook to install and start the NGINX web server on the Target Node.

## Step 1: Create the First Playbook

On the Control Node, created a file named `first-playbook.yml`.

```bash
vim first-playbook.yml
```

Added the following YAML configuration:

```yaml
---
- name: Install and Start nginx
  hosts: all
  become: TRUE

  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start nginx
      service:
        name: nginx
        state: started
```

![alt text](<ChatGPT Image Dec 24, 2026, 01_33_11 PM.webp>)

**Explanation:**

- `---` marks the beginning of a YAML document.
- `name` describes the play.
- `hosts` specifies which inventory hosts should receive the tasks.
- `become` enables privilege escalation.
- `tasks` contains the operations Ansible should perform.
- `apt` manages packages on Ubuntu.
- `state: present` ensures NGINX is installed.
- `service` manages Linux services.
- `state: started` ensures the NGINX service is running.


## Step 3: Execute the Playbook

From the Control Node, executed:

```bash
ansible-playbook -i inventory first-playbook.yml
```

**Explanation:**

- `ansible-playbook` executes an Ansible playbook.
- `-i inventory` specifies the inventory file.
- `first-playbook.yml` is the YAML playbook being executed.

The playbook successfully executed against the Target Node.

**Play recap:**

```text
172.31.33.62 : ok=3 changed=0 unreachable=0 failed=0
```

**Understanding the output:**

- `ok=3` – Three tasks completed successfully, including fact gathering.
- `changed=0` – No changes were necessary during this execution.
- `unreachable=0` – Ansible successfully connected to the host.
- `failed=0` – No tasks failed.

![alt text](<ChatGPT Image Dec 24, 2026, 01_33_17 PM.png>)

## Step 4: Verify NGINX on the Target Node

Connected to the Target Node and executed:

```bash
sudo systemctl status nginx
```

**Explanation:**

- `systemctl` manages and inspects system services.
- `status` displays the current state of a service.
- `nginx` is the service being checked.

Verified that NGINX was active and running.

The output also showed that the service was enabled.

![alt text](<ChatGPT Image Dec 24, 2026, 01_33_39 PM.webp>)

## Step 5: Verify NGINX Service Status

After successfully executing the playbook, returned to the Control Node terminal and connected to the Target Node using its private IP address:

```bash
ssh 172.31.33.62
```

**Explanation:**
- `ssh` establishes a secure connection to the remote server.
- `172.31.33.62` is the private IP address of the Target Node.
- The connection used the passwordless SSH authentication configured earlier.

Successfully logged into the Target Node from the Control Node.

While connected to the Target Node, executed:

```bash
sudo systemctl status nginx
```

**Explanation:**
- `sudo` executes the command with administrative privileges.
- `systemctl` is used to manage and inspect system services.
- `status` displays the current status of the specified service.
- `nginx` is the service being checked.

**Verification:**

The output confirmed that:
- NGINX was loaded successfully.
- The service was enabled.
- The service was `active (running)`.

This independently confirmed that the Ansible playbook had successfully installed and started NGINX on the Target Node.

After verification, exited the Target Node SSH session to return to the Control Node:

```bash
exit
```
![alt text](<ChatGPT Image Dec 24, 2026, 01_33_58 PM.webp>)

## Outcome

- Created and executed an Ansible playbook.
- Installed NGINX on the Target Node using the Ansible `apt` module.
- Started NGINX using the Ansible `service` module.
- Connected from the Control Node to the Target Node using SSH.
- Independently verified the NGINX service using `systemctl status nginx`.
- Confirmed that NGINX was active and running.

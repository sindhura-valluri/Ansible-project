# Ansible Configuration Management Project

## Project Overview

This project demonstrates hands-on implementation of Ansible for configuration management and automation of Linux servers.

I used two Ubuntu EC2 instances hosted on AWS:

- **Control Node:** Executes Ansible commands and playbooks.
- **Target Node:** Receives instructions from the control node and executes the required configurations.

The objective of this project was to understand how Ansible automates server management through SSH, inventory files, ad-hoc commands, playbooks and roles.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Ansible
- SSH
- YAML
- NGINX
- Ansible Galaxy

## Architecture

The project uses an Ansible agentless architecture with one control node and one target node.

- **Control Node:** An Ubuntu EC2 instance with Ansible installed. It manages the target server.
- **Target Node:** An Ubuntu EC2 instance that receives and executes tasks from the control node.
- **Communication:** SSH is used for secure communication between both servers.
- **Authentication:** SSH key-based authentication enables passwordless access from the control node to the target node.

### Architecture Flow

```text
              AWS EC2
                 |
        +------------------+
        |   Control Node   |
        |     Ansible      |
        +------------------+
                 |
           SSH Connection (Passwordless Authentication)
                 |
        +------------------+
        |    Target Node   |
        |   Ubuntu Linux   |
        +------------------+
                 |
       Executes remote tasks
```

The control node uses Ansible inventory files, ad-hoc commands, playbooks and ansible roles to manage the target node.
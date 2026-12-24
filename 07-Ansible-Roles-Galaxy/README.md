# 08 – Ansible Roles and Ansible Galaxy

## Objective

Understand Ansible Roles and learn how to initialise a role structure using Ansible Galaxy.

Ansible Roles help organise automation into reusable and modular components, making playbooks easier to maintain and manage.

## Step 1: Create a Directory for the Second Playbook

On the Ansible Control Node, executed:

```bash
mkdir second-playbook
```

Moved into the newly created directory:

```bash
cd second-playbook
```

**Explanation:**
- `mkdir second-playbook` creates a directory named `second-playbook`.
- `cd second-playbook` moves into that directory.

## Step 2: Initialise an Ansible Role Using Ansible Galaxy

Executed:

```bash
ansible-galaxy role init kubernetes
```

**Explanation:**

- `ansible-galaxy` is the command-line tool used to manage Ansible roles and collections.
- `role init` creates the standard directory structure for a new role.
- `kubernetes` is the name given to the role.

**Output:**

```text
Role kubernetes was created successfully
```

This command created a role named `kubernetes` inside the current `second-playbook` directory.

**Important:** This command only initialises the role structure. It does not install Kubernetes or configure a Kubernetes cluster.

## Step 3: Explore the Role Directory Structure

Executed:

```bash
ls kubernetes/
```

The generated role structure included directories such as:

```text
kubernetes/
├── defaults/
├── files/
├── handlers/
├── meta/
├── tasks/
├── templates/
├── tests/
├── vars/
└── README.md
```

**Explanation of the directories:**

| Directory | Purpose |
|---|---|
| `tasks/` | Contains the tasks that the role executes. |
| `handlers/` | Contains tasks triggered by notifications, such as restarting a service. |
| `templates/` | Stores Jinja2 templates used to generate configuration files. |
| `files/` | Stores static files that can be copied to managed hosts. |
| `vars/` | Defines variables used by the role. |
| `defaults/` | Contains default variables that can be overridden. |
| `meta/` | Contains role metadata and dependencies. |
| `tests/` | Contains files for testing the role. |

The `tasks/main.yml` file acts as the default entry point for the role's tasks.

![alt text](<Ansible roles.webp>)

## Step 4: Understand the Purpose of Ansible Roles

Without roles, automation tasks can become difficult to manage when playbooks grow larger.

Roles help by:
- Organising related tasks into separate directories.
- Reusing automation across multiple playbooks.
- Separating variables, handlers, templates and files.
- Making automation easier to maintain and scale.

## Ansible Galaxy: Role Initialisation vs Role Installation

| Command | Purpose |
|---|---|
| `ansible-galaxy role init kubernetes` | Creates a new local role structure. |
| `ansible-galaxy role install <role-name>` | Downloads and installs an existing role. |

## Outcome

- Created a directory for the second playbook.
- Initialised a role named `kubernetes` using Ansible Galaxy.
- Explored the standard Ansible role directory structure.
- Understood how roles help build reusable and modular automation.

**Note:** The role was initialised and its directory structure explored. The role's automation tasks were not populated or executed as part of this exercise.
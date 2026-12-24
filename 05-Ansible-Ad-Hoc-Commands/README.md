# 05 – Ansible Ad-hoc Commands

## Objective

Learn how to execute one-time commands on remote managed nodes using Ansible ad-hoc commands.

Ad-hoc commands are useful for performing simple tasks without creating a playbook.

## Step 1: Execute the First Ad-hoc Command

From the Ansible Control Node, executed:

```bash
ansible -i inventory all -m "shell" -a "touch devopsclass"
```

**Explanation:**

- `ansible` – Runs the Ansible command-line tool.
- `-i inventory` – Specifies the inventory file containing the managed hosts.
- `all` – Targets all hosts listed in the inventory.
- `-m "shell"` – Specifies the Ansible shell module.
- `-a "touch devopsclass"` – Passes the command to execute on the remote host.

**Output:**

```text
172.31.33.62 | CHANGED | rc=0 >>
```

**What happened?**

Ansible successfully executed the `touch devopsclass` command on the Target Node and created an empty file named `devopsclass`.

- `CHANGED` – The command made a change on the managed host.
- `rc=0` – The command completed successfully.

![alt text](<ChatGPT Image Dec 24, 2026, 01_18_10 PM.webp>)

## Step 2: Verify the Command on the Target Node

Connected to the Target Node and executed:

```bash
ls -ltr
```

**Explanation:**

- `ls` lists directory contents.
- `-l` displays detailed information.
- `-t` sorts entries by modification time.
- `-r` reverses the order.

Verified that the `devopsclass` file had been created.

![alt text](<ChatGPT Image Dec 24, 2026, 01_18_17 PM.webp>)

## Step 3: Practise Targeting Inventory Groups

Modified the inventory to include two groups:

```ini
[webservers]
172.31.33.62

[dbservers]
172.31.33.100
```

Executed an ad-hoc command targeting only the `webservers` group:

```bash
ansible -i inventory webservers -m "shell" -a "df"
```

**Explanation:**

- `webservers` – Targets only hosts belonging to this inventory group.
- `df` – Displays filesystem disk space usage.

This demonstrated how Ansible can execute commands on a specific group of managed hosts.

![alt text](<ChatGPT Image Dec 24, 2026, 01_30_13 PM.webp>)

## Step 4: Troubleshoot a Command-not-found Error

While practising, accidentally executed:

```bash
ansible -i inventory all -m "shell" -a "devopsclass"
```

**Error output:**

```text
172.31.33.62 | FAILED | rc=127
/bin/sh: 1: devopsclass: not found
```

**Why did this happen?**

The command attempted to execute a program named `devopsclass`. However, `devopsclass` was the filename we wanted to create, not an executable command.

The correct command includes `touch`:

```bash
ansible -i inventory all -m "shell" -a "touch devopsclass"
```

`rc=127` indicates that the shell could not find the command it was asked to execute.

## Ad-hoc Commands vs Playbooks

| Ad-hoc commands | Playbooks |
|---|---|
| Used for quick, one-time tasks | Used for structured automation |
| Executed directly through the CLI | Written in YAML |
| Suitable for simple operations | Suitable for multiple, repeatable tasks |
| No separate playbook file required | Requires a playbook file |

## Outcome

- Executed remote commands using Ansible.
- Created and verified a file on the Target Node.
- Practised targeting inventory groups.
- Used the `df` command to inspect filesystem usage.
- Understood and corrected a command-not-found error.

Ad-hoc commands provided the foundation for understanding how Ansible communicates with and manages remote hosts.
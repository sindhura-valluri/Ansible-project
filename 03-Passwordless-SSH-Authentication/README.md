# 03 – Passwordless SSH Authentication

## Objective

Configure passwordless SSH authentication between the Ansible Control Node and the Target Node.

This allows the Control Node to connect to the Target Node securely without requiring an Ubuntu login password every time.

## Step 1: Generate an SSH Key Pair on the Control Node

Logged into the Ansible Control Node and executed:

```bash
ssh-keygen
```

This generated an Ed25519 SSH key pair.

During key generation:
- Pressed Enter to accept the default file location.
- Left the passphrase empty and pressed Enter.

Two files were generated:

```text
/home/ubuntu/.ssh/id_ed25519
/home/ubuntu/.ssh/id_ed25519.pub
```

**Explanation:**
- `id_ed25519` – Private key. It must remain securely on the Control Node and should never be shared.
- `id_ed25519.pub` – Public key. This can be copied to the Target Node.

![alt text](<keygen-target (2).png>)

## Step 2: Verify the Generated Keys

Listed the contents of the SSH directory:

```bash
ls /home/ubuntu/.ssh
```

Displayed the Control Node's public key:

```bash
cat /home/ubuntu/.ssh/id_ed25519.pub
```

Copied the public key output for use on the Target Node.

**Explanation:**

The `ls` command lists the generated SSH key files, while `cat` displays the public key contents.


## Step 3: Generate an SSH Key Pair on the Target Node

Connected to the Target Node and executed:

```bash
ssh-keygen
```

This generated another Ed25519 key pair on the Target Node.

**Note:** This was part of the course demonstration. The Target Node's own key pair was not required for the Control Node-to-Target Node authentication we were configuring.


## Step 4: Add the Control Node's Public Key to the Target Node

While connected to the Target Node, opened the `authorized_keys` file:

```bash
vim /home/ubuntu/.ssh/authorized_keys
```

Pasted the public key copied from the Control Node into the file and saved it.

**Explanation:**

- `authorized_keys` stores the public keys permitted to authenticate to the user's account through SSH.
- Adding the Control Node's public key authorises it to connect to the Target Node.
- The corresponding private key remains on the Control Node.

![alt text](Add-publickey-target.png)

## Step 5: Test the SSH Connection

Returned to the Control Node and executed:

```bash
ssh 172.31.33.62
```

Here, `172.31.33.62` is the private IP address of the Target Node.

During the first connection, SSH displayed a host authenticity confirmation prompt. Typed:

```text
yes
```

The SSH connection was successfully established without entering the Target Node's Ubuntu login password.

![alt text](test-ssh-connection-target.png)

## How Passwordless SSH Authentication Works

1. The Control Node generates a public-private key pair.
2. The private key stays on the Control Node.
3. The public key is added to the Target Node's `authorized_keys` file.
4. When the Control Node initiates an SSH connection, the Target Node verifies that the Control Node possesses the corresponding private key.
5. Once authentication succeeds, the SSH connection is established.

## Outcome

- Generated SSH key pairs on both the Control Node and Target Node.
- Added the Control Node's public key to the Target Node's `authorized_keys` file.
- Successfully established SSH connectivity from the Control Node to the Target Node without entering the account password.

Passwordless SSH authentication is now configured for Ansible remote management.
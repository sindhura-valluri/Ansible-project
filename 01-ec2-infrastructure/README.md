# 01 - EC2 Infrastructure Setup

## Objective
Provision two Ubuntu EC2 instances on AWS to establish an Ansible control-node and target-node architecture.

## Environment
- Cloud Provider: AWS
- Service: Amazon EC2
- OS: Ubuntu Server
- Instance Type: t3.micro
- Region: Asia Pacific (Hyderabad)

## Implementation Steps

### Step 1: Launch the Control Node
- Logged into the AWS Management Console.
- Navigated to EC2 → Launch Instance.
- Selected Ubuntu Server as the operating system.
- Selected t3.micro as the instance type.
- Created/selected the SSH key pair.
- Launched the instance.

**Purpose:** This server acts as the central management machine where Ansible commands and playbooks are executed.

### Step 2: Launch the Target Node
- Launched a second Ubuntu EC2 instance.
- Configured it with the required SSH key pair.
- Verified that the instance was running.

**Purpose:** This server receives and executes configurations sent by the Ansible control node.

### Step 3: Verify Both Instances
- Navigated to EC2 → Instances.
- Verified that both instances were in the Running state.
- Identified their private IP addresses for internal communication.

## Outcome
Successfully provisioned two Ubuntu EC2 instances for the Ansible configuration management project.
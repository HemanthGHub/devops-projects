# Installing Google Chrome on EC2 Servers with Ansible

## Objective
Launch 10 EC2 servers and use Ansible, from one control node, to install
Google Chrome on them in parallel.

## Tools
- AWS EC2: N. Virginia (us-east-1), t3.micro, Ubuntu Server 26.04 LTS
- Ansible core 2.20.1
- Windows 10, PowerShell, OpenSSH

## Files
- [Playbook](install_chrome.yml)
- [Sample inventory](inventory.example.ini) (placeholders, no real IPs)

## Steps
1. Created a key pair and a security group allowing SSH from my laptop and the VPC.
2. Launched 10 servers and 1 control node.
3. Connected to the control node and set up Ansible.
4. Created the inventory and playbook.
5. Ran: `ansible-playbook -i inventory.ini install_chrome.yml -f 10`
6. Checked the Chrome version and ran the playbook again.

## Problem and Fix
**Problem:** Chrome installation failed with
`Dependency is not satisfiable: libasound2 (>= 1.0.17)`.

**Fix:** Added a task to install `libasound2t64` (with `wget` and
`ca-certificates`) before installing Chrome.

## Results
- All 10 inventory entries finished with `failed=0` and reported Chrome 158.0.8127.88.
- On the re-run, the install tasks made no changes. Only the apt cache refresh showed `changed`.

**Correction:** In my inventory, the IP for `chrome-server-01` was the control
node's own IP. So these results cover the control node and servers 02 to 10.
Installation on the actual `chrome-server-01` was not verified.

## Security Notes
- No private keys or real inventory are included.
- `StrictHostKeyChecking=no` was used for this practice task. In production,
  keep host key checking on.
- In production, allow SSH to the servers only from the control node's security group.

## Screenshots

### key pair
![key pair](01-key-pair.png)

### security group
![security group](02-security-group.png)

### launch instances
![launch instances](03-launch-instances.png)

### instances running
![instances running](04-instances-running.png)

### ssh control node
![ssh control node](05-ssh-control-node.png)

### ansible version
![ansible version](06-ansible-version.png)

### first run error
![first run error](07-first-run-error.png)

### fixed playbook
![fixed playbook](08-fixed-playbook.png)

### version check
![version check](09-version-check.png)

### rerun summary
![rerun summary](10-rerun-summary.png)

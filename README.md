# AWS Web Server Automation with Ansible

## Project Overview

This project demonstrates configuration management using Ansible and AWS EC2.

I created one Ansible Control Node and two Ubuntu managed web servers. The control node connects to the managed nodes through SSH and automatically installs, configures, and manages Nginx.

## Architecture

```text
                  AWS Cloud

        Ansible Control Node
                 |
                 | SSH
          -----------------
          |               |
          v               v
    Web Server 1     Web Server 2
       Nginx            Nginx
```

## Technologies Used

* AWS EC2
* Ubuntu Linux
* Ansible
* SSH
* YAML
* Jinja2
* Nginx
* Git
* GitHub

## Project Features

* Ansible Control Node configuration
* SSH key-based authentication
* Static Ansible inventory
* Ansible ad hoc commands
* Nginx installation and configuration
* Service management
* Variables
* Jinja2 webpage template
* Handler for restarting Nginx
* Reusable Ansible role
* Idempotent configuration

## Project Structure

```text
ansible-aws-webserver/
├── ansible.cfg
├── inventory.example.ini
├── site.yml
├── group_vars/
│   └── all.yml
├── roles/
│   └── webserver/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── templates/
│           └── index.html.j2
├── screenshots/
├── .gitignore
└── README.md
```

## How to Use This Project

Create your local inventory file:

```bash
cp inventory.example.ini inventory.ini
```

Update `inventory.ini` with the managed servers' IP addresses, SSH username, and private-key location.

Test the connection:

```bash
ansible all -m ansible.builtin.ping
```

Check the playbook syntax:

```bash
ansible-playbook --syntax-check site.yml
```

Run the playbook:

```bash
ansible-playbook site.yml
```

Run it again to verify idempotency:

```bash
ansible-playbook site.yml
```

The second run should report little or no change because the required configuration is already present.

## Security Practices

* The real inventory file is excluded from Git.
* Private SSH keys are not stored in the repository.
* Ansible communicates with the managed servers through SSH.
* AWS security groups restrict SSH access.
* No AWS credentials or passwords are included in the project.

## What I Learned

Through this project, I learned how Ansible uses inventories, modules, playbooks, variables, templates, handlers, and roles to configure multiple Linux servers automatically.

## Project Screenshots

### Ansible Ping Test

![Ansible Ping](screenshots/04-ansible-ping.png)

### Playbook Execution

![Playbook Run](screenshots/05-first-playbook-run.png)

### Role structure

![role structure](screenshots/07-role-structure.png)

### Deployed Website

![Website](screenshots/08-webserver-1.png)

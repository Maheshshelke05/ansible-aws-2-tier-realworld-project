# Ansible 2-Tier Application Deployment (App Server + DB Server)

## Project Overview

This project demonstrates a **2-Tier application architecture** deployed using **Ansible automation** on AWS EC2 instances.

The complete setup is done using a **single Ansible playbook** and a static inventory file.

### Architecture
- **App Server (Tier 1)**: Nginx + PHP + PHP-FPM
- **Database Server (Tier 2)**: MariaDB
- **Automation Tool**: Ansible
- **Cloud Platform**: AWS EC2 (Amazon Linux)

---

## Ansible-Based 2-Tier Application Architecture on AWS


![PHP Output](img/5.png)

---

## Inventory File (`inventory.ini`)

```ini
[appservers]
172.31.44.42 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/terraform.pem

[dbservers]
172.31.32.96 ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/terraform.pem
```

### Explanation
- Hosts are grouped into `appservers` and `dbservers`
- SSH authentication is done using a private key
- Private IPs are used for internal communication

---

## Main Playbook (`2-tier.yml`)

### App Server Configuration

```yaml
- name: Installation and deployment on app server
  hosts: appservers
  become: yes

  vars:
    app_packages:
      - nginx
      - php
      - php-fpm
    app_services:
      - nginx
      - php-fpm
    web_file_path: /usr/share/nginx/html/index.php

  tasks:
    - name: Install nginx, php and php-fpm
      ansible.builtin.dnf:
        name: "{{ app_packages }}"
        state: present

    - name: Start and enable services
      ansible.builtin.systemd:
        name: "{{ item }}"
        state: started
        enabled: true
      loop: "{{ app_services }}"

    - name: Deploy PHP application
      ansible.builtin.copy:
        dest: "{{ web_file_path }}"
        content: |
          <?php
          phpinfo();
          ?>
```

### App Server Task Explanation

1. **Install Packages**  
   Installs Nginx, PHP, and PHP-FPM using `dnf`

2. **Start Services**  
   Ensures services are started and enabled at boot

3. **Deploy PHP Application**  
   Creates `index.php` which displays PHP configuration

---

### Database Server Configuration

```yaml
- name: Installation and configuration of DB Server
  hosts: dbservers
  become: yes

  vars:
    db_package: mariadb105-server
    db_service: mariadb
    db_name: FCT

  tasks:
    - name: Install MariaDB server
      ansible.builtin.dnf:
        name: "{{ db_package }}"
        state: present

    - name: Start and enable MariaDB service
      ansible.builtin.systemd:
        name: "{{ db_service }}"
        state: started
        enabled: true

    - name: Create application database
      ansible.builtin.shell: |
        mysql -u root -e "CREATE DATABASE IF NOT EXISTS {{ db_name }};"
```

### DB Server Task Explanation

1. **Install MariaDB**  
   Installs the database server package

2. **Start DB Service**  
   Enables MariaDB at system startup

3. **Create Database**  
   Creates application database using MySQL CLI

---

## Execution Command

```bash
ansible-playbook -i inventory.ini 2-tier.yml
```

---

## Output Verification

### Ansible Execution Output

- All tasks executed successfully
- No unreachable or failed hosts


### PHP Application Output

Open in browser:

```
http://<APP_SERVER_PUBLIC_IP>/index.php
```

You should see the **PHP Info page**, confirming successful deployment.

---

## Screenshots

### Inventory Configuration

![Inventory File](img/1.png)

### Ansible Playbook Execution

![Playbook Execution](img/2.png)

### AWS EC2 Instances

![EC2 Instances](img/3.png)

### PHP Output

![PHP Output](img/4.png)

---

## Key Learnings

- Ansible inventory grouping
- Multi-play playbook design
- App and DB tier separation
- Automated server provisioning
- Real-world DevOps workflow

---

## Conclusion

This project represents a **real-world 2-tier application deployment** using Ansible on AWS. It demonstrates automation, infrastructure management, and service orchestration following DevOps best practices.

---

## Author

**Mahesh Shelke**  
AWS | DevOps | Ansible | Linux

# 🚀 Ansible Flask Web App Deployment on AWS

### 🔧 Automated Multi-Server Deployment using Ansible Roles & AWS EC2

---

## 📖 Project Overview

This project demonstrates **automated deployment** of a **Flask web application** across multiple **AWS EC2 instances** using **Ansible**.
The setup follows industry best practices with roles, systemd services, and an Nginx reverse proxy.

---

## 🧱 Architecture

| Component            | Description                                                                 |
| -------------------- | --------------------------------------------------------------------------- |
| **Master Node**      | Runs Ansible playbooks and manages worker nodes                             |
| **Worker Nodes (2)** | Hosts the Flask web app and Nginx reverse proxy                             |
| **Ansible**          | Used to automate app deployment, dependency installation, and configuration |
| **AWS EC2**          | Cloud infrastructure for hosting the servers                                |

---

## ☁️ AWS Infrastructure

* **1 Master EC2 Instance** (Ubuntu)
* **2 Worker EC2 Instances** (Ubuntu)
* All instances connected via **same key pair** for SSH authentication

---

## 🧩 Project Structure

```
ansible-flask-deploy/
├── inventory.ini
├── site.yml
├── roles/
│   └── web/
│       ├── tasks/
│       │   └── main.yml
│       ├── templates/
│       │   └── flaskapp.service.j2
│       └── files/
│           └── nginx.conf
├── deploy_page.yml
└── README.md
```

---

## 🔧 Playbook: `site.yml`

```yaml
- name: Deploy Flask Web App
  hosts: servers
  become: yes
  roles:
    - web
```

---

## 🧹 Role: `roles/web/tasks/main.yml`

```yaml
- name: Install dependencies
  apt:
    name:
      - python3
      - python3-pip
      - nginx
    state: present
    update_cache: yes

- name: Copy application files
  git:
    repo: "https://github.com/yashsonawane/flask-sample-app.git"
    dest: /var/www/flaskapp
    version: main

- name: Install Flask
  pip:
    name: flask

- name: Create systemd service
  copy:
    dest: /etc/systemd/system/flaskapp.service
    content: |
      [Unit]
      Description=Flask App
      After=network.target

      [Service]
      User=ubuntu
      WorkingDirectory=/var/www/flaskapp
      ExecStart=/usr/bin/python3 app.py
      Restart=always

      [Install]
      WantedBy=multi-user.target

- name: Start Flask service
  systemd:
    name: flaskapp
    state: started
    enabled: yes

- name: Configure Nginx reverse proxy
  copy:
    dest: /etc/nginx/sites-available/flaskapp
    content: |
      server {
        listen 80;
        server_name _;
        location / {
          proxy_pass http://127.0.0.1:5000;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
        }
      }

- name: Enable Nginx site
  file:
    src: /etc/nginx/sites-available/flaskapp
    dest: /etc/nginx/sites-enabled/flaskapp
    state: link
    force: yes

- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

---

## 🌍 Inventory: `inventory.ini`

```ini
[servers]
server1 ansible_host=54.82.25.149
server2 ansible_host=18.215.175.106

[all:vars]
ansible_python_interpreter=/usr/bin/python3
ansible_user=ubuntu
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible_master-key-demo.pem
```

---

## 🖼️ Screenshots

### ✅ Flask App Running on AWS EC2

![Flask App Running Screenshot](images/flask-app-running.png)

### ⚙️ Ansible Playbook Execution

![Ansible Playbook Screenshot](images/ansible-playbook-output.png)

### 🌐 Nginx Reverse Proxy Setup

![Nginx Proxy Screenshot](images/nginx-setup.png)

---

## 🚀 How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/ansible-flask-deploy.git
   cd ansible-flask-deploy
   ```

2. **Update inventory file**
   Replace the IPs and key path in `inventory.ini`.

3. **Run the playbook**

   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```

4. **Access the web app**

   ```
   http://<worker-node-public-ip>
   ```

---

## 🧠 Key Learning

* Using **Ansible roles** for modular automation
* Automating **multi-server app deployment**
* Setting up **systemd services** for Flask apps
* Configuring **Nginx reverse proxy**
* Managing **AWS EC2 instances** via Ansible inventory

---

## 🧺 Resume Line Example

> Automated multi-server web application deployment on AWS using Ansible roles, systemd, and Nginx reverse proxy with dynamic inventory management.

---

## 🧑‍💻 Author

**Yash Sonawane**
🚀 DevOps Engineer in Progress | Cloud & Automation Enthusiast
📧 [Dev Community](https://dev.to/yash_sonawane25)
🌐 [GitHub Profile](https://github.com/yashsonawane25)

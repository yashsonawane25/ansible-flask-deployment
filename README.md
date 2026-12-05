# FleetDeploy (`ansible-flask-deployment`) — Planned Role-Based Ansible Deployment of Flask on AWS EC2

> **Status:** `Incomplete Deployment Lab (Design & Skeleton Only)` — The repository currently documents an intended Ansible role architecture for deploying a Flask web app behind Nginx and `systemd` on AWS EC2, **but `inventory`, `playbook.yml`, and `roles/web/tasks/main.yml` are currently empty (0 bytes)** (inspected commit `6078ea7041`, `2025-10-10`).

---

## Problem Statement

Manually installing Python dependencies, configuring Gunicorn/`systemd` services, and wiring Nginx reverse proxies across multiple EC2 instances is error-prone and non-repeatable. FleetDeploy was created as an Ansible configuration-management lab to automate multi-node Flask deployment using a reusable `web` role.

---

## Implemented Features vs. Planned / Unverified

| Artifact | Actual State at Commit `6078ea7041` | Notes |
| :--- | :--- | :--- |
| `README.md` | **Present** (5,059 bytes) | Documents intended architecture, example YAML, inventory, and commands |
| `inventory` | **Empty (0 bytes)** | Inventory hosts and SSH key variables are not yet populated |
| `playbook.yml` | **Empty (0 bytes)** | Intended `site.yml` playbook is not yet written into the file |
| `roles/web/tasks/main.yml` | **Empty (0 bytes)** | Role tasks, `templates/flaskapp.service.j2`, and `files/nginx.conf` are not yet implemented |
| `images/*.png` | **Missing** | Screenshot links in the original README do not exist in the repository |

> **Honesty Note:** Because the Ansible inventory, playbook, and role tasks are 0-byte files, this repository does **not** currently provide a runnable multi-server deployment.

---

## Architecture (Planned Design)

The following diagram illustrates the **planned** architecture described in the repository documentation. Dashed lines indicate unimplemented components.

```mermaid
flowchart LR
  Master["Ansible Control Node (Planned)"] -.->|"SSH + Roles"| W1["EC2 Worker 1 (Planned)"]
  Master -.->|"SSH + Roles"| W2["EC2 Worker 2 (Planned)"]
  W1 -.-> S1["Nginx -> Flask/systemd (Planned)"]
  W2 -.-> S2["Nginx -> Flask/systemd (Planned)"]
```

---

## Technology Stack (Planned)

- **Configuration Management:** Ansible (roles, inventory, `systemd` & `apt` modules)
- **Target Runtime:** Ubuntu on AWS EC2, Python 3, Flask, `systemd`, Nginx reverse proxy

---

## Repository Structure

Actual inspected files in the repository:

```text
ansible-flask-deployment/
├── README.md                  # Intended design & setup notes
├── inventory                  # Empty (0 bytes)
├── playbook.yml               # Empty (0 bytes)
└── roles/
    └── web/
        └── tasks/
            └── main.yml       # Empty (0 bytes)
```

---

## Installation & Configuration (Draft Runbook After Implementation)

No runnable deployment exists yet. Before testing in a disposable lab:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yashsonawane25/ansible-flask-deployment.git
   cd ansible-flask-deployment
   ```
2. **Implement `inventory`, `playbook.yml`, and `roles/web/`** using a placeholder/local inventory (such as Docker containers, Multipass, or disposable sandbox EC2 instances) and a valid Flask repository URL—**never** commit real public IP addresses or `.pem` private keys.
   ```ini
   # Example inventory (keep private IPs/keys outside Git)
   [servers]
   worker1 ansible_host=<WORKER_1_PRIVATE_OR_LAB_IP>
   worker2 ansible_host=<WORKER_2_PRIVATE_OR_LAB_IP>

   [all:vars]
   ansible_python_interpreter=/usr/bin/python3
   ansible_user=ubuntu
   ansible_ssh_private_key_file=~/.ssh/<YOUR_LAB_KEY>.pem
   ```
3. **Run the playbook once tasks are implemented:**
   ```bash
   ansible-playbook -i inventory playbook.yml
   ```

---

## Testing & Validation

Do **not** run the existing empty `playbook.yml` and report success. Once role tasks are implemented, validate with:

```bash
ansible-playbook --syntax-check -i inventory playbook.yml
ansible-lint playbook.yml roles/
ansible-playbook -i inventory playbook.yml --check
```

Then verify HTTP health on the target test host (`curl -fsS http://<TEST_HOST_IP>/`) and confirm idempotency (`changed=0` on a second run).

---

## Screenshots & Demos

No screenshot assets exist in the repository (`images/flask-app-running.png`, `images/ansible-playbook-output.png`, and `images/nginx-setup.png` referenced in the previous README are not present). Capture genuine redacted terminal and browser outputs after implementing and testing the role.

---

## Security Considerations

- **Inventory & Secret Hygiene:** Use placeholder hostnames/RFC 5737 documentation IPs in examples and keep real inventories, SSH key paths, and `.pem` files in `.gitignore` or encrypted with Ansible Vault.
- **Production WSGI & TLS:** Running Flask with `python3 app.py` (development server) over plain HTTP port `80` is suitable only for an isolated lab; use Gunicorn + HTTPS/TLS for any shared environment.
- **Verified Repository References:** Ensure any `git` clone task in future role implementations points to a verified, owned Flask application repository.

---

## Troubleshooting

- **`playbook.yml` Executes Nothing / Fails:** `playbook.yml`, `inventory`, and `roles/web/tasks/main.yml` are currently 0-byte files and must be authored before `ansible-playbook` can run.
- **Broken Screenshot Icons:** Image files in `images/` were never committed; capture and add real screenshots once the playbook runs.

---

## Known Limitations

- Core automation files (`inventory`, `playbook.yml`, `roles/web/tasks/main.yml`) are empty.
- No `templates/`, `files/`, `handlers/`, or Molecule tests are implemented.
- Multi-server deployment, dynamic inventory, and Nginx/systemd provisioning are **not** yet implemented or verified.

---

## Future Improvements

1. Implement `playbook.yml`, `roles/web/tasks/main.yml`, `roles/web/handlers/main.yml`, and Jinja2 templates (`flaskapp.service.j2`, `nginx.conf.j2`) using Gunicorn instead of the Flask dev server.
2. Add a `.gitignore` covering `*.pem`, `*.retry`, and private inventory files, plus an `inventory.example`.
3. Add Molecule (Docker driver) or GitHub Actions CI running `ansible-lint` and `--syntax-check`.
4. Add genuine redacted execution screenshots once verified.

---

## Original Contributions & Upstream Attribution / License

- **Author:** Yash Sonawane ([yashsonawane25](https://github.com/yashsonawane25))
- **License:** No `LICENSE` file is currently committed in the repository. Add an explicit license before redistribution.
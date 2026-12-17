# Flask App CI/CD with Jenkins (No Docker)

A simple Flask application deployed to an AWS EC2 instance using a Jenkins pipeline, without Docker. Jenkins pulls the code from GitHub, runs tests, and deploys the app as a systemd service behind Nginx.
Read LinkedIn Post [Here](https://lnkd.in/p/dVJ5wqzV)

## Architecture

```
GitHub → Jenkins (EC2) → Build & Test → Deploy to /opt/flaskapp
                                             ↓
                    Browser → Nginx (port 80) → Gunicorn (127.0.0.1:5000) → Flask
```

## Tech Stack

- **Flask**: Python web framework
- **Gunicorn**: production WSGI server
- **Nginx**: reverse proxy on port 80
- **systemd**: keeps the app running as a service
- **Jenkins**: CI/CD pipeline
- **AWS EC2 (Ubuntu)**: hosting

## Project Structure

```
├── app.py                    # Flask application
├── test_app.py               # Pytest tests
├── requirements.txt          # Python dependencies
├── Jenkinsfile               # Jenkins pipeline
└── deploy/
    ├── flaskapp.service      # systemd service file
    └── flaskapp.nginx        # Nginx config
```

## Pipeline Stages

1. **Checkout**: pulls the latest code from GitHub
2. **Build**: creates a Python virtual environment and installs dependencies
3. **Test**: runs tests with pytest and publishes the results in Jenkins
4. **Deploy**: copies the code to `/opt/flaskapp` and restarts the service
5. **Health Check**: confirms the app responds on `/health`

## Endpoints

| Route     | Response                                            |
|-----------|-----------------------------------------------------|
| `/`       | Hello from Flask, deployed by Jenkins (no Docker)!  |
| `/health` | `{"status": "ok"}`                                  |

## Screenshots

### Jenkins Pipeline Stages
<img width="1863" height="1033" alt="Screenshot From 2026-12-15 09-46-24" src="https://github.com/user-attachments/assets/d0f0148a-09c3-4b71-97bd-27973876e918" />


### Health Check with curl
<img width="1920" height="967" alt="Screenshot From 2026-12-15 09-46-48" src="https://github.com/user-attachments/assets/41cde301-1ae6-45d4-a940-59764321cc78" />


### App Running in the Browser
<img width="1920" height="1032" alt="Screenshot From 2026-12-15 09-47-31" src="https://github.com/user-attachments/assets/ff1a4d8b-87ac-418d-83b5-89d6a43cb88a" />


## Server Setup (one time)

Install the required packages:

```bash
sudo apt install -y python3 python3-venv python3-pip rsync curl git nginx
```

Create the app folder for Jenkins:

```bash
sudo mkdir -p /opt/flaskapp
sudo chown jenkins:jenkins /opt/flaskapp
```

Allow Jenkins to restart the service (`sudo visudo -f /etc/sudoers.d/jenkins`):

```
jenkins ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart flaskapp
```

Install the service and Nginx config:

```bash
sudo cp deploy/flaskapp.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable flaskapp

sudo cp deploy/flaskapp.nginx /etc/nginx/sites-available/flaskapp
sudo ln -s /etc/nginx/sites-available/flaskapp /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

Open ports **80** (app) and **8080** (Jenkins) in the EC2 security group.

## Jenkins Job Setup

1. **New Item** → **Pipeline**
2. Definition: **Pipeline script from SCM**
3. SCM: **Git**, with this repository's URL
4. Branch: `*/main`, Script Path: `Jenkinsfile`
5. **Save** → **Build Now**

The app is then available at `http://<EC2-public-IP>/`.

## Run Locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pytest -v
python app.py
```

Then open `http://localhost:5000`.

## Troubleshooting

- **Build stuck on "Waiting for next available executor"**: the Built-In Node is offline, usually because of low disk or temp space. Increase the EBS volume or lower the thresholds in Manage Jenkins → Nodes → Configure Monitors.
- **Port 8080 already in use**: another service (such as Nginx) is using it. Move Jenkins to another port with `sudo systemctl edit jenkins` and `Environment="JENKINS_PORT=8081"`.
- **Health Check fails**: check the service logs with `sudo journalctl -u flaskapp -n 50`.
- **502 Bad Gateway**: Gunicorn isn't running. Check with `systemctl status flaskapp`.

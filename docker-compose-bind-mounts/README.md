# Live Code Changes with Docker Compose

## Objective
Make code changes on the server appear inside running containers without
rebuilding images, using Docker Compose and bind mounts.

## Tools
- AWS EC2: N. Virginia (us-east-1), t3.micro, Ubuntu Server 26.04 LTS
- Docker 29.1.3, Docker Compose 2.40.3
- nginx, Python 3.12 (slim image), Flask

## Architecture
| Container | Port | Host folder (bind mount) |
|---|---|---|
| web1 (nginx) | 8080 | `./myapp` |
| web2 (nginx) | 8081 | `./myapp` |
| flask1 (Flask) | 5000 | `./flaskapp` |

## Files
- [compose.yaml](compose.yaml)
- [myapp/index.html](myapp/index.html)

The Flask source file (`flaskapp/app.py`) is not included here, so the
Flask service needs your own `app.py` to run.

## Steps
1. Launched an EC2 server and connected using SSH.
2. Checked the Docker and Compose versions.
3. Created `compose.yaml` with two nginx services and ran `docker compose up -d`.
4. Opened both pages, which showed Version 1.
5. Edited `myapp/index.html` on the server.
6. Added a Flask service to `compose.yaml` and started it.

## Results
- After one edit and a browser refresh, both nginx pages showed Version 2.
- `docker compose ps` later showed web1 and web2 up for 35 minutes, since they were first started.
- All three containers were running, and the Flask page showed "Flask Version 2".
- Automatic reload of a running Flask app was configured, but these screenshots do not prove it.

## Bind Mount vs Named Volume
- **Bind mount:** connects a chosen host folder to a container. Used here for live code changes.
- **Named volume:** storage managed by Docker, often used for data that must persist, such as databases.

## Problems and Fixes
| Problem | Fix |
|---|---|
| `flask1` exited with an ImportError (`FLASK`) | Corrected the import to `Flask` |
| `compose1.yaml` was not read (`no such service: flask`) | Used the default name `compose.yaml` (or pass `-f`) |
| The exited container was not listed | Used `docker compose ps -a` and `docker compose logs flask` |

## Security Notes
- Flask debug mode and the development server are for practice only. Never expose them publicly in production.
- Allow access to the practice ports only from your own IP.
- In the security group screenshot, the Flask rule shows port 5050, while the app uses port 5000.

## Screenshots

### security group
![security group](01-security-group.png)

### launch server
![launch server](02-launch-server.png)

### server running
![server running](03-server-running.png)

### ssh connect
![ssh connect](04-ssh-connect.png)

### docker versions
![docker versions](05-docker-versions.png)

### compose nginx
![compose nginx](06-compose-nginx.png)

### containers started
![containers started](07-containers-started.png)

### version 1
![version 1](08-version-1.png)

### edit on host
![edit on host](09-edit-on-host.png)

### version 2
![version 2](10-version-2.png)

### compose flask
![compose flask](11-compose-flask.png)

### flask started
![flask started](12-flask-started.png)

### three containers
![three containers](13-three-containers.png)

### flask page
![flask page](14-flask-page.png)

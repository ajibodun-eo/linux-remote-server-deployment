# Project 08: Remote Linux Server Deployment

## Overview

This project simulates a remote application deployment using SSH, SCP and Nginx on Ubuntu WSL.

A static website was deployed successfully and independently updated from version 1.0 to version 2.0.

## Technologies Used

- Ubuntu Linux
- SSH and SCP
- Nginx
- HTML, CSS and JavaScript
- Git and GitHub

## Deployment Architecture

Development workspace → SCP → Staging directory → Production directory → Nginx

| Environment | Directory |
|---|---|
| Development | `~/Techcrush_Practice/remote-server-deployment/website/` |
| Staging | `~/deployments/devops-app/` |
| Production | `/var/www/devops-app/` |

## 1. Prepare the Application

Create three application files inside the website directory:

- `index.html`
- `style.css`
- `script.js`

## 2. Establish an SSH Connection

```bash
ssh local-lab
echo "$SSH_CONNECTION"
mkdir -p ~/deployments/devops-app
exit
```

The SSH alias connects to the local Ubuntu machine through `127.0.0.1`, simulating a remote server.

## 3. Transfer Application Files

```bash
scp website/index.html local-lab:~/deployments/devops-app/
scp website/style.css local-lab:~/deployments/devops-app/
scp website/script.js local-lab:~/deployments/devops-app/
```

SCP securely transfers files using SSH.

## 4. Deploy the Application

Connect to the server and copy the application into the production directory.

```bash
ssh local-lab
sudo mkdir -p /var/www/devops-app
sudo cp ~/deployments/devops-app/* /var/www/devops-app/
```

## 5. Configure Permissions

```bash
sudo chown -R root:www-data /var/www/devops-app
sudo chmod 755 /var/www/devops-app
sudo chmod 644 /var/www/devops-app/*
```

- `chown -R`: Recursively changes ownership.
- `chmod 755`: Allows directory traversal while restricting write access.
- `chmod 644`: Allows files to be read while restricting write access to the owner.

## 6. Configure Nginx

Create the server block:

```bash
sudo nano /etc/nginx/sites-available/devops-app.local
```

```nginx
server {
    listen 80;
    server_name devops-app.local;

    root /var/www/devops-app;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Enable the configuration:

```bash
sudo ln -s /etc/nginx/sites-available/devops-app.local /etc/nginx/sites-enabled/
```

Configure hostname resolution:

```bash
sudo nano /etc/hosts
```

Add:

```text
127.0.0.1 devops-app.local
```

Validate and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 7. Test the Deployment

```bash
curl http://devops-app.local
```

The application successfully returned version 1.0.

## 8. Deploy Version 2.0

The application was independently updated using the following workflow:

1. Modify the development HTML file.
2. Transfer the updated file using SCP.
3. Connect to the server using SSH.
4. Copy the updated file into the production directory.
5. Verify the HTTP response and file permissions.

```bash
sudo cp ~/deployments/devops-app/index.html /var/www/devops-app/
curl http://devops-app.local
ls -la /var/www/devops-app/
```

Version 2.0 was successfully deployed.

Updating static HTML files does not normally require restarting or reloading Nginx.

## 9. Troubleshooting

| Issue | Resolution |
|---|---|
| Incorrect SCP syntax | Corrected the destination format |
| Permission denied | Used sudo to update the root-owned production file |
| Hostname resolution failure | Corrected the hosts configuration |
| Incorrect systemctl syntax | Used the correct action and service order |
| Website still showing version 1.0 | Copied the updated staging file into production |

## Command Reference

| Command | Purpose |
|---|---|
| `ssh` | Establish an authenticated remote session |
| `scp` | Securely transfer files |
| `mkdir` | Create directories |
| `cp` | Copy files |
| `chown` | Change ownership |
| `chmod` | Modify permissions |
| `ls -la` | Inspect files, ownership and permissions |
| `ln -s` | Create symbolic links |
| `nginx -t` | Validate Nginx configuration |
| `nginx -T` | Display Nginx configuration |
| `systemctl reload nginx` | Apply configuration changes |
| `getent hosts` | Verify hostname resolution |
| `curl` | Test HTTP responses |

## Skills Acquired

- Remote deployment workflows
- Secure file transfer
- Production file permissions
- Nginx configuration
- Application version updates
- Independent troubleshooting

## Project Status

Practical deployment completed successfully. Both application versions were tested in a local simulated server

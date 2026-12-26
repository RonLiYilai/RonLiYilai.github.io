---
title: How to deploy on cloud
date: 2026-12-26
tags:
  - Course Note
hide: true
description: deploy to Ubuntu server
---
# result:
Website can be accessed by public IP

# install Node and Git
```bash
sudo apt update
sudo apt install -y nodejs git
node -v
git --version
```
# put the code on the server
```bash
cd ~
git clone https://github.com/UserName/ProjectName.git
cd ProjectName
pwd
```
# write it as a system service
```bash
sudo tee /etc/systemd/system/squad.service >/dev/null <<'EOF'
[Unit]
Description=Football squad app
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/root/football-squad-app
Environment=HOST=0.0.0.0
Environment=PORT=4173
ExecStart=/usr/bin/node server.js
Restart=always

[Install]
WantedBy=multi-user.target
EOF
```
# some commands
```bash
sudo systemctl status squad  //看服务是否在跑
sudo systemctl restart squad //改完server.js重启
sudo systemctl stop squad
sudo journalctl -u squad -f //看日志
```
# Troubleshooting

## SSH test works but connection does not open

Restart SSH Bridge and confirm SSH Bridge Network is connected if the host uses a private IP.

## Linux daemon status

```sh
systemctl status sshbridge-daemon
```

## Network status

```sh
sshbridge --socket=/var/run/sshbridge.sock status
sshbridge --socket=/var/run/sshbridge.sock ip -4
```

## Remove Linux daemon

```sh
sudo systemctl stop sshbridge-daemon
sudo systemctl disable sshbridge-daemon
sudo rm -f /etc/systemd/system/sshbridge-daemon.service
sudo systemctl daemon-reload
sudo rm -f /usr/local/bin/sshbridge-daemon /usr/local/bin/sshbridge
sudo rm -rf /var/lib/sshbridge
```


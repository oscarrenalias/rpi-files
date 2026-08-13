# Raspberry Pi 5 files

Where to place files: Place ```.service``` files in ```/etc/systemd/system```, and run:

```
sudo systemctl daemon-reload
sudo systemctl enable --now <<file>>.service
```

## Common pre-requisites

Docker installed and running.

# Services

## N8N

Requires the latest version of Docker.

## AceStream

Install the AMD64 emulator files before running:

```
sudo apt-get update
sudo apt-get install -y qemu-user-static binfmt-support
```

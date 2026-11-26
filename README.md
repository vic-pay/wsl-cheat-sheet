# WSL2 common actions

## Install

Run cmd as administrator:

    wsl --install --no-distribution

## Settings

Get WSL version and set v2:

    wsl --list --verbose
    wsl --set-default-version 2

Get distro list and set default:

    wsl --list --online
    wsl --set-default Ubuntu-26.04

Install distro:

    >wsl --install -d Ubuntu-26.04 --name ubuntu-test --location D:/WSL/ubuntu-test/ --no-launch
    # or
    >wsl --install -d Ubuntu-26.04 --name ubuntu-test --location D:/WSL/ubuntu-test/ --no-launch --web-download

CPU and RAM limit. Change `$env:USERPROFILE\.wslconfig`:

    [wsl2]
    memory=8GB
    processors=4
    swap=2GB
    localhostForwarding=true

## Start and stop

Get status:

    wsl --status
    wsl --list
    wsl --list --running

Start:

    wsl

Stop:

    wsl --shutdown
    # or
    wsl --terminate ubuntu-test

## Uninstall

    wsl --unregister ubuntu-test

## Other commands

Install commander:

    sudo apt update && sudo apt upgrade
    sudo apt install mc

Install Docker:

    sudo apt install docker.io docker-compose-v2
    sudo usermod -a -G docker victor

Fix permisions on mounted host drive:

    cat /etc/wsl.conf
    
    [automount]
    enabled=true
    options=metadata,uid=1000,gid=1000,umask=022
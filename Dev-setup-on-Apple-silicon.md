# Docker

In Docker Desktop, go to Settings -> Resources, set all resource allocation to max.

# Oracle

## Server

Download Oracle Database 19c for LINUX ARM (aarch64) from https://www.oracle.com/database/technologies/oracle-database-software-downloads.html. Say the downloaded file is at `~/Downloads/LINUX.ARM64_1919000_db_home.zip`.

```bash
git clone https://github.com/oracle/docker-images.git oracle-docker-images
cd oracle-docker-images/OracleDatabase/SingleInstance/dockerfiles/
mv ~/Downloads/LINUX.ARM64_1919000_db_home.zip 19.3.0/
./buildContainerImage.sh -v 19.3.0 -e
```

The built image name should be `oracle/database:19.3.0-ee`.

Now you can run Oracle database using Docker:

```bash
docker run --name oracle -p 1521:1521 -p 5500:5500 -e ORACLE_PWD=123 -e ENABLE_ARCHIVELOG=true -v ./data:/opt/oracle/oradata oracle/database:19.3.0-ee
```

## Client

Download Basic Package (DMG), SQL*Plus Package (DMG) and 
Tools Package (DMG) from https://www.oracle.com/database/technologies/instant-client/macos-intel-x86-downloads.html and run using [Rosetta](https://support.apple.com/en-us/HT211861).

# Dozer

Install [Dev Containers](vscode:extension/ms-vscode-remote.remote-containers) extension in VSCode. In Command Palette, select Dev Containers: Open Folder in Container, and open the dozer repository.
The container is set to use 32GB memory and 10 CPUs. If that's more than your available resources, adjust accordingly.

## Oracle client

Download from https://www.oracle.com/database/technologies/instant-client/linux-arm-aarch64-downloads.html.
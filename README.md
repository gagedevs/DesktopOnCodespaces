# DesktopOnCodespaces (Beta)

DesktopOnCodespaces runs a Linux desktop in a Docker container and lets you
access it from your browser. This project is a work in progress and may have
bugs or incomplete features.

## Requirements

- A GitHub Codespace (or another Linux environment with Docker available)
- Enough disk space to build the desktop image; the image installs a desktop
  environment and can take several minutes to build
- Github Codespaces will warn you that disk space is running low. This is fine. 

## Install and open the desktop

In a new Codespace terminal, clone the repository and run the installer:

```bash
git clone https://github.com/MrGuy987/DesktopOnCodespaces.git
cd DesktopOnCodespaces
./install.sh
```

The installer opens a menu to select a desktop environment and optional apps,
then builds the Docker image and starts the container. When it finishes:

1. Open the **Ports** tab in VS Code.
2. Find port **3000** and open it in your browser. If it is not listed, forward
   port 3000 manually.

The desktop is served over HTTP on port 3000. Keep the port private unless you
intend to share access to the desktop.

### Start it again

After the container has been installed, start it from the Codespace terminal
with:

```bash
docker start DesktopOnCodespaces
```

Then open or refresh port 3000 in the **Ports** tab. To stop the desktop:

```bash
docker stop DesktopOnCodespaces
```

To inspect startup or runtime problems:

```bash
docker logs --tail 100 DesktopOnCodespaces
```

## How it works

1. The Python installer saves the selected desktop environment and apps in
   `options.json`.
2. Docker builds the image from the `Dockerfile`. The build installs the
   selected desktop and apps into the image.
3. The installer starts a container named `DesktopOnCodespaces` and publishes
   container port 3000 as port 3000 in the Codespace.
4. The LinuxServer KasmVNC base image provides the browser-based desktop.
   Docker mounts a `Save` directory next to the repository into `/config` in
   the container, so configuration and files stored there persist when the
   container is recreated.

The container is configured to restart automatically when Docker restarts.
The installed programs are part of the image; changing the installer
selections requires rebuilding the image and recreating the container.

For development, the unstable installer is in [`install-dev.sh`](./install-dev.sh).

# PC-Free — corrected self-hosted Windows VM guide

> **Reality check:** This repository does not provide a hosted cloud PC or free gaming server. It can start a Windows virtual machine only on a separate Linux host with Docker and hardware virtualization (KVM). This setup has no GPU passthrough and is not Roblox-ready; Roblox may also refuse to run inside a virtual machine. GitHub Codespaces and the Manus terminal are not suitable hosts for this project.

This repository includes a sample Docker Compose setup for a Windows VM powered by [dockur/windows](https://github.com/dockur/windows). The VM runs on the machine where Docker is installed. It does not run on GitHub Pages, and the repository does not bundle Windows or Roblox installers.

## Requirements

- An x86-64 Linux host with `/dev/kvm` available and enabled.
- Docker Engine and the Docker Compose plugin (`docker compose`).
- At least 8 GB of host RAM available for the Windows guest; more is recommended.
- At least 70 GB of free disk space for the guest image and Windows updates.
- A valid Windows license for your use case and a stable internet connection.

A remote server also needs a private, secure way for you to connect. Do not expose the Windows web viewer or RDP directly to the public internet. This sample binds the web viewer to `127.0.0.1` by default.

## Start the Windows VM

Use the corrected project folder from the downloadable patch/archive, or a fork/branch that contains these changes. On the Linux host that will run Docker—not on an Android phone or in a Codespace without KVM—open a terminal in the folder containing `compose.yaml`, then run:

```bash
cp .env.example .env
```

Edit `.env` and replace the example Windows username and password with your own strong, unique values. Then start the VM:

```bash
docker compose up -d
docker compose logs -f windows
```

When installation is ready, open `http://127.0.0.1:8006` in a browser on the host. The first Windows installation can take a while. Stop viewing logs with `Ctrl+C`; that does not stop the VM.

Stop the VM without deleting its data:

```bash
docker compose down
```

Start it again later with `docker compose up -d`. Windows data is stored under `./windows/`. Back up that folder before major changes. **Do not run `docker compose down -v` unless you intend to delete the VM's stored data.**

## Remote access

The default Compose file exposes the web viewer on loopback only. For a remote Linux host, connect over a trusted private network, or use an SSH tunnel from a device that has an SSH client:

```bash
ssh -L 8006:127.0.0.1:8006 your-user@your-server
```

Then open `http://127.0.0.1:8006` on that device. Do not change the bind address to `0.0.0.0` or expose port `8006`/`3389` publicly without a properly secured private-access setup and firewall.

## Roblox and performance

Roblox is **not preinstalled**. If you test it in a Windows VM, get the installer only from [Roblox's official download page](https://www.roblox.com/download). Do not download a repackaged Roblox `.exe` or put account credentials in this repository.

This Compose example does not configure GPU passthrough. It is for a basic Windows VM, not medium-graphics gaming. Increasing the VM's RAM or CPU allocation cannot create a GPU, remove streaming latency, or make Roblox accept a VM. Roblox compatibility can change, so test on a supported host before spending money or relying on it. For reliable Roblox play, use the Android Roblox app for native touch controls or a Windows cloud gaming PC that explicitly supports Roblox and has a nearby GPU server.

## Fixing a VM that is slow or stuck

1. Confirm the host has KVM: `test -e /dev/kvm && echo KVM-available || echo KVM-missing`.
2. If KVM is missing, stop here; software emulation can be extremely slow. This repo cannot add KVM or GPU hardware to the host.
3. Check resources with `free -h` and `df -h`; leave enough RAM and storage for the host as well as Windows.
4. Read startup output with `docker compose logs --tail=200 windows`.
5. If Windows itself is unresponsive but the host is healthy, try `docker compose restart windows`. Avoid repeatedly restarting during first boot or updates.
6. Check host CPU, RAM and disk pressure. Assigning more resources than the host has can make the whole machine less responsive.

## Configuration

Edit the `.env` file to set `WINDOWS_VERSION`, `RAM_SIZE`, `CPU_CORES` and `DISK_SIZE`. Do not commit `.env`; it contains your Windows credentials. The checked-in `.env.example` is only a template.

The Compose service uses the upstream `dockurr/windows` image and requires `/dev/kvm` and `/dev/net/tun`. Review that upstream project's documentation for Windows versions, licensing notes, and host compatibility.

## Project files

- `compose.yaml` — sample Windows VM definition.
- `.env.example` — non-secret configuration template.
- `.gitignore` — excludes local credentials and VM disks.
- `quickstart.html` and `docs.html` — setup guidance for the repository.

## License

The PC-Free project is MIT-licensed. The Windows image and any applications installed in the VM have their own licensing and terms.
# How to Set Up a Minecraft Server on a VPS: A Step-by-Step Guide

Setting up a **[Minecraft server on a VPS](https://www.vpsmalaysia.com.my/minecraft-vps-hosting/)** gives you 24/7 uptime, full control over plugins/mods, and predictable costs—provided you match your hardware to Minecraft's single-thread-heavy tick loop and run the JVM inside a supervised `systemd` service. For most communities, a **KVM VPS** with NVMe storage and strong single-core clock speeds beats raw core count.

---

## Sizing Your VPS Before You Install

Minecraft's main server loop is largely single-threaded, so clock speed and memory headroom matter more than dozens of slow vCPUs:

* **Small group (up to ~10 players, vanilla or light Paper):** 2 vCPU, 2–4 GB RAM, 20+ GB NVMe.
* **Medium community (10–30 players or plugins):** 2–4 vCPU, 4–8 GB RAM, 40+ GB NVMe.
* **Modpacks or large networks:** 8–16+ GB RAM (and higher heap ceilings), leaving 1–2 GB free for the OS and backups.

---

## Step-by-Step Setup on Ubuntu Linux

1. **Prepare the VPS and install Java:** 5 min.
Log in over SSH, update packages, and install a headless JRE matching your Minecraft release (Java 21 for 1.20.5–1.21.x; Java 25 for newer 26.1+ builds):

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-21-jre-headless ufw wget

```

*Verification:* Run `java -version` and confirm the major version matches your target Minecraft release.


2. **Create a dedicated system user and folder:** 2 min.
Isolate the server process from `root`:

```bash
sudo useradd -r -m -U -d /opt/minecraft -s /usr/sbin/nologin minecraft
sudo mkdir -p /opt/minecraft/server /opt/minecraft/backups
sudo chown -R minecraft:minecraft /opt/minecraft

```

*Verification:* Check `ls -ld /opt/minecraft/server` to confirm `minecraft:minecraft` ownership.


3. **Download the server JAR and accept the EULA:** 5 min.
Download your chosen server binary—**Paper** (or Purpur) for plugin performance, Fabric/Forge for mods, or the official Mojang JAR for pure vanilla:

```bash
sudo -u minecraft bash -c 'cd /opt/minecraft/server && wget -O server.jar "YOUR_SERVER_JAR_URL"'
sudo -u minecraft bash -c 'cd /opt/minecraft/server && java -Xms1G -Xmx2G -jar server.jar nogui || true'
sudo -u minecraft bash -c 'echo "eula=true" > /opt/minecraft/server/eula.txt'

```

*Verification:* Confirm `/opt/minecraft/server/eula.txt` contains `eula=true` and `server.properties` exists.


4. **Tune server.properties and open firewall ports:** 3 min.
Edit `/opt/minecraft/server/server.properties` to set `motd`, `max-players`, `difficulty`, `view-distance`, and `white-list=true` for private play. Then allow SSH and Minecraft traffic:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 25565/tcp
sudo ufw --force enable

```

*Verification:* Run `sudo ufw status` and verify `22/tcp` and `25565/tcp` are allowed (add `19132/udp` only if bridging Bedrock via Geyser).


5. **Run 24/7 with systemd and G1GC flags:** 5 min.
Create `/etc/systemd/system/minecraft.service` so the server starts on boot, restarts on crashes, and keeps `-Xmx` below total VPS RAM:

```ini
[Unit]
Description=Minecraft Server
After=network-online.target

[Service]
User=minecraft
Group=minecraft
WorkingDirectory=/opt/minecraft/server
ExecStart=/usr/bin/java -Xms2G -Xmx3G -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -jar /opt/minecraft/server/server.jar nogui
Restart=on-failure
RestartSec=15s

[Install]
WantedBy=multi-user.target

```

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now minecraft

```

*Verification:* Run `systemctl status minecraft` and `ss -tlnp | grep 25565` to confirm the process is active and bound.


---

## Post-Launch Hardening & Backups

* **Automate world backups:** Schedule a `cron` job or `systemd` timer that flushes saves (`save-all` via RCON) before archiving `/opt/minecraft/server/world`.
* **Add a DNS A record:** Point a subdomain like `play.yourdomain.com` to your VPS IP so players aren't tied to raw addresses.
* **Watch OOM kills and chunk spikes:** Lower `view-distance` or pre-generate chunks before expanding RAM.

---

## External Links & References

* [Hostini: How to Set Up a Minecraft Java Server on Ubuntu Linux VPS](https://hostini.io/en/tutorials/how-to-set-up-a-minecraft-java-server-on-ubuntu-linux-vps/) — Walkthrough covering `systemd` units, `ufw` rules, and `cron` backups.
* [CubePath: Minecraft Server Configuration on Linux](https://cubepath.com/docs/use-cases/minecraft-server-configuration-on-linux) — Guide to RCON administration, `systemd` timers, and port/OOM diagnostics.
* [Serververse: How to Host a Minecraft Server on a VPS](https://www.serververs.com/blog/minecraft-server-on-vps/) — Notes on Java 21/25 requirements, Paper JARs, and Geyser Bedrock ports.
* [MambaHost: Game Server Hardware Calculator](https://www.mambahost.com/tools/game-server/hardware-calculator/) — Quick reference for estimating RAM and CPU headroom by player count and mods.

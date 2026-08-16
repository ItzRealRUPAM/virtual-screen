# virtual-screen

# Turn Your Old Tablet & Chromebook Into Wireless Second Monitors (Linux / Hyprland)

Ever wanted Spacedesk (the Windows app that turns a tablet into a second monitor), but on Linux? This is a **free, no-install-on-tablet-required, on-demand** way to do exactly that — with support for **two devices at once** (e.g. an Android tablet AND a Chromebook).

No permanent background service. Nothing runs until you tell it to. Two commands, `screen3` to start, `screenoff` to stop — clean every time.

> Built and tested on **Omarchy Linux** (Arch + Hyprland/Wayland). Should work on any Hyprland/wlroots-based Wayland setup with minor tweaks.

---

## What This Actually Does

- Your PC creates a temporary "virtual monitor" (a screen that doesn't physically exist)
- A tool called **wayvnc** streams that virtual screen over your home WiFi
- Your tablet connects to it using a normal VNC app
- Your Chromebook connects to it using just a web browser (via a tool called **noVNC**)
- When you're done, one command removes everything — no leftovers, no background processes

---

## Requirements

- A Linux PC running **Hyprland** (Wayland) — e.g. Omarchy Linux
- An Android tablet (old one is fine) **or** a Chromebook — or both
- Both devices on the **same WiFi network** as your PC

---

## Part 1 — One-Time Setup (do this once, ever)

### Step 1: Install wayvnc

Open a terminal and run:

```bash
sudo pacman -S wayvnc
```

This streams your screen over the network. It won't run in the background — it only starts when you tell it to.

### Step 2: Install noVNC (lets browsers connect, no app needed)

```bash
git clone https://github.com/novnc/noVNC.git ~/noVNC
```

This downloads a small toolkit that lets any web browser act as a VNC viewer — perfect for Chromebooks, which can't install regular apps.

### Step 3: Allow the required ports through your firewall

```bash
sudo ufw allow 5900/tcp
sudo ufw allow 5901/tcp
sudo ufw allow 6080/tcp
```

- `5900` — VNC stream for device #1 (e.g. tablet)
- `5901` — VNC stream for device #2 (e.g. Chromebook)
- `6080` — the web address your Chromebook's browser will open

### Step 4: Install a VNC viewer app on your Android tablet

From the Play Store, install **VNC Viewer by RealVNC** (free).

Open the app once, tap **+** to add a new connection, and enter your PC's local IP address (see Step 6 below for how to find it). Save it — you won't need to re-enter it again.

### Step 5: Bookmark the browser link on your Chromebook

No app needed. In Chrome on your Chromebook, once your PC is running the setup (see Part 2), you'll visit:

```
http://YOUR-PC-IP:6080/vnc.html
```

Bookmark that page (Ctrl+D) so you can reopen it in one click each time.

### Step 6: Find your PC's local IP address (you'll need this once)

```bash
ip a
```

Look for a line like `inet 192.168.x.x` under your network adapter (e.g. `enp2s0` for wired, or `wlan0` for WiFi). That's your PC's address — use it in both the tablet app and the Chromebook bookmark above.

### Step 7: Add the two magic commands (`screen3` and `screenoff`)

Open your shell config file. If you use **zsh** (default on Omarchy):

```bash
nano ~/.zshrc
```

If you use **bash** instead, use `nano ~/.bashrc`.

Scroll to the very bottom and paste this exactly:

```bash
unalias screen3 screenoff screentwo 2>/dev/null

screen3() {
  hyprctl output create headless
  sleep 1
  hyprctl output create headless
  sleep 1
  local tablet=$(hyprctl monitors -j | grep -o 'HEADLESS-[0-9]*' | sort -u | tail -2 | head -1)
  local chromebook=$(hyprctl monitors -j | grep -o 'HEADLESS-[0-9]*' | sort -u | tail -1)
  wayvnc -o "$tablet" -S /tmp/wayvnc1.sock 0.0.0.0 5900 &
  sleep 1
  wayvnc -o "$chromebook" -S /tmp/wayvnc2.sock 0.0.0.0 5901 &
  sleep 1
  ~/noVNC/utils/novnc_proxy --listen 6080 --vnc localhost:5901 &
}

screenoff() {
  hyprctl dispatch focusmonitor HDMI-A-1
  pkill wayvnc
  sleep 1
  kill %1 %2 %3 2>/dev/null
  sleep 1
  for m in $(hyprctl monitors -j | grep -o 'HEADLESS-[0-9]*'); do
    hyprctl output remove "$m"
    sleep 1
  done
}
```

> **Important:** Replace `HDMI-A-1` in the `screenoff` function with the name of **your own real monitor**. Find it by running `hyprctl monitors` and looking at the first monitor listed (the one that isn't named `HEADLESS-...`).

Save and exit: **Ctrl+O**, **Enter**, **Ctrl+X**.

Then close your terminal completely and open a fresh one so the changes take effect.

**Setup is now done — forever.** Everything below is what you'll actually do day-to-day.

---

## Part 2 — Daily Use (every time you need it)

### To start (turns on both screens):

```bash
screen3
```

Wait about 5 seconds for it to fully start.

**On your tablet:** Open RealVNC Viewer, tap your saved connection.

**On your Chromebook:** Open your bookmarked page (`http://YOUR-PC-IP:6080/vnc.html`).

Each device now shows its **own independent second screen** — not a mirror of each other.

### To move a window onto the new screen:

```
Super + Shift + Right Arrow
```

(Standard Hyprland shortcut to send focus/workspace to the next monitor.)

### To stop (back to totally normal):

```bash
screenoff
```

This removes both virtual screens completely and shuts down the streaming — nothing is left running, and your PC goes back to exactly one monitor.

> ⚠️ **Always use `screenoff` to stop — never just close the terminal window.** Closing the window alone leaves the virtual screens running invisibly, which causes your mouse to "jump" into empty workspaces that no longer show anything. If that happens, run `screenoff` and it'll clean everything up.

---

## Troubleshooting

**Tablet/Chromebook shows "connecting..." forever or times out**
Your firewall is likely blocking the port. Re-run:
```bash
sudo ufw allow 5900/tcp && sudo ufw allow 5901/tcp && sudo ufw allow 6080/tcp
```

**Mouse jumps into extra empty workspaces**
A virtual screen was left behind from an earlier session that wasn't closed with `screenoff`. Clean it up manually:
```bash
for m in $(hyprctl monitors -j | grep -o 'HEADLESS-[0-9]*'); do hyprctl output remove "$m"; done
```

**`wayvnc: Another wayvnc process is already running`**
Each simultaneous wayvnc instance needs its own control socket (the `-S /tmp/wayvnc1.sock` part in the script above). Make sure you copied the full `screen3` function exactly as written.

**Hyprland crashes / restarts when running `screenoff`**
This happens if focus is still on the virtual screen when it's removed. The fix is already built into the script above (`hyprctl dispatch focusmonitor HDMI-A-1` at the start of `screenoff`) — just make sure you replaced `HDMI-A-1` with your actual monitor's name.

**`screen3` runs the old broken version even after editing the file**
Check which shell you're actually using — Omarchy defaults to **zsh**, not bash. Edits to `~/.bashrc` won't apply if you're in zsh. Confirm with:
```bash
echo $SHELL
```
Then edit the matching file (`~/.zshrc` or `~/.bashrc`) accordingly. Also check for a stray `alias` with the same name overriding your function:
```bash
type screen3
```
It should say `screen3 is a shell function`, not `is an alias for...`.

---

## Why Not Just Use Spacedesk-style Mirroring?

Mirroring shows the *same* image on your tablet as your PC screen — not very useful. This setup creates genuinely separate virtual displays, so you can drag different windows onto each device and use them as real extra workspace, exactly like a physical second monitor.

---

## Credits / Tools Used

- [wayvnc](https://github.com/any1/wayvnc) — VNC server for wlroots/Hyprland compositors
- [noVNC](https://github.com/novnc/noVNC) — browser-based VNC client (no app needed)
- [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) — Android VNC client

---

## License

MIT — do whatever you want with this, just don't blame me if your Hyprland session gets grumpy. 😄

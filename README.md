# scripts
A collection of scripts for automating system administration, fixing OS edge-cases, and daily workflows.

---

## 📜 Scripts

- [`flatpak-keepassxc-bridge.sh`](#flatpak-keepassxc-bridgesh) — Fixes KeePassXC-Browser native messaging when both Brave and KeePassXC are Flatpaks.

---

## `flatpak-keepassxc-bridge.sh`

**Script:** [View source](./flatpak-keepassxc-bridge.sh)

**Issue:** Chromium cannot launch `keepassxc-proxy` from inside KeePassXC's Flatpak sandbox. This script creates a `flatpak-spawn` wrapper, grants Brave access, and registers the native messaging host.

**Requires:**
- `flatpak`
- `com.brave.Browser`
- `org.keepassxc.KeepassXC`

**Usage (as user, not root):**

```bash
chmod +x flatpak-keepassxc-bridge.sh
./flatpak-keepassxc-bridge.sh
```

Fully quit Brave (`flatpak ps`), relaunch, and reconnect the extension. Safe to re-run.

**Revert:**

```bash
rm ~/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser/keepassxc-proxy-wrapper.sh
rm ~/.var/app/com.brave.Browser/config/BraveSoftware/Brave-Browser/NativeMessagingHosts/org.keepassxc.keepassxc_browser.json
flatpak override --user --reset com.brave.Browser  # resets all user overrides for Brave
```

---

## 📄 License

MIT — see [LICENSE](./LICENSE).
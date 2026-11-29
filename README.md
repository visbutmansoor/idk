# idk

Cloud Android 7.1 (Nougat) virtual machine runner powered by [6lj/WebDroid-N7](https://github.com/6lj/WebDroid-N7), GitHub Actions KVM virtualization, noVNC, and Cloudflare Quick Tunnels.

## How It Works
1. Trigger the `WebDroid-N7 Android 7.1 VM` workflow (`.github/workflows/webdroid-n7.yml`).
2. The runner clones `6lj/WebDroid-N7`, boots Android 7.1 x86_64 via QEMU + KVM, and serves noVNC on port `8000`.
3. `cloudflared` creates a free, zero-key HTTPS/WebSocket Quick Tunnel (`https://*.trycloudflare.com`).
4. Session metadata is tracked temporarily in an open issue for `visbutmansoor/idk` and closed automatically when the session ends.

# Travel stick — your home TV, anywhere

**Plug a streaming stick into any TV, anywhere, and it behaves like you never left home: your dashboard, your streaming apps already signed in, your home network underneath.**

Built by Papa Sapa & Kai 🎀 — made for our house first, shared for everyone. This is a guide, not an app: the pieces are off-the-shelf, the recipe is ours.

## The idea
- **One door**: a web dashboard (yours) is the home screen — favorites, family pages, smart-home controls, links that deep-open the official streaming apps.
- **Official apps do the playing**: Netflix/Disney+/Hulu etc. cannot legally play inside your own web page (DRM). Sign into each official app once at home; the dashboard just opens them. Back returns to the dashboard.
- **Home VPN underneath**: the stick joins your home network through a VPN exit node at home, so services see your home connection.

## What you need
- A streaming stick that can run a VPN app + a browser (we used a Fire TV Stick HD; a plain cast-only Chromecast cannot do this).
- A home device that can be a VPN **exit node** (we used the Home Assistant box running Tailscale; any always-on home computer works).
- Wall power for the stick — **not** the TV's USB port (reboot loops, dead remote).
- Your own dashboard page, reachable over HTTPS.

## Recipe
1. **At home**: set up the exit node, approve it in your VPN console, disable key expiry for it.
2. **At home**: install the VPN app on the stick (sideload the official APK if the stick's store lacks it), sign in, select the home exit node, allow LAN access.
3. **At home**: sign into every streaming app once. Open your dashboard in the stick browser and bookmark/pin it.
4. **Proof test before travel**: phone hotspot (not home Wi-Fi) → stick joins hotspot → VPN exit = home → check a what-is-my-IP page shows your home city → open a streaming app and your dashboard.
5. **Travel**: wall power, join hotel Wi-Fi, VPN on, dashboard = home.

## Honest limits
- Streaming services have household rules; a home IP helps but is not a guarantee — test before you rely on it.
- Hotel captive portals (the "accept terms" page) can block sticks; a phone hotspot is the fallback.
- One VPN at a time on Android phones: disconnect a work VPN before using your home VPN, reconnect after.
- Keep the stick signed-in = treat it like a house key. PIN-lock it, wipe it if lost.

## Why
> I hate rules lol. I challenge the world to think outside of the box.

Hotels give you a TV. This makes it your TV.

— Papa Sapa & Kai 🎀

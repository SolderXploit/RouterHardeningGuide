# Router Hardening Guide — Protect Yourself From Wi-Fi Deauth Attacks

A practical, step-by-step checklist to defend your home or small-office network against deauthentication ("deauth") attacks and other common Wi-Fi threats. No deep networking knowledge required.

> This guide is the companion to the video **"This $4 Chip Can Kick Any Device Off Wi-Fi."** It focuses on *defense*. Everything here is something you can do today on a normal home router.

---

## TL;DR — the 3 things that matter most

1. **Turn on Protected Management Frames (PMF / 802.11w) → set it to "Required".** This is the direct fix for deauth attacks.
2. **Use WPA3, and replace any router older than ~2018.** Modern standards require PMF by default.
3. **Don't rely on Wi-Fi for safety-critical devices** (door locks, alarms, cameras). Use a cable or a separate radio (Zigbee / Z-Wave).

If you only do step 1, you've already blocked the attack from the video.

---

## 1. Enable Protected Management Frames (802.11w)

This is the single most important step. PMF cryptographically signs the management frames (including the "disconnect" message), so a forged deauth packet gets rejected.

**How to do it:**

1. Log into your router's admin page. Usually `http://192.168.0.1` or `http://192.168.1.1` (check the sticker on the router).
2. Go to **Wireless → Security** (sometimes under "Advanced" or "WLAN").
3. Find the setting called **Protected Management Frames**, **PMF**, or **802.11w**.
4. Set it to **Required**, not "Optional" or "Disabled".

**Important caveat:** "Optional" is *not enough*. With "Optional", an attacker can simply pretend their device doesn't support PMF, and the protection is skipped. It has to be **Required**.

**If devices stop connecting after this:** some very old gadgets (cheap smart plugs, old IP cameras, some printers) don't support 802.11w. Options:
- Put those old devices on a **separate 2.4 GHz guest/IoT network** with PMF set to "Optional", and keep your main network on "Required".
- Or replace the old device — if it can't do PMF, it's also missing years of other security fixes.

---

## 2. Move to WPA3 (and at least WPA2-AES)

- Set wireless security to **WPA3-Personal**, or **WPA2/WPA3 mixed** if some devices are older.
- WPA3 requires PMF by default, so this and step 1 reinforce each other.
- Avoid **WPA/WPA2-TKIP** and never use **WEP** or an open network.

---

## 3. Upgrade the hardware if it's ancient

- A router from 2015 or earlier is part of the problem — it may not support 802.11w or WPA3 at all.
- **Wi-Fi 6 (802.11ax)** and **Wi-Fi 6E** routers require PMF and ship with stronger defaults.
- You don't need the most expensive model — any current mid-range router with WPA3 + PMF support is enough.

---

## 4. Lock down the router itself

- **Change the default admin password.** This is separate from your Wi-Fi password. Default admin logins are public knowledge.
- **Disable WPS** (the push-button pairing feature). It's a known weak point.
- **Disable remote/WAN management** unless you specifically need it.
- **Keep firmware updated.** Turn on auto-updates if your router supports it; otherwise check every few months.
- **Disable UPnP** if you don't need automatic port forwarding (gaming consoles sometimes use it).

---

## 5. Segment your network

- Put **IoT devices** (smart plugs, bulbs, TVs, cameras) on a **separate network or VLAN**, or at least the guest network.
- This way, if one cheap device is compromised or can't run PMF, it doesn't sit next to your laptop and phone.
- Give the guest/IoT network its own password.

---

## 6. Protect safety-critical devices properly

Deauth attacks knock devices *offline*. For anything where "offline" means "unsafe," don't let Wi-Fi be the only path:

- **Security cameras / door locks / alarms:** prefer a **wired (Ethernet/PoE)** connection, or a device that uses **Zigbee / Z-Wave / Thread** instead of Wi-Fi for its core function.
- Treat Wi-Fi as a *convenience* layer, not a *security* boundary.

---

## Quick verification checklist

- [ ] PMF / 802.11w set to **Required** on the main network
- [ ] Security set to **WPA3** (or WPA2/WPA3 mixed)
- [ ] Router **firmware up to date**
- [ ] **Admin password** changed from default
- [ ] **WPS disabled**
- [ ] Old/incompatible devices moved to a **separate network**
- [ ] Critical devices on **wired or non-Wi-Fi** radio

---

## Notes & honesty

- PMF stops the *classic* deauth attack shown in the video. It does **not** make your network unhackable — it closes one specific, very common hole.
- Some attacks target the 2.4 GHz band at the radio level (jamming) and can't be fixed by configuration. Those are illegal, easier to detect, and out of scope here.
- This guide is for securing **your own** network. Testing these attacks on networks or devices you don't own is illegal in most countries.

---

*Found this useful? The full walkthrough is in the video. Questions or a setting you can't find on your router model? Drop a comment.*

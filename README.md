# 🛠️ iPad Mac Sidecar Touch Fix — The Full Journey

> **Sidecar extended display stopped working after a single-touch input experiment injected a dylib into macOS system processes. This repo documents the full journey, root cause, and fix — and asks the community for help enabling single touch input the RIGHT way.**

---

## 🧭 Background

I wanted to use my iPad as an extended Mac display via Sidecar AND have single-finger touch input work as a mouse pointer on that display.

To experiment with single touch input routing, a DYLD_INSERT_LIBRARIES dylib was injected into the Sidecar system agents. This broke Sidecar's extended display completely — while keyboard and mouse continued working fine.

---

## 🔬 What We Tried (The Experiment)

- Created /Library/sidecar_patch.dylib
- Created /Library/LaunchAgents/com.apple.sidecar-hid-relay.override.plist with DYLD_INSERT_LIBRARIES
- Also modified /System/Library/LaunchAgents/com.apple.sidecar-hid-relay.plist directly (SIP-protected system plist)

---

## 💥 What Broke

sidecar-display-agent crashed on every launch with SIGBUS. Exit codes: -6, -9, -10, -15 in a crash loop.

Keyboard and mouse kept working because Bluetooth HID uses a completely separate path that bypasses sidecar-display-agent entirely.

---

## 🔍 Root Cause Chain

DYLD_INSERT_LIBRARIES injected into sidecar-display-agent
  → sidecar_patch.dylib causes SIGBUS (bad memory access)
  → sidecar-display-agent crashes on every launch
  → Sidecar tries to connect → agent crashes → drops immediately
  → Extended display = broken, keyboard/mouse = fine

---

## ✅ The Fix (Working Workaround)

The dylib reference survived file deletion because it was embedded in the SIP-protected system plist:
/System/Library/LaunchAgents/com.apple.sidecar-hid-relay.plist

Fix: Create a clean user-level LaunchAgent override WITHOUT DYLD_INSERT_LIBRARIES.

Save to ~/Library/LaunchAgents/com.apple.sidecar-display-agent.override.plist:

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.apple.sidecar-display-agent</string>
    <key>Program</key>
    <string>/usr/libexec/SidecarDisplayAgent</string>
    <key>MachServices</key>
    <dict>
        <key>com.apple.sidecar-display-agent</key>
        <true/>
    </dict>
    <key>EnableTransactions</key><true/>
    <key>EnablePressuredExit</key><true/>
    <key>ProcessType</key><string>Interactive</string>
</dict>
</plist>

Then run:
  launchctl unload /System/Library/LaunchAgents/com.apple.sidecar-hid-relay.plist
  launchctl load ~/Library/LaunchAgents/com.apple.sidecar-display-agent.override.plist

Result: sidecar-display-agent runs with exit code 0. Sidecar works again.

---

## 🔒 Permanent Fix (Requires SIP Disable — TODO)

1. Boot Recovery Mode (hold Power on Apple Silicon)
2. Utilities > Terminal > csrutil disable > restart
3. In Terminal: sudo plutil -remove EnvironmentVariables /System/Library/LaunchAgents/com.apple.sidecar-hid-relay.plist
4. Boot Recovery again > csrutil enable > restart

---

## 🙋 Asking for Community Help

The ORIGINAL GOAL is still unsolved:
> How do you enable iPad single touch input on Mac WITHOUT breaking Sidecar?

### What does NOT work ❌
- DYLD_INSERT_LIBRARIES into sidecar-display-agent → breaks display pipeline
- Modifying duetexpertd behavior → causes connection drops

### What MIGHT work 🔬 (needs your expertise)
- IOKit HID event taps at user level (not kernel injection)
- CGEventTap to intercept and reroute touch events from iPad
- MultitouchSupport.framework private APIs
- A separate HID driver registering iPad as independent touch device

### We need people with experience in:
- macOS HID / IOKit architecture
- Sidecar / Continuity / Duet internals  
- Writing safe input remapping tools on macOS
- Reverse engineering SidecarDisplayAgent or duetexpertd

👉 Open an Issue, PR, or Discussion — any insight is hugely welcome!

---

## 🖥️ System Info

- Mac: Apple M3 MacBook Pro
- macOS: Sequoia
- iPad: Connected via Sidecar (WiFi + Bluetooth)
- Symptom: Sidecar display fails after dylib injection experiment
- Keyboard/Mouse via iPad: Works fine (separate HID path)

---

## 📜 License

MIT — use freely, just help fix it!

---

*Journey documented with Claude (Anthropic) — debugging macOS internals one daemon at a time.*

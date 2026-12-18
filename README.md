# NotchFold

**Native macOS Menu Bar Organizer Around the MacBook Notch**

NotchFold tucks overflowing menu bar icons cleanly into a floating Fan or Capsule shelf around your MacBook notch — built natively with AppKit, 100% offline, and signed & notarized by Apple.

- **Zero Screen Recording Permission**: Uses only local Accessibility access to read tucked menu bar icons and trigger native menus — never captures your screen or logs keystrokes.
- **100% Offline**: Zero network requests, zero telemetry, zero third-party SDKs.
- **Universal Binary**: Native support for both Apple Silicon (`arm64`) and Intel (`x86_64`) Macs.
- **Signed & Notarized**: Signed with Apple Developer ID and notarized & stapled by Apple Gatekeeper.

---

## Download / 下载安装

Download the latest Apple-notarized Universal `.dmg` from **[Releases](../../releases/latest)**:

- **Asset**: `NotchFold-1.0.0-universal.dmg`
- **SHA-256**: `9820ac049d3b03bc9367618fae88729017b2e6c45c01c41bb8bebca083751421`

### Installation / 安装步骤
1. Open `NotchFold-1.0.0-universal.dmg` and drag **NotchFold.app** into **Applications**.
2. Launch **NotchFold** and grant **Accessibility** permission when prompted (`System Settings → Privacy & Security → Accessibility`).

### Verify Checksum & Apple Notarization / 校验安装包
```bash
shasum -a 256 -c NotchFold-1.0.0-universal.dmg.sha256
spctl --assess --type open --context context:primary-signature -v NotchFold-1.0.0-universal.dmg
```

---

## Privacy Policy & Support / 隐私政策与反馈

- **Privacy Policy / 隐私政策**: [PRIVACY.md](./PRIVACY.md)
- **Bug Reports & Feedback / 问题反馈**: Please open an issue in **[Issues](../../issues)**.

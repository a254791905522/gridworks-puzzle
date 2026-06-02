# Gridworks Puzzle — App Store Submission Checklist

## App Metadata

| Field | Value | Status |
|-------|-------|--------|
| App Name | Gridworks Puzzle | Done |
| Subtitle | Blueprint your way. | Done |
| Bundle ID | com.gridworks.puzzle | Done |
| Version | 1.0 | TBD |
| Build | 1 | TBD |
| Primary Category | Games > Puzzle | TBD |
| Secondary Category | Games > Strategy | TBD |
| Age Rating | 4+ | TBD |
| Price | Free | TBD |

## Screenshots (Required)

### 6.5\" Display (iPhone 11 Pro Max, iPhone 14 Pro Max, etc.)
- [x] Screenshot 1 — Main Menu (`screenshots_65/menu.png`)
- [x] Screenshot 2 — Level Select (`screenshots_65/level.png`)
- [x] Screenshot 3 — Gameplay 1 (`screenshots_65/game1.png`)
- [x] Screenshot 4 — Gameplay 2 (`screenshots_65/game2.png`)
- [x] Screenshot 5 — Success (`screenshots_65/success.png`)

### 5.5\" Display (iPhone 8 Plus, iPhone SE 3rd gen)
- [x] Screenshot 1 — Main Menu (`screenshots_55/menu.png`)
- [x] Screenshot 2 — Level Select (`screenshots_55/level.png`)
- [x] Screenshot 3 — Gameplay 1 (`screenshots_55/game1.png`)
- [x] Screenshot 4 — Gameplay 2 (`screenshots_55/game2.png`)
- [x] Screenshot 5 — Success (`screenshots_55/success.png`)

### App Preview Video (Optional)
- [ ] 15–30 second video for 6.5\" display
- [ ] 15–30 second video for 5.5\" display

## App Icon

- [ ] 1024×1024 px App Store icon (no transparency, no alpha channel)
- [ ] All required Xcode Asset Catalog icon sizes generated

## Build & Archive

- [x] Debug build passes on simulator
- [x] Release build passes on simulator
- [x] Symbol shaping verified (original class names absent from Release binary)
- [x] Signing settings validated (`check-signing` passes)
- [ ] Xcode Apple ID login configured
- [ ] Archive builds successfully in Xcode
- [ ] Archive passes App Store validation
- [ ] App uploaded to App Store Connect

## App Store Connect

- [ ] New app record created in App Store Connect
- [ ] App name reserved/available
- [ ] Privacy policy URL set (use published Vercel URL)
- [ ] Support URL set
- [ ] Marketing URL set (optional)
- [ ] App description written (max 4000 chars)
- [ ] Keywords entered (max 100 chars)
- [ ] Promotional text written (max 170 chars, optional)
- [ ] What’s New text written (for updates)
- [ ] App Review Information filled:
  - [ ] Contact first name / last name
  - [ ] Phone number
  - [ ] Email address
  - [ ] Demo account (if applicable)
  - [ ] Notes for reviewer
- [ ] Content Rights / No third-party content declared

## Legal & Compliance

- [x] Privacy policy page generated (`privacy.html`)
- [ ] Privacy policy published to public URL
- [ ] App does not use encryption requiring ERN (ITAR/EAR review)
- [ ] No known intellectual property conflicts

## Marketing Website

- [x] Landing page generated (`index.html`)
- [ ] Landing page deployed to public URL
- [ ] Custom domain configured (optional)

## Post-Launch

- [ ] App Store page live
- [ ] Social media announcement drafted
- [ ] Friends & family beta feedback collected
- [ ] First update planned (if any)

---

## Quick Reference Commands

### Simulator Build
```bash
xcodebuild -project GridworksPuzzle.xcodeproj \
  -scheme GridworksPuzzle \
  -configuration Debug \
  -sdk iphonesimulator \
  -derivedDataPath DerivedData \
  clean build CODE_SIGNING_ALLOWED=NO
```

### Release Simulator Build
```bash
xcodebuild -project GridworksPuzzle.xcodeproj \
  -scheme GridworksPuzzle \
  -configuration Release \
  -sdk iphonesimulator \
  -derivedDataPath DerivedDataRelease \
  clean build CODE_SIGNING_ALLOWED=NO
```

### Archive
```bash
xcodebuild -project GridworksPuzzle.xcodeproj \
  -scheme GridworksPuzzle \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  -archivePath "$PWD/build/GridworksPuzzle.xcarchive" \
  -allowProvisioningUpdates \
  archive
```

### Verify Archive Team
```bash
plutil -p "build/GridworksPuzzle.xcarchive/Info.plist" | grep 'Team\|ApplicationProperties\|SigningIdentity'
```

### Verify Symbol Shaping
```bash
BIN="DerivedDataRelease/Build/Products/Release-iphonesimulator/GridworksPuzzle.app/GridworksPuzzle"
strings "$BIN" | grep -E 'SSBlockArchitectScene|SSBlockArchitectAnchor|SSBlockArchitectFragment' || echo "PASS: original names not found"
```

---

Generated: 2026-06-02

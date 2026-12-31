# Changelog

All notable changes to `@octetproof/react-native` are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/).

This package has its own version and pins an exact native SDK version. From
1.0.0 the **major** always matches the native SDK's; while this package is 0.x
the two majors are independent. Minor and patch always move independently, so a
JavaScript-side fix does not require a new SDK release. Every entry below names
the native SDK version it was released against.

## [0.2.0] — 2026-12-31

> 0.2.0 uses native SDK **4.0.0** on both platforms. Read _Changed (breaking)_ before
> upgrading.

### Changed (breaking)
- **Update `octet-verify` to 1.11.0 before you ship this version.** Every proof now commits
  the licence it was made under. Verifiers at 1.10 and older report every 4.0 proof as a
  semantic-binding failure. 1.11.0 also verifies 3.x proofs, so update it first. The current
  release is 1.16.1.
- **Background proofs are on by default.** The SDK keeps working while your app is closed when
  your app is set up for background location on each platform. Without that setup it works
  only while your app is open and logs a warning naming what is missing. To turn it off, pass
  `background: 'off'` to `Octet.start`. See "Working while your app is closed" in
  INTEGRATION.md.
- **With `background: 'off'`, the SDK stops when your app leaves the screen** and starts
  again when your app is back. On Android it used to keep collecting until `close()`. While
  it is stopped, asking for a proof returns a cached proof, `STALE_FIX` when the cached proofs
  are older, or `NO_FIX` when there is none.

### Added
- **Android: set the location notification.** `advanced.foregroundNotification` sets the
  title, text, small icon (a drawable name from your app), channel ID and channel name of the
  notification Android shows while the SDK collects location in the background. Every field is
  optional. An unset one keeps the SDK's default. Ignored on iOS.
- **Circle and area answers at `PLAUSIBLE`.** `advanced.acceptPlausibleContainment` (default
  `false`) lets `contains()` and disc questions answer from a `PLAUSIBLE` proof, as the native
  SDKs already allow. With it on, a `'YES'` can be `VERIFIED` or `PLAUSIBLE`, so read
  `spoofing_verdict` when you need the stronger tier. See "Circle and area answers" in
  INTEGRATION.md.
- **Verdict categories.** Where Octet has enabled the assurance tier for your licence,
  `proof.verdict_category` gives `spoofing_verdict` as a category from 1 (`'CONTRADICTED'`) to
  5 (`'HIGH'`). The proof itself is unchanged. Don't present level 1 or 2 to a person as an
  accusation. See "Verdict categories" in INTEGRATION.md.
- **Android: `advanced.playIntegrityEnabled`** turns Play Integrity tokens in proofs on.
- **`OctetRegion.cellSet`** with the `S2Cell` type (16-digit hex strings): a canonical set of
  S2 cells as a query region, answered on the device.
- **Subdivisions answer worldwide.** Subdivision questions answer at the first level of
  ISO 3166-2 in every country that has one (for example `GB-ENG`, French regions, German
  states), decided on the device, the same way in direct and gateway mode. They used to answer
  only in the United States. An overseas territory answers its own subdivision code (for
  example `FR-NC` for New Caledonia), and its country answer stays the territory's own code.

### Changed
- **Android: two permissions are now yours to declare.** The native SDK no longer adds
  `FOREGROUND_SERVICE_LOCATION` or `ACTIVITY_RECOGNITION` to your app. Without them it collects
  location only while your app is on screen and leaves step and motion data off. Proofs taken
  on screen work the same. `'detailed'` needs `FOREGROUND_SERVICE_LOCATION`. Declare the ones you need in your app's manifest, or under
  `android.permissions` in `app.json` on Expo. See "Permissions" in INTEGRATION.md.
- **Android: Play Integrity in proofs is off by default.** Set
  `advanced.playIntegrityEnabled: true` if your backend decodes Play Integrity tokens from
  proofs. Proofs still carry the hardware key attestation. With it on, a token in a proof can
  be up to an hour old.
- **`Octet.start` has a new `BOOTSTRAP_FAILED` reason, `LICENSE_ID_NOT_CANONICAL`.** It fails
  with it when the licence it activated can't be committed into proofs. Contact Octet support
  if you see it.
- **City, circle and box claims no longer reveal where the device is.** A proof's claimed region
  is now a fixed area that contains the device, not an area centred on it. If you show the claim
  on a map, label it as an area, not as the user's position. A circle query near the edge of its
  circle answers `'INDETERMINATE'` more often. Small circles bottom out at about 50 m:
  `contains(center, tol)` and circle queries can't confirm a radius much below that (more when
  the fix is less accurate), and answer unknown instead.
- **A city query now answers unknown instead of no.** `isWithin(OctetRegion.city(...))` returns
  `'INDETERMINATE'`, because a proof does not name the city the device is in. Treat it as
  unknown, not as outside.
- **Ellipse queries answer `YES` or `NO`.** Queries with an ellipse whose axes differ used to
  answer `INDETERMINATE` with reason `NOT_YET_RELEASED`. They now answer `YES` or `NO`, and
  `INDETERMINATE` when the proof can't settle the question.
- **Android: devices without a SIM card reach the same proof levels as devices with one.**
- **Rooted and jailbroken devices are handled the same on iOS and Android.** A single sign of
  root or jailbreak lowers a proof's assurance but no longer refuses it. The SDK refuses with
  `TAMPERING` when other evidence confirms it, or when a hooking tool is injected into your
  app. On Android, root used to have no effect on a proof. If your app must deny every rooted
  or jailbroken device, enforce that in your own policy.
- **`OctetRegion` has new shapes.** A `switch` over `OctetRegion['shape']` that checks for
  exhaustiveness needs them too.
- **Android: a country proof can now be `VERIFIED`.** When the phone has an independent
  satellite fix, a country proof can reach `VERIFIED`. Other claims, and every proof on iOS,
  are still `PLAUSIBLE` at best.
- **Release downloads are verified with cosign 3 or later.** The checksum signature is now
  one `SHASUMS256.txt.sigstore.json` bundle instead of a `.sig` and `.pem`, and each release
  adds signed SLSA build provenance for the tarball. If you verify downloads by hand, update
  your commands from INTEGRATION.md.
- **`ConfidenceSummary` and `overall_score` are no longer deprecated, and `overall_score` is
  always `0` in this release.** They stay in the API so code that reads them keeps working,
  whatever your licence enables.
- **Licence terms.** This release ships under the Octet mobile SDK terms v01.04.2027:
  https://octetproof.com/terms/mobile/v01.04.2027/
- **A subdivision answer needs 1.5 km of clearance from an internal border** (was 400 m).
  Near the border between two subdivisions of the same country, a subdivision question answers
  `INDETERMINATE` until the device's accuracy area is at least 1.5 km from that border. US state
  questions near a state line return this answer more often. Country answers are unchanged.
- **The SDK is larger.** A larger border map for worldwide subdivisions adds about
  4 MB to an Android APK and 6 MB to an iOS app.

### Deprecated
- **`OctetRegion.polygonSet`.** Use `OctetRegion.cellSet` for new code. Existing code keeps
  working, and verifiers keep accepting `polygon_set` regions.

### Removed
- **`OctetConfig.licenseKey`** (deprecated in 0.1.0). Remove it from the config you pass to
  `Octet.start`. Activation is unchanged.
- **`spoofing_risk_score` and `flags` on `ConfidenceSummary`** (deprecated in 0.1.0). `confidence`
  now carries only `overall_score`. Remove code that reads them.

### Known limitations
- **What a proof can answer.** Circle, ellipse, box and city-level answers at `PLAUSIBLE`
  need `advanced.acceptPlausibleContainment: true`, otherwise they answer `INDETERMINATE`
  (`INSUFFICIENT_PRECISION`). Subdivision questions in 43 countries answer `INDETERMINATE`
  (`REGION_UNRESOLVED`). The upgrade guide lists them. City questions by name answer `INDETERMINATE`
  (`NO_PROOF_AT_RESOLUTION`): ask with a circle around the city instead. A circle smaller
  than the proof's claimed area, which grows as location accuracy drops, answers
  `INDETERMINATE` (`NO_PROOF_AT_RESOLUTION`). See the upgrade guide.

## [0.1.0] — 2026-11-09

> First release. React Native bindings for the Octet iOS and Android SDKs.
> Released against native SDK **3.1.0** — the same version on both platforms.
>
> _Release date stamped at tag time._

### Changed
- **No confidence score or assurance tier by default.** `confidence` holds neutral values
  (`0`, `[]`) and `spoofing_verdict` is `'UNSPECIFIED'`, unless Octet has enabled them for
  your licence. The `ConfidenceSummary` type is deprecated and will be removed in the next
  major release.

### Added
- **Uploads of committed content to your storage.** Mark a `ContentItem` with `upload: true`
  (or `uploadFromUri` on a `digest` item) and register `Octet.setContentUploadProvider`, which
  returns a fresh upload target for each attempt. `Octet.setContentUploadListener` and
  `Octet.contentUploads(proofId)` report each item's state. Uploads run in the foreground only:
  when the OS starts the app in the background, no provider is registered and queued uploads
  wait until the app runs again. Caller content is off until Octet enables it for your licence;
  until then a query with content returns `INDETERMINATE` with reason
  `CALLER_CONTENT_NOT_ENABLED`.

- **`NEW_DEVICES_BLOCKED`** license error code, with `LicenseError.upgradeUrl` (server-signed;
  open it verbatim). On Android, `LicenseError` now also carries `minVersion`, `httpStatus`
  and the bootstrap reason, as on iOS.

- **`LocationProof.spoofing_verdict`.** Each proof now exposes its assurance tier
  (`VERIFIED` / `PLAUSIBLE` / …) where the tier is enabled for your licence, and
  `'UNSPECIFIED'` otherwise. A `contains()` `YES` can be corroborated
  (`VERIFIED`) or falsification-backed (`PLAUSIBLE`, uncorroborated) — read this,
  not the region granularity, to decide what a `YES` is worth. (The
  `acceptPlausibleContainment` opt-in that enables the `PLAUSIBLE` tier is a
  native config; it is not yet settable from the React Native bridge.)

- **`Octet.start` / `licenseStatus` / `attestationEnrolmentBundle`.** Activation
  returns a session handle; the enrolment bundle is a cheap local read a verifier
  can use to establish this device's hardware root. `Octet.start()` needs no
  config: it activates by attesting the app instance. `OctetConfig.licenseKey` is
  optional, deprecated and ignored, and will be removed in a future major version.

- **Predicates — `isWithin`, `isOutside`, `contains`.** All return an
  `OctetVerdict`, which is a **trichotomy**: `YES`, `NO`, or `INDETERMINATE`.
  `INDETERMINATE` means the SDK cannot answer right now and must never be treated
  as `NO`.

  `OctetVerdict` is modelled as a discriminated union, so the rule that a proof
  exists only for `YES` and `NO` is enforced by **your** compiler:
  `verdict.proof.proof_bytes_b64` does not type-check until you narrow on
  `result`. There is deliberately no boolean convenience accessor.

- **`OctetRegion` factories** — `earth`, `box3D`, `ellipse`, `country`,
  `subdivision`, `usState`, `city`, `polygonSet`, `disc`. The objects they return
  are the SDK's own stable region representation and are validated natively; a
  malformed region is rejected, never silently reinterpreted. H3 cells are hex
  strings, not numbers, because an H3 index exceeds JavaScript's exact-integer
  range.

- **Expo config plugin.** Writes the required `Info.plist` permission strings,
  the iOS deployment target, the Octet Maven repository and `minSdkVersion`.
  Without the motion-usage description iOS terminates the app during
  `Octet.start`, and Expo apps never edit `Info.plist` directly.

- **Both React Native architectures supported**, RN 0.71 and later.

### Requirements

- **iOS 16.0** or later. React Native's default deployment target is lower, and
  CocoaPods rejects the install with a message that does not name the version.
- **Android API 30** or later.
- **`arm64-v8a` only** — the Android SDK ships no `x86_64` build, so emulators
  cannot run it. A physical device is required.

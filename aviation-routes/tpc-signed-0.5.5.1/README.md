# Aviation Routes 0.5.5.1, TAK Product Center signed

`AviationRoutes-0.5.5.1-tpc-signed.apk` is Aviation Routes 0.5.5.1 built and
signed by the TAK Product Center third-party plugin pipeline (signer: "TAK
Product Center ATAK Untrusted Plugin Release").

- Runs on **release ATAK-CIV 5.8** (for example the Play Store build).
- It will **not** load in the developer ATAK from the SDK; for that, use the
  SDK-signed APK on the [Releases](https://github.com/zeeeff/aviation-plugins/releases) page.
- Source commit e6c3c13, version code 21. Installs over the earlier signed
  builds (0.5.5 code 20, 0.5.4, 0.5.3, 0.5.2, 0.5.1, 0.5.0, 0.4.5, 0.4.4).
- SHA-256: `d02691b8f361295c1d2753f03778c3ab08cef34859fd46ab1ee12686338673a0`
- TPC's Fortify scan: no issues.

New since 0.5.5:
- Making a mission active (or adding one) clears what was live from before
  it: an active route that is not in the mission stops, the timeline box
  closes when its timeline is not the mission's, and the comm box switches
  to the mission's card (it closes when that card is blank). Leaving
  mission mode changes none of these.

After updating, check that ATAK still has the plugin loaded (Tools >
Plugins > Aviation Routes > Load); ATAK can leave it unloaded when the APK
is replaced.

0.5.5 added: hidden timeline / comm card markers at their mission instead
of 0°N 0°E, VHF airband defaulting to AM, and the Data Sync re-send fix.
See [tpc-signed-0.5.5](../tpc-signed-0.5.5).

Not for navigation or flight planning. Early build, not flight tested. See the
main README.

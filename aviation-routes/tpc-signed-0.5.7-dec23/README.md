# Aviation Routes 0.5.7, December 23 build, TAK Product Center signed

`AviationRoutes-0.5.7-dec23-tpc-signed.apk` is a newer build of Aviation
Routes 0.5.7, built and signed by the TAK Product Center self-service
pipeline (signer: "TAK Product Center ATAK Untrusted Plugin Release").

**It has the same version number (0.5.7, code 23) as the
[first 0.5.7](../tpc-signed-0.5.7), but more in it.** ATAK shows both as
0.5.7 and will not offer this one as an update. To tell them apart: this one
has a DATA BAR button in the overlays panel.

- Runs on **release ATAK-CIV 5.8** (for example the Play Store build).
- It will **not** load in the developer ATAK from the SDK; for that, use the
  SDK-signed APK on the [Releases](https://github.com/zeeeff/aviation-plugins/releases) page.
- Installs over the first 0.5.7 and the earlier signed builds.
- SHA-256: `5ad441a02e72ebbf7dd649e1ede8514bade5fdc82c3d82ba28a171231f82d936`

New since the first 0.5.7:

**On the map**
- DATA BAR: a row of numbers along the bottom of the map that you choose,
  with an optional cyan outline on any of them. Off by default; the nav and
  TOT boxes are down while it is on.
- BULLSEYE: a mark on the map and a box with bearing and distance from it.
  Kept on your device, not sent.
- MARK POS saves your own position as a user waypoint, named by time.
- Cross track (XTK) beside ground speed, signed by side.
- BOXES shows or hides the nav box and the TOT box together.
- UNDO and DONE at the bottom of the map while you are adding points.

**Building routes**
- The EDIT list shows where the next point goes: at the end, at the start,
  or between two points. Tap between two rows to move it.
- CUM distance and time now start from the same place. Once you are under
  way they read NM TO GO and ETE TO GO, from the aircraft.
- A QWERTY letter pad with big keys for names, with quick names for
  waypoints. KEYBOARD switches to the phone's own.
- The route's settings tab is now called SETUP.

For what came with 0.5.7 itself (turns in the timing, target marks,
missions), see the [first 0.5.7](../tpc-signed-0.5.7).

The new screens have been checked on an emulator, not in flight or with
gloves. The mission sync features have not yet been tested between devices
through a TAK Server.

After updating, check that ATAK still has the plugin loaded (Tools >
Plugins > Aviation Routes > Load); ATAK can leave it unloaded when the APK
is replaced.

Not for navigation or flight planning. Early build, not flight tested. See the
main README.

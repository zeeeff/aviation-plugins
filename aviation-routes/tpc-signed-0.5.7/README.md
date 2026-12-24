# Aviation Routes 0.5.7, TAK Product Center signed

**There is a [newer build of 0.5.7](../tpc-signed-0.5.7-dec23) from December 23.**

`AviationRoutes-0.5.7-tpc-signed.apk` is Aviation Routes 0.5.7 built and
signed by the TAK Product Center third-party plugin pipeline (signer: "TAK
Product Center ATAK Untrusted Plugin Release").

- Runs on **release ATAK-CIV 5.8** (for example the Play Store build).
- It will **not** load in the developer ATAK from the SDK; for that, use the
  SDK-signed APK on the [Releases](https://github.com/zeeeff/aviation-plugins/releases) page.
- Source commit cb55e71, version code 23. Installs over the earlier signed
  builds (0.5.5.1 code 21, 0.5.5, 0.5.4, 0.5.3, 0.5.2, 0.5.1, 0.5.0, 0.4.5,
  0.4.4).
- SHA-256: `aed0d1b262760e63a2780a686c3662af59b8dcbd07878b02d15beb4f8387d7ee`
- TPC's Fortify scan: no issues.

New since 0.5.5.1:

**Timing and command speed**
- Turns are part of the timing. Each turn is timed as FLY OVER (the
  default) or FLY BY (cutting the corner at a standard-rate turn). Set it
  for the plugin, a route or a single waypoint. The RP before a target is
  always flown over unless you change that waypoint.
- Once you are turning toward the next leg, the required ground speed
  follows the turn you are actually flying, so it no longer jumps up and
  then recovers after a sharp turn.
- A waypoint is passed when you are within 0.1 NM of it, or when you are
  no longer closing on it and are closing on the next one.
- In the last 30 seconds before a TOT the required ground speed is
  steadied, so small ground speed changes no longer swing it widely.
  Early/late still shows the true figure.
- NAV LOG (Settings, Experimental, off by default) writes a CSV row each
  second on the device, for checking the timing against a real flight.
  Nothing is sent anywhere.

**Building routes**
- AT END / AT START beside + ADD WP: build forward from the start point,
  or drop the target first and build backward. One setting for the device.
- MARK TGT on a waypoint's page or its map menu. A route can have several
  targets. Each one gets an RP before it, an inbound leg with RP inbound
  timing, and its own route marks, which stop at the target before it.
  Auto naming fits around the marks.
- REVERSE asks whether to keep or clear the target marks.

**Missions** (first released here; 0.5.6 went to TPC for testing only)
- You are always in one place: a mission, or NO MISSION.
- SEND A COPY sends a one-time copy; SYNC keeps a mission live through
  Data Sync. When an item leaves a sync, the other devices keep a copy.
- LOCK a mission on this device, or for everyone.
- Deletes of LZs, user waypoints, timelines, VI markers and comm cards
  reach the other devices. A comm card edited on two devices is merged
  line by line. A synced mission's page lists RECENT CHANGES.

Devices on 0.5.5.1 or older ignore target marks and turn settings on a
shared route, so they can show a different required ground speed for it.
Update everyone together.

The mission sync features have been tested only on a single device with
simulated Data Sync traffic, not yet between devices through a TAK
Server.

After updating, check that ATAK still has the plugin loaded (Tools >
Plugins > Aviation Routes > Load); ATAK can leave it unloaded when the APK
is replaced.

Not for navigation or flight planning. Early build, not flight tested. See the
main README.

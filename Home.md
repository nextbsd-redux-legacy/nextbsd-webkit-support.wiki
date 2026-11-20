# nextbsd-webkit-support

Build scripts for WebKit's dependencies on NextBSD. Run this before building nextbsd/WebKit.

## Principles
- No GNOME deps (no GLib, no libsoup, no GStreamer)
- Prefer deps already on the system; only add what cmake actually fails to find
- Build tools (ninja, ruby, gperf, unifdef) are build-time only and not installed to /System
- Each dep gets its own script; they can be run independently

## Contents
See [[Dep-Log]] for the running list of what cmake reported missing and how each was resolved.

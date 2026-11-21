# Dep Log

Running record of what the cmake configure step reported missing on the XPS, and how each was resolved. Updated as the build progresses.

Configure command used (PORT=GTK as a proxy for dep discovery; PORT=GNUstep cmake will be a subset):

```sh
cmake /path/to/WebKit -G Ninja -DPORT=GTK -DCMAKE_BUILD_TYPE=Release \
  -DUSE_GSTREAMER=OFF -DUSE_LIBSECRET=OFF -DUSE_SOUP=OFF -DUSE_CURL=ON \
  -DUSE_WOFF2=OFF -DUSE_OPENJPEG=OFF -DUSE_LCMS=OFF -DUSE_AVIF=OFF \
  -DENABLE_VIDEO=OFF -DENABLE_WEB_AUDIO=OFF -DENABLE_WEBGL=OFF \
  -DENABLE_GEOLOCATION=OFF -DENABLE_NOTIFICATIONS=OFF -DENABLE_SPELLCHECK=OFF \
  -DENABLE_CREDENTIAL_STORAGE=OFF -DENABLE_SPEECH_SYNTHESIS=OFF \
  -DENABLE_MEDIA_STREAM=OFF -DENABLE_MEDIA_SOURCE=OFF \
  -DENABLE_ENCRYPTED_MEDIA=OFF -DENABLE_WEBDRIVER=OFF \
  -DENABLE_GAMEPAD=OFF -DENABLE_WEB_RTC=OFF -DENABLE_DOCUMENTATION=OFF
```

---

## Already available on NextBSD base (no vendoring needed)

| Library / Tool | Version on XPS | Notes |
|---|---|---|
| OpenSSL | 3.5.9 | Exceeds 3.0 requirement |
| ICU | 76.1 (libicucore) | NextBSD pkgconfig shims at `/usr/libdata/pkgconfig/icu-{uc,i18n,io}.pc` point to `/usr/lib/system/libicucore.so` — cmake FindICU works |
| libcurl | system | Replaces libsoup3 (`-DUSE_CURL=ON`) |
| libxml2 | 2.9.13 | cmake config at `/usr/lib/cmake/libxml2-2.9.13/` |
| libxslt | 1.1.35 | cmake config at `/usr/lib/cmake/libxslt-1.1.35/` |
| Cairo | 1.16+ | From NextBSD-displayserver-support; pkgconfig at `/usr/X11/lib/pkgconfig/` |
| Freetype | 2.9+ | `/usr/libdata/pkgconfig/freetype2.pc` |
| Fontconfig | system | `/usr/libdata/pkgconfig/fontconfig.pc` |
| libjpeg-turbo | system | cmake config at `/usr/lib/cmake/libjpeg-turbo/` |
| libpng | 1.6+ | `/usr/libdata/pkgconfig/libpng16.pc` |
| libtiff | 4.x | cmake config at `/usr/lib/cmake/tiff/` |
| SQLite3 | system | `/usr/libdata/pkgconfig/sqlite3.pc` |
| zlib | base | Standard base system library |
| expat | 2.9.0 | cmake config at `/usr/lib/cmake/expat-2.9.0/` |
| GnuTLS | system | `/usr/libdata/pkgconfig/gnutls.pc` |
| libdrm | system | `/usr/libdata/pkgconfig/libdrm.pc` |
| Perl | 5.44.0 | At `/usr/libexec/autotools/bin/perl`; symlinked to `/usr/bin/perl`. **Issue:** stripped build missing standard core modules (`FindBin`, `JSON::PP`). Needs full perl or missing modules installed via CPAN. |
| ninja | 1.14.0 | Not pre-installed; built from source on XPS. **Must add to webkit-support package.** |
| cmake | 4.4.4 | From NextBSD-toolchain |
| clang | 19.1.7 | From NextBSD-toolchain |

---

## Must be added to nextbsd-webkit-support (library deps only)

| Dep | Required version | Used for | Status |
|---|---|---|---|
| **HarfBuzz** | ≥ 2.7.4 (+ ICU component) | Text shaping (WebCore/CSS) | ❌ not installed |
| **libwebp** | any (demux component) | WebP image decoding | ❌ not installed |
| **libgpg-error** | any | Dependency of libgcrypt | ❌ not installed |
| **libgcrypt** | ≥ 1.7.0 | Crypto (WebCrypto API) | ❌ not installed |
| **libtasn1** | any | ASN.1 parsing (TLS cert) | ❌ not installed |

## Must be added to nextbsd-toolchain (build tools + platform)

Build tools are general-purpose — any cmake-based project on NextBSD needs them, not just WebKit.

| Dep | Required version | Used for | Status |
|---|---|---|---|
| **ninja** | any | Build system (GTK port requires it; faster than gmake for large trees) | ⚠️ built from source on XPS; not in toolchain pkg yet |
| **gperf** | any | Perfect hash generator — CSS property lookup tables | ❌ not installed |
| **unifdef** | any | Conditional include stripping during header install | ❌ not installed |
| **Ruby** | ≥ 2.6 | WebIDL code generation (essential, cannot skip) | ❌ not installed |
| **Python 3** | ≥ 3.9 | WebKit build scripts | ❌ not installed |
| **Perl (full)** | ≥ 5.10 | Build scripts — needs `FindBin`, `JSON::PP` and other core modules | ⚠️ binary present but stripped of standard modules |
| **cmake Platform/NextBSD stubs** | — | `Platform/NextBSD.cmake` + Clang/Initialize/Determine-CXX variants, mirroring FreeBSD | ✅ added to XPS manually; must be patched into toolchain cmake |

---

## GTK-specific deps skipped for PORT=GNUstep

These show up in `OptionsGTK.cmake` but are GNOME-stack deps. PORT=GNUstep will not require them.

| Dep | Reason skipped |
|---|---|
| GLib / GIO / GObject | GNOME; no GLib rule |
| GTK3 / GTK4 | GNOME |
| libsoup3 | Replaced by libcurl |
| Wayland + WaylandProtocols | NextBSD has its own WS |
| X11 | NextBSD has its own WS |
| GBM | Linux DRM allocator; not needed |
| libepoxy | OpenGL dispatch; skip until WebGL enabled |
| gobject-introspection | GNOME tooling |
| Manette | Gamepad (disabled) |
| Flite / LibSpiel | Speech (disabled) |
| LCMS2 | Color management (disabled) |
| WOFF2 | Font format (disabled for now) |
| OpenXR | VR; not relevant |
| libsecret | Credential storage (disabled) |

---

## cmake configure errors seen (chronological)

| Error | Fix |
|---|---|
| `System is unknown to cmake, create: Platform/NextBSD` | Added `Platform/NextBSD*.cmake` stubs mirroring FreeBSD to `/usr/share/cmake-4.4/Modules/Platform/` on XPS |
| `CMake Error: Unknown OS 'NextBSD'` (WebKitCommon.cmake:232) | Fixed by platform stubs above — UNIX=1 now set |
| `Could NOT find Perl (missing: PERL_EXECUTABLE)` | Symlinked `/usr/libexec/autotools/bin/perl` → `/usr/bin/perl` |
| `Could NOT find PerlModules (missing: FindBin JSON::PP)` | Autotools perl lacks standard core modules — full perl build needed |

*Configure not yet completed — blocked on PerlModules. Remaining errors will be added as each dep is resolved.*

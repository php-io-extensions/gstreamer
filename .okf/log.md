# Log

## 2026-11-28

* **Version**: 0.11.3 in `PHP_GSTREAMER_VERSION` (`php_gstreamer.h`), the version test, the README, the bundle index and AGENTS; nothing else changed.

* **`gst_app_sink_pull_preroll`** and **`gst_app_sink_try_pull_preroll`**: the frame a paused pipeline prerolled. Measured: a paused appsink hands its preroll over once, and a `gst_app_sink_try_pull_sample` made before it while paused drops it. `tests/VideoTest.php`: Mac (Homebrew GStreamer) NTS and ZTS 4 passed; Ubuntu 24.04 (1.24.2) 4 passed. SUPPORT.md and the README badge: 85 / 2595.

* **Floor 1.24.2** (Ubuntu 24.04), was 1.26.2 (Angel 2026-11-28). Every function and type the C uses, and 260 of the 265 stub constants, are in the 1.24.2 headers; the other five, the video formats 1.26 added (`Y216_LE`, `Y216_BE`, `Y416_LE`, `Y416_BE`, `GRAY10_LE16`), are now under `#if GST_CHECK_VERSION(1, 26, 0)` in `stubs/video.stub.php`. `config.m4`, both installers, README, AGENTS, composer description, `scripts/support.php` (SUPPORT.md: 83 / 2595 at 1.24.2), CI (new `ubuntu-24.04` job; each load step checks the five formats are defined or absent).

## 2026-11-27

* **`gst_bus_get_pollfd`** with the `GPollFD` class (glue, Angel 2026-11-27: `fd`, `events`, `revents` as properties), and **`gst_message_parse_buffering`**. `tests/PipelineTest.php`: the fd is readable while messages wait and not once popped; `queue2 use-buffering=true` reports percentages up to 100. Mac NTS and ZTS. SUPPORT.md: 83 / 2702.

## 2026-11-11

* **Pi 5** (Debian 13.7, GStreamer 1.26.2, PHP 8.4.27 ZTS): `install-debian-trixie.sh` clean (no warnings), installed; Pest 29 passed, 2 skipped (probes, release build); probe build `tests/Probes` 2 passed. Mac (Homebrew 1.28.9) NTS and ZTS: 29 passed, 2 skipped; probe builds 2 passed. Not run: CI on GitHub (no remote).
* **Docs, support list, CI.** README, AGENTS, SECURITY, `.okf`, `scripts/support.php` (81 / 2702 counted functions of GStreamer 1.26.2; `gst_discoverer_info_unref` is a macro, listed apart), CI (macOS 15 Homebrew; `debian:trixie`).
* **Homebrew GStreamer, `GstError`, `GstObject` as top class.** Under `zhp` the GStreamer.framework SDK's own GLib crashed next to ext-gtk; ext-gtk also owns the PHP classes `GError` and `GObject`, so gstreamer's registrations of them failed. Build against Homebrew GStreamer; the exception is `GstError`; no `GObject` class; `GObject *` / `gpointer` parameters take any bound GObject class (`gstreamer_gobject_arg`, marshal).
* **Kept refusal `gst-field-released`** in `gstreamer_field` (`src/fields.c`), probe `tests/Probes/FieldReleasedTest.php` (SIGSEGV with the site off). Dropped after probes: released handle into GStreamer, call before init, bad or double unmap.
* **The 82 functions** over five modules, the handle classes, 257 enum members both 1.26 and 1.28 declare, `GstMapInfo`, the GError translation.
* **Build skeleton**: `config.m4` against GStreamer ≥ 1.26.2, version-only module (0.11.0).

# PUM patch on flutter_angle 0.3.9

Branch cut from upstream commit 498062f, which matches the published
`flutter_angle` 0.3.9 file for file (the version `three_js: 0.2.0` resolves
to). Only the Linux path differs from upstream.

## Why

Upstream's Linux plugin renders into a GDK GL context and hands Flutter a GL
texture name. Flutter's Linux embedder rasters in private EGL contexts that
share nothing with GDK, so that name means nothing to Flutter. GTK repaints
also switch the current GL context on the platform thread underneath Dart.

## What changed

- `linux/` (all sources and headers): the plugin creates a private, surfaceless
  GLES3 EGL context per `initOpenGL`, and delivers frames through an
  `FlPixelBufferTexture`. `makeCurrent` and `flutterAngleLinuxCapture` are
  exported for Dart FFI.
- `lib/desktop/angle.dart`, `Platform.isLinux` branches only: Dart renders into
  a 4x multisampled framebuffer, resolves it into a texture and reads that back
  in `updateTexture`; both are rebuilt on resize and freed in `deleteTexture`.
- `lib/desktop/wrapper.dart`: on Linux, the program info log is decoded as
  text and a blank one is no longer reported as a shader error.

## App-side requirement

The app's `linux/my_application.cc` must set
`FL_UI_THREAD_POLICY_RUN_ON_SEPARATE_THREAD`. Without it, Dart's GL calls share
the GTK thread and lose their context.

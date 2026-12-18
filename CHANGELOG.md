# Changelog

All notable changes to the **daily-python** SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.40.0] - 2026-12-18

### Added

- Added `aboutClient` to the client settings passed to `join()`: a dict of
  custom info about your client (e.g. your app's name and version) that is
  included in the call logs for analysis. Max 10 entries; keys max 64
  characters (a-z, A-Z, 0-9, _, -); values max 256 characters.

### Fixed

- Virtual camera, speaker and microphone devices are now freed when their
  Python objects are. Before, a device stayed in the device manager forever,
  so a speaker or microphone kept its thread running and every device kept
  being enumerated. Now the device is removed once its Python object is freed:
  a speaker or microphone is stopped and, if it was the selected one, no
  device is selected afterwards. Keep a reference to the object returned by
  `Daily.create_camera_device()`, `Daily.create_speaker_device()` or
  `Daily.create_microphone_device()` for as long as you use the device, even
  if you only select it by name.

- Fixed leaving a call, or freeing a non-blocking `VirtualSpeakerDevice`, never
  returning if more than one `VirtualSpeakerDevice.read_frames()` was pending.

- Fixed a virtual speaker selected with `Daily.select_speaker_device()`, or a
  microphone selected with `CallClient.update_inputs()`, during a call not
  starting if no device was selected or started before, e.g. after the
  selected one was freed.

- Fixed `CustomVideoSource` and `VirtualCameraDevice` leaking their internal
  video capturer and track source, even once they were freed.

- Fixed `CallClient.remove_live_streaming_endpoints()` adding the given
  endpoints to the live stream instead of removing them.

- Fixed the type stubs declaring `LogLevel` as an `Enum` with a `value`
  property, neither of which it has at runtime. Use `int(level)` to get a
  level's number.

- Fixed the type stubs misspelling `CallClient.add_live_streaming_endpoints()`,
  `CallClient.remove_live_streaming_endpoints()` and
  `NativeVad.reset_period_ms`, and giving `Daily.create_native_vad()` a
  `reset_period_ms` default of 500 instead of 1000.

## [0.39.0] - 2026-12-10

### Added

- Added `sipHeaders` to `CallClient.sip_call_transfer()` and
  `CallClient.sip_refer()` settings: `User-to-User` or `X-*` SIP headers to
  pass call context to the transfer target. SIP targets only.

- Added `CallClient.stop_dialin()`, with a `sessionId`, an optional `scope`
  (`"call"`, the default, hangs up the connected caller and keeps the dial-in
  endpoint up; `"endpoint"` stops the whole dial-in session) and optional
  `sipHeaders` for the BYE sent to the caller.

- Added `sip_headers` to `CallClient.stop_dialout()`, sent on the BYE that
  ends the call. Not supported on phone (PSTN) calls. It is the second
  argument, before `completion`: if you pass `completion` positionally, pass it
  by keyword instead.

- `on_dialin_stopped()` and `on_dialout_stopped()` events now include
  `sipByeHeaders` (the `User-to-User`, `X-*` and `Reason` headers of the BYE)
  when the far end hung up and sent any of them.

- `on_dialin_ready()` now includes the dial-in `sessionId`, to use with
  `CallClient.stop_dialin()`.

- Added `callerName`, `extension` and `waitBeforeExtensionDialSec` to
  `CallClient.sip_call_transfer()` settings. `callerName` is the SIP From
  display name shown on a SIP transfer target (not with
  `CallClient.sip_refer()`); `extension` is dialed after a phone transfer
  target connects.

- Added `callerName` and `videoSettings` (see `DialoutVideoSettings`) to SIP
  `CallClient.start_dialout()` settings, and `provider` to phone dial-out
  settings. `provider` now also accepts `"signalwire"`.

- `on_dialout_connected()`, `on_dialout_answered()`, `on_dialout_stopped()`
  and `on_dialout_warning()` events now include `callerName`.

### Changed

- `CallClient.stop_dialout()` now reports the server's error message when it
  refuses to stop a dial-out, instead of an unknown error.

### Fixed

- Fixed `VirtualMicrophoneDevice.write_frames()` and
  `CustomAudioSource.write_frames()` blocking forever, and the audio going
  silent, if the microphone or track was stopped while a write was pending,
  e.g. after a meeting move or when the microphone was turned off and on.
  Writes with a completion callback were not affected.

- Fix a crash (SIGSEGV) when a participant joined a two-person call while the
  local camera was turned off after having been on.

- Fixed media not recovering after a meeting move or a signalling reconnection
  more than 5 minutes after joining the call.

- Fixed signalling falling back to the previous server, instead of the new one,
  when reconnecting after a meeting move failed.

## [0.38.0] - 2026-11-12

### Changed

- The minimum supported Python version is now 3.9.

- Upgraded to pyo3 0.30.1.

### Fixed

- Fix a deadlock that occurred when reconnecting the signalling channel.

## [0.37.0] - 2026-11-02

### Added

- Dial-in and dial-out events now include `userId`, `provider` and
  `sipCallId`. Dial-out events also include `origin`, `destination` and
  `callerId`, and dial-in events include `sipEndpoint` and `sipFrom`. See the
  dial-in and dial-out event types in the reference for the full list.

- `dialout-error` and `dialin-error` now include a `details` object with
  `sipStatusCode` and `sipReasonPhrase`, plus `destination` and `sipHeaders`
  for dial-out and `sipEndpoint` for dial-in. `dialin-error` also includes
  `type` (e.g. `"start-failed"`).

- `dialout-stopped` now includes `sipStatusCode` and `sipReasonPhrase` when
  the server reports why the call ended.

- Added the missing `on_dialin_connected()`, `on_dialin_error()`,
  `on_dialin_stopped()` and `on_dialin_warning()` handlers to `daily.pyi`.

### Changed

- ⚠️ Breaking change ⚠️: `EventHandler.on_dialin_ready()` now receives the
  whole event (`sipEndpoint` and `provider`) instead of just the SIP endpoint
  string.

- ⚠️ Breaking change ⚠️: `on_dialin_error()`, `on_dialin_warning()`,
  `on_dialout_error()` and `on_dialout_warning()` now report the error in
  `errorMsg` instead of `message`. Read `errorMsg` where you used to read
  `message`.

- `on_dialin_error()` does not include `sessionId` when the dial-in fails to
  start (`type` is `"start-failed"`), since no session exists yet.

### Removed

- ⚠️ Breaking change ⚠️: Removed `message` from the `on_dialout_stopped()`
  data. To find out why a dial-out ended, use the new `sipStatusCode` and
  `sipReasonPhrase` in `on_dialout_stopped()`, or `details` in
  `on_dialout_error()`.

### Fixed

- Fixed `on_dialin_error()` not being called when a dial-in fails to start.

- `CallClient.set_audio_renderer()` now raises a `ValueError` if
  `callback_interval_ms` is not a positive multiple of 10. Before, the callback
  was never called and the audio was buffered indefinitely.

## [0.36.0] - 2026-10-16

### Added

- Added `EventHandler.on_network_connection_status_updated()`, called when one
  of the network connections needed for a call (signalling, or the media send
  and receive transports) is interrupted or connects.

## [0.35.0] - 2026-10-15

### Added

- Added experimental support for `VP9` as a `preferredCodec`. VP8 remains the
  default: VP9 is only used when an application explicitly sets it, and the
  SFU's router offers VP9. It is sent as a single SVC encoding, so the SFU can
  still forward a lower spatial layer to each receiver. Recording and RTMP
  streaming do not support VP9 yet. libwebrtc is now built with VP9
  (`rtc_libvpx_build_vp9`), so VP9 can be both sent and received.

- Added `startBitrate` to `VideoSendSettings`, so the bitrate the camera,
  custom video and screen video tracks start sending at can be configured. It
  is in bits per second and defaults to 1000000, the value previously
  hardcoded.

- Added `adaptiveLayerMaxBitrate` to `VideoSendSettings`, to cap, in bits per
  second, the bitrate adaptive bitrate ramps up to. It never goes below 200000
  and can be changed during a call; `None` removes it.

- Added `connection` to the client settings passed to `join()`, with
  `initialReceiveBitrate`: your expected download bandwidth, in bits per
  second. The SFU starts its estimate of what it can send you from this value
  (1000000 by default), which also sets the first `targetBitrate` other
  participants get.

### Fixed

- Fixed video sent with `preferredCodec` `H265` never reaching other
  participants: the SFU rejected it. H265 is now sent as a single encoding.

- Fixed per-stream bitrates in the network stats (`videoSendBitsPerSecond`,
  `videoRecvBitsPerSecond`) being 1,000 times too small.

- Fixed `videoSendBitsPerSecond`, `sendBitsPerSecond` and the other send-side
  network stats always reading 0: libwebrtc 8010's stats no longer include a
  field the parser required, so all stats for the sending connection were
  discarded.

- Fixed the top simulcast layer not being sent at the start of a call.
  `maxQuality` was passed to libmediasoupclient off by one, so `high` turned
  the high layer off, `medium` turned the medium layer off and `low` had no
  effect. With adaptive layers off, receivers got at most the medium layer
  (360p for a 720p camera) until the camera track was next updated, for
  example by switching or toggling the camera. With adaptive layers on, it
  lasted only until the first adaptive-layer update, a second or two in.

- Fixed `VideoFrame.buffer` holding only the Y plane of the frames of a video
  renderer with `color_format="I420"`. It now holds the whole frame: the Y
  plane, then the U and V planes.

- Fixed `I420` frames with an odd width or height: `CustomVideoSource` rejected
  them, and the ones written to a `VirtualCameraDevice` were sent with the wrong
  colors.

### Other

- The Qt and Gtk demos can now render `I420` video frames (`-c I420`). The Gtk
  demo needs Gtk 4.20 or newer for it.

## [0.34.0] - 2026-10-06

### Added

- Initial Windows support (x86_64).

### Changed

- Upgraded to pyo3 0.29.3.

### Fixed

- Fixed a memory leak in `CallClient.participants()`, which leaked the
  participants' JSON on every call. Creating a `CallClient` also leaked its
  initial inputs, publishing settings, subscriptions and other state.

- `CallClient.participants()` now raises a `RuntimeError` if the participants
  can't be retrieved, instead of crashing.

- Fixed `Daily.select_speaker_device()` failing with `unable to select virtual
  speaker device` after a `CallClient` had left a call.

- Fixed a virtual microphone selected in the inputs being ignored after a
  `CallClient` had left a call: the previously selected microphone was still the
  one recorded.

- Fixed an `INFO` log line, `CallManager event loop terminating`, being printed
  when a `CallClient` was released, whatever the log level.

## [0.33.0] - 2026-09-25

### Added

- Added support to automatically start transcription when joining a room if the
  `auto_start_transcription` meeting token property is set, using the room's
  `auto_transcription_settings`.

- Added candidate-pair round-trip time to call metrics, so latency is
  measured consistently, including for receive-only participants.

### Changed

- Upgraded to pyo3 0.29.2.

- Upgraded libwebrtc to `branch-heads/8010` (M153). Its vendored media and
  crypto dependencies (ffmpeg, libvpx and BoringSSL among them) are
  substantially newer.

- ⚠️ Breaking change ⚠️: macOS wheels now require macOS 13.0 or later
  (previously 10.15), following the deployment target libwebrtc 8010 is built
  against. Linux wheels are unaffected: they continue to require glibc 2.28.

### Fixed

- Fixed an issue where `videoBitrate` and `audioBitrate` in a meeting token's
  `start_cloud_recording_opts` were ignored, causing recordings started from
  the token to use the default bitrates.

- Fixed a potential crash in `Daily.deinit()` when a joined `CallClient` had
  been released without `leave()` being called first: the call's peer
  connection and microphone stayed alive and were used after `deinit()` had
  destroyed the WebRTC threads.

- Fixed a rare deadlock that could freeze the process while a `CallClient` was
  being released shortly after another one.

- Fixed a native memory leak that grew with the length of a call, about
  0.7 MB per minute with one published and one subscribed track. Processes
  that run many calls, such as bots, no longer grow by several MB per call.

## [0.32.0] - 2026-08-18

### Fixed

- Fixed an issue where SIP transfer server error messages were not handled
  properly.

- Fixed multiple memory, thread and file descriptor leaks when creating and
  releasing `CallClient`s.

## [0.31.0] - 2026-07-14

### Changed

- `daily-python` now requires Python 3.8 or newer. This is a consequence of the
  pyo3 0.29.0 upgrade (see below), which dropped support for Python 3.7 (which
  reached end-of-life in June 2023).

### Security

- Upgraded pyo3 to 0.29.0 to address
  [GHSA-36hh-v3qg-5jq4](https://github.com/advisories/GHSA-36hh-v3qg-5jq4), an
  out-of-bounds read in the `nth` / `nth_back` implementations of `PyList` and
  `PyTuple` iterators.

## [0.30.0] - 2026-06-16

### Added

- Added automatic fallback to `dailywebrtc.com` and `dailywebrtc.net` when
  `daily.co` authoritative nameservers are unreachable, improving connection
  resilience.

### Fixed

- Fixed a use-after-free that could cause a segmentation fault in the audio
  playout thread (e.g. `daily-speaker-p`) if a `CallClient` was released (or
  garbage collected) while still in a call (i.e. without leaving first) and
  participant audio renderers were registered.

- Fixed a segmentation fault that could occur when a `CallClient` was released
  (or garbage collected) while still in a call, especially right before the
  application exited: the internal media transport teardown now completes
  before `release()` returns, and WebRTC internals are no longer torn down at
  process exit while SDK threads may still be running.

  Note that the recommended way to terminate a call is still to `leave()` (and
  wait for its completion) before calling `release()`.

## [0.29.1] - 2026-06-04

### Fixed

- Fixed an issue where a room configured with `enable_recording` set to
  `cloud-audio-only` was ignored when starting a recording, causing the
  recording to also capture video.

- Fixed an issue where `StartRecordingProperties` none properties were
  serialized to `null`.

## [0.29.0] - 2026-06-03

### Added

- Added support for `screenAudio` input. It is now possible to send a custom
  screen-share audio track (alongside or independently of `screenVideo`) with:

```
{
  "inputs": {
      "screenAudio": {
          "isEnabled": True,
          "settings": {
             "customTrack": {
                 "id": "CUSTOM_TRACK_ID"
             }
          }
      }
  }
}
```

## [0.28.1] - 2026-05-07

### Fixed

- Fixed a segmentation fault that could occur after virtual microphone or
  speaker inputs or publishing updates.

## [0.28.0] - 2026-04-27

### Added

- Added support for `screenVideo` custom tracks. It is now possible to send a
  custom screen share track with:

```
{
  "inputs": {
      "screenVideo": {
          "isEnabled": True,
          "settings": {
             "customTrack": {
                 "id": "CUSTOM_TRACK_ID"
             }
          }
      }
  }
}
```

### Changed

- Adaptive Bitrate (ABR) is now enabled by default for camera tracks. It can
  still be disabled by setting `allow_adaptive_layers` to `False` in the camera
  `send_settings`.

### Fixed

- Fixed panics in signalling reconnect paths when room lookup returns no worker.

- Fixed support for cloud-audio-only recording type.

### Performance

- Added per-phase connection timing metrics for WebSocket signalling (DNS lookup,
  TCP connect, TLS handshake, and WebSocket upgrade), complementing the existing
  HTTP connection timings.

- Replaced `ureq` HTTP client with `hyper` + `rustls` (ring backend). Includes
  connection timeouts, TLS configuration reuse, and per-request timing metrics
  for DNS lookup, TCP connect, and TLS handshake.

## [0.27.0] - 2026-03-23

### Added

- Added `auto_silence` parameter to `CustomAudioSource`. When set to `True`
  (default), silence is automatically sent when no audio frames are being
  written. When set to `False`, no audio is sent while the source is idle.

## [0.26.0] - 2026-03-20

### Added

- Added debug logs to HTTP requests.

## [0.25.0] - 2026-03-16

### Added

- Added support for `dtmf-event`.

- Added `provider` field to dialout properties. Currently only supports `"daily"`.

- Added `extension` and `waitBeforeExtensionDialSec` fields to dialout properties.

- Added optional `method` field to send DTMF properties. Supported values are
  `"sip-info"`, `"telephone-event"`, and `"auto"`.

- Added optional `digitDurationMs` field to send DTMF properties.

## [0.24.0] - 2026-03-09

### Added

- Added a new `CustomVideoTrack`. This new track can be used as an additional
  custom video track (i.e. with custom names) or as the main camera track.

```python
video_source = CustomVideoSource(width=1280, height=720, color_format="RGBA")

video_track = CustomVideoTrack(video_source)

client.join(
    "YOUR_DAILY_ROOM",
    client_settings={
        "inputs": {
            "camera": {"isEnabled": True, "settings": {"customTrack": {"id": video_track.id}}}
        }
    },
)

# Write video frames
frame = bytes([255, 0, 0, 255] * 1280 * 720)  # RGBA
video_source.write_frame(frame)
```

### Changed

- Updated to PyO3 0.28.2.

### Fixed

- Avoid unnecessary signalling reconnection attempts when `leave()` is called
  during a network failure.

## [0.23.0] - 2025-12-17

### Added

- Added a `trackType` field to the `transcription-message` event to indicate
  which track the transcription originated from.

### Changed

- Updated to PyO3 0.27.2.

- Updated to maturin 1.10.2.

- Updated libc to 0.2.178.

## [0.22.0] - 2025-11-19

### Changed

- Updated to PyO3 0.27.1.

- Updated to maturin 1.10.1.

### Fixed

- Fixed an issue that could cause a crash when leaving a room if a video or
  audio renderer was active.

### Others

- Updated demo requirements to latest versions and fix demos.

## [0.21.0] - 2025-10-28

### Changed

- Increased start transcription and start dialout timeouts to 20 seconds.

- `CallClient.start_dialout()` now returns two parameters in the completion
  callback: session ID and error. Previously, it only returned an error.

- `CallClient.start_recording()` now returns two parameters in the completion
  callback: stream ID and error. Previously, it only return an error.

### Fixed

- Fixed an issue where start recording, start transcription and start dialout
  server error messages were ignored.

## [0.20.0] - 2025-10-16

### Changed

- Updated to PyO3 0.26.0.

### Fixed

- Fixed an issue that could cause a segmentation fault when switching or
  stopping the network while using custom audio sources.

## [0.19.9] - 2025-09-05

### Fixed

- Fixed an issue where custom audio tracks won't send silence from the very
  beginning. This is necessary to avoid issues with browsers that expect RTP
  packets from the start.

## [0.19.8] - 2025-08-27

### Fixed

- Fixed an issue where the application could keep attempting to send messages
  after the signaling channel was closed preventing the application to finish.

## [0.19.7] - 2025-08-13

### Added

- Added `callerId` field to `CallClient.sip_call_transfer()` properties.

## [0.19.6] - 2025-08-01

### Fixed

- Fixed a race condition that would cause audio to never be processed when
  received.

## [0.19.5] - 2025-07-30

### Added

- It is now possible to set a logging interval when creating an audio or video
  renderer. This is useful to check if the renderers are being called correctly
  (specially on startup). By default, the interval is set to 10 seconds but can
  be changed using the `logging_interval_ms` argument. Note that these logs are
  only visible when setting the environment variable `RUST_LOG=debug`.

### Fixed

- Fixed an issue where the newly introduce `Daily.set_log_level()` was only
  setting the log level in debug builds.

## [0.19.4] - 2025-07-01

### Added

- Added `Daily.set_log_level()` as well as a new `log_level` argument to
  `Daily.init()`. The available log levels are: `LogLevel.Off`,
  `LogLevel.Error`, `LogLevel.Warn`, `LogLevel.Info`, `LogLevel.Debug`,
  `LogLevel.Trace`.

## [0.19.3] - 2025-06-17

### Added

- Added option to ignore audio level when creating a custom audio track.

## [0.19.2] - 2025-06-09

### Fixed

- Fixed an issue where an audio source could cause a segmentation fault on
  application exit if audio was still being written.

## [0.19.1] - 2025-05-28

### Fixed

- Fixed an audio renderer issue that would cause garbled audio if remote audio
  was stereo.

- Handle meeting session ID changes which occur once the session has started.

## [0.19.0] - 2025-05-23

### Added

- Added a new `CustomAudioTrack`. This new track can be used as an additional
  custom audio track (i.e. with custom names) or as the main microphone track.

```python
audio_source = CustomAudioSource(...)

audio_track = CustomAudioTrack(audio_source)

client.join(
    "YOUR_DAILY_ROOM",
    client_settings={
        "inputs": {
            "microphone": {"isEnabled": True, "settings": {"customTrack": {"id": audio_track.id}}}
        }
    },
)
```

- Added support for `CallClient.start_dialout()` new fields: `displayName`,
  `userId`, `video`, `codecs`, and `permissions`.

- `CallClient.set_audio_renderer()` can receive two additional arguments:
  `sample_rate` and `callback_interval_ms`. With `sample_rate` you can now
  specify the desired sample rate of the incoming audio data. With
  `callback_interval_ms` you can control how often the provided callback is
  called (with 10ms intervals).

### Changed

- `CallClient.add_custom_audio_track()` and
  `CallClient.update_custom_audio_track()` now receive a `CustomAudioTrack`
  instead of a `CustomAudioSource`.

- System certificates are now loaded on macOS, Linux and Windows platforms
  instead of the embedded Mozilla's root certificates.

### Fixed

- Fixed an issue that would cause a blocking virtual microphone to not send any
  audio in some cases.

## [0.18.2] - 2025-05-07

### Fixed

- Fixed `daily-python` install issue on macOS < 15.0.

- Fixed `CallClient.remove_custom_track()` type hints.

## [0.18.1] - 2025-05-02

### Fixed

- Fixed an issue that would cause virtual microphones to not call the completion
  callbacks in some situations.

- Retrying multiple times to open the signalling channel during the join.

- Alternate websocket URI format to avoid connection issues potentially caused
  by ISPs.

## [0.18.0] - 2025-04-30

### Added

- It is now possible to create custom audio tracks with
  `CallClient.add_custom_audio_track()`. The custom audio tracks need a custom
  audio source which can be created with `CustomAudioSource()`. You can also
  update an existing custom track with a new audio source with
  `CallClient.update_custom_audio_track()` or remove and existing custom track
  with `CallClient.remove_custom_audio_track()`.

- Support the new `canReceive` permission, which involves:
    - Showing the proper track state (i.e. `"off"`, with `"receivePermission"`
      among the `"offReasons"`) when `canReceive` permission is lacking for a
      remote track.
    - Resuming receiving remote tracks when previously-revoked `canReceive`
      permissions have been restored.

### Changed

- Error messages "no subscription for consumer" and "Failed to close consumer"
  are now logged as debug messages since they can be caused by a remote
  participant simply disconnecting which is a valid and common case.

- Audio (`CallClient.set_audio_renderer()`) and video
  (`CallClient.set_video_renderer()`) renderers callbacks now receive the audio
  and video source as the last argument.

## [0.17.0] - 2025-03-27

### Fixed

- `daily-python` 0.16.x was compiled with glibc 2.35, which prevented installing
  it on systems with an older glibc version. This release goes back to glibc
  2.28.

## [0.16.1] - 2025-03-26

### Fixed

- Fixed an issue that was preventing new virtual speakers to get selected.

## [0.16.0] - 2025-03-25

### Added

- Added support for updating remote participants' `canReceive` permission via
  the `update_remote_participants()` method.

### Fixed

- Fixed an issue where the ICE servers configured by the user were not being
  applied when creating the PeerConnection.

## [0.15.0] - 2025-02-26

### Added

- Added support to automatically start a recording when joining a room if the
  `start_cloud_recording` token property is set to `True`.

### Fixed

- Fixed an issue where reconnection would fail if the meeting token was no
  longer valid.

## [0.14.2] - 2024-12-22

### Fixed

- Fixed type hints for `CallClient.send_app_message()`.

## [0.14.1] - 2024-12-22

### Changed

- Added `serialize_none` to `CallClient.send_app_message()` to allow for `None`
  values in object fields to be serialized to `null` or ignored otherwise.

### Fixed

- Fixed an issue in `CallClient.send_app_message()` that would not allow sending
  an object with `None` values.

## [0.14.0] - 2024-12-19

### Added

- Added support for sending dial-out DTMF tones via `CallClient.send_dtmf()`.

- Added support for SIP refer with `CallClient.sip_refer()`.

- Added support for SIP call transfers with `CallClient.sip_call_transfer()`.

- Added support for receiving ICE configuration from the SFU.

### Changed

- The field `participantId` from `DialoutEvent` and `DialinEvent` has been
  renamed to `sessionId`.

### Fixed

- Improved meeting move robustness by increasing the number of retries, to
  account for situations where the backend takes longer to complete the move.

## [0.13.0] - 2024-11-15

### Added

- Added support for `dialin-connected`, `dialin-stopped`, `dialin-warning`, and
  `dialin-error` events.

### Fixed

- Fixed a deadlock situation that would occur when reading from a virtual
  speaker before any remote participants joined the room and then trying to exit
  the application.

## [0.12.0] - 2024-10-23

### Added

- Added `CallClient.update_transcription()`. This allows choosing which
  participants should be transcribed.

- Added `EventHandler.on_transcription_updated()`.

- Daily Adaptive Bitrate (ABR) is now supported.
  (see https://www.daily.co/blog/introducing-daily-adaptive-bitrate/)

### Fixed

- Fixed a logging-related crash (stack overflow) that could occur when rapidly
  starting and stopping the SDK.

- Fixed an issue where missing fields in the domain/room permission config could
  cause a connection failure.

## [0.11.0] - 2024-09-16

### Added

- Added `callerId` field to `DialoutSettings`.

- Added `CallClient.start_live_stream()`, `CallClient.stop_live_stream()`,
  `CallClient.update_live_stream()`, `CallClient.add_live_streaming_endpoints()`
  and `CallClient.remove_live_streaming_endpoints()`.

- Added `EventHandler.on_live_stream_updated()`.

- Added support for specifying custom TURN servers via
  `CallClient.set_ice_config()`.

- Added support for specifying a proxy URL via `CallClient.set_proxy_url()`.

### Deprecated

- Transcription property `tier` has been deprecated. Use `model` instead.
  See https://developers.deepgram.com/docs/model

### Fixed

- Fixed an issue that caused app messages sent from the REST API to not be
  received correctly.

- Added missing dialin/dialout handlers in `daily.pyi`.

- `EventHandler.on_dialin_answered` should be
  `EventHandler.on_dialout_answered`.

- Fixed a crash caused by passing non-serializable data to
  `CallClient.send_app_message`.

- Fixed `daily.pyi` type completions.

## [0.10.1] - 2024-06-25

### Fixed

- Fixed an issue that would cause speaker/microphone completion callbacks to not
  be called if no other participant was in the call.

## [0.10.0] - 2024-06-20

### Added

- Added dial-out event `dialout-answered`.

### Other

- Added new example `demos/audio/async_wav_audio_send.py` that shows how to use
  `asyncio` with completion callbacks.

## [0.9.1] - 2024-05-29

### Fixed

- Fixed an issue where `VideoFrame.timestamp_us` was always 0.

## [0.9.0] - 2024-05-28

### Fixed

- Fixed a potential crash caused by audio/video renderers.

- Fixed an issue with audio/video renderers that was preventing renderers to be
  removed when participants leave.

### Performance

- CPU and memory performance improvements.

## [0.8.0] - 2024-05-23

### Added

- Added `dialin-ready` event.

- Added dial-out events `dialout-connected`, `dialout-stopped`, `dialout-error`
  and `dialout-warning`.

### Changed

- `CallClient.stop_dialout()` now takes the participant ID of the dial-out
  session we want to stop.

## [0.7.4] - 2024-04-16

### Fixed

- Fixed a crash caused by the following completion callbacks:
  `CallClient.update_inputs()`, `CallClient.update_publishing()`,
  `CallClient.update_subscriptions()`,
  `CallClient.update_subscription_profiles()`. The signature of the functions
  was wrongly documented as only a single `error` argument is passed.

- Fixed issue when calling `CallClient.update_publishing()` immediately after
  `CallClient.update_inputs()`.

## [0.7.3] - 2024-04-09

### Fixed

- Fixed an issue that could cause video and audio renderers not to work if they
  were registered after the media track was already being received.

## [0.7.2] - 2024-03-22

### Fixed

- Fixed missing milliseconds in client logs timestamps.

## [0.7.1] - 2024-03-08

### Fixed

- Fixed an issue that could cause join to fail if recording/transcription/live
  stream was started from the REST API.

## [0.7.0] - 2024-02-29

### Added

- Added initial support for low-level Voice Activity Detection (VAD).

```python
vad = Daily.create_native_vad(1000, 16000, 1)
confidence = vad.analyze_frames(audio_frames)
```

- Added `includeRawResponse` field to `TranscriptionSettings`. If true, all
  incoming `TranscriptionMessage` will include a new `rawResponse` field with
  Deepgram's raw data.

- Added new `CallClient.release()` function to allow freeing resources even in
  the event of `EventHandler` circular dependencies. It is common to have the
  following code:

```python
class MyClient(EventHandler):
    def __init__(self):
        self.call_client = CallClient(event_handler=self)

    ...
```

If `MyClient` is a single application there shouldn't be any issues with
freeing resources when the application ends. However, if we have an
application that wants to create and release multiple `MyClient` instances the
previous approach won't work with Python's garbage collection since there's a
circular dependency. To solve this, we can now do:

```python
class MyClient(EventHandler):
    def __init__(self):
        self.call_client = CallClient(event_handler=self)

    def leave(self):
        self.call_client.leave()
        self.call_client.release()

    ...
```

The new `CallClient.release()` function also blocks until all previous
asynchronous operations have completed, so it's another convenient way to
know, for example, when `CallClient.leave()` finishes.

### Changed

- ⚠️ Breaking change ⚠️: Completion callbacks now receive only the necessary
  arguments. For example, before `CallClient.leave(completion=...)` completion
  callback would receive `(None, Error | None)` arguments when it should only
  receive `(Error | None)`.

  This is the list of functions with completion callbacks that have been
  affected:
  `CallClient.leave()`, `CallClient.update_remote_participants()`,
  `CallClient.eject_remote_participants()`, `CallClient.update_permissions()`,
  `CallClient.start_recording()`, `CallClient.stop_recording()`,
  `CallClient.update_recording()`, `CallClient.start_transcription()`,
  `CallClient.stop_transcription()`, `CallClient.start_dialout()`,
  `CallClient.stop_dialout()`, `CallClient.send_app_message()`,
  `CallClient.send_prebuilt_chat_message()`.

  If you use any of the completion callbacks from one of the functions listed
  above, you simply need to remove the first argument from your callable.

### Other

- Updated demos to use the new `CallClient.release()` function.

## [0.6.4] - 2024-02-28

### Fixed

- Fixed an issue that would not allow join to succeed if a React Native client
  was already in the room.

## [0.6.3] - 2024-02-22

### Added

- Add support for `audio-only` recording layout preset.

## [0.6.2] - 2024-02-14

### Fixed

- Virtual microphones now always send audio (silence) if the user doesn't
  provide audio frames.

- Fix deadlock when registering completion callbacks inside callbacks.

- Enable Opus FEC to improve audio with network packet loss.

- Fixed multiple issues which could cause a deadlock during network
  reconnection.

- Ensure that `CallClient.update_inputs()` continues to be usable while the
  network is down.

- Fixed a crash which could occur if the network connection drops soon after
  joining.

### Other

- Simplied demos by using `client_settings` parameter in `CallClient.join()`
  instead of a separate `CallClient.update_inputs()` call.

- Updated `pyaudio` demo to only use non-blocking virtual devices.

## [0.6.1] - 2024-01-22

### Fixed

- Disable Opus DTX (discontinuous transmission). This improves audio quality and
  fixes issues on recordings.

## [0.6.0] - 2024-01-18

### Added

- Added `punctuate` and `endpointing` fields to `TranscriptionSettings`.

- Added dialout support with `CallClient.start_dialout()` and
  `CallClient.stop_dialout()`.

- Added completion callbacks to `VirtualMicrophone.write_frames()` and
  `VirtualSpeaker.read_frames()`. This change makes virtual devices
  completely asynchronous if they are created with `non_blocking` set to
  `True`.

### Changed

- Renamed `session_id` field to `participantId` in `TranscriptionMessage`.

### Removed

- Removed `is_final`, `user_id` and `user_name` fields from
  `TranscriptionMessage`.

### Fixed

- Room deletion messages from the server are now properly handled.

- `CallClient.send_app_message(None)` now properly triggers a `ValueError`
  exception.

- If an invalid participant ID is passed to `CallClient.send_app_message()` it
  will now trigger a `ValueError` exception.

- Fixed an issue that would cause audio crackling and popping when using
  non-blocking devices.

- Fixed support for different audio sample rates and number of channels, other
  than 16000 and 1 channel.

- Don't quote the participant ID when passing the string to video/audio renderer
  callbacks.

- Fixed a potential crash on shutdown when using a virtual camera device.

- Emit `transcription-started` event if transcription is already started when
  joining the room.

### Other

- Added GStreamer media player demo.

## [0.5.4] - 2023-12-08

### Fixed

- Fixed another issue that could cause `CallClient.join()` to fail if another
  Daily web client was also joining at the same time.

## [0.5.3] - 2023-12-08

### Fixed

- Fixed an issue that could cause `CallClient.join()` to fail if another Daily
  web client was also joining at the same time.

## [0.5.2] - 2023-12-05

### Fixed

- Disabled echo cancellation, noise suppression and auto gain control by default
  to match the previous library behavior.

## [0.5.1] - 2023-11-30

### Fixed

- Fixed a crash when passing audio frames to `VirtualMicrophone.write_frames()`
  that require padding (i.e. non-multiple of 10ms worth of audio frames).

## [0.5.0] - 2023-11-30

### Added

- Support for non-blocking virtual audio devices. This allows integration with
  hardware devices (e.g. via PyAudio).

- Echo cancellation, noise suppression and auto gain control can now be enabled
  for virtual microphones via custom constraints.

- It is now possible to pass additional Deepgram settings to
  `start_transcription()` using the new `extra` field.

### Changed

- Transcription defaults have been removed in favor of Deepgram's defaults. This
  allows to simply specify `{"model": "nova-2"}`.

- Transcription `redact` can now also be a list of strings as supported by
  Deepgram (e.g. `["pci"]`).

### Fixed

- Fixed an issue on user leave (manual or by the server) that would prevent the
  user to rejoin.

### Other

- New demos to show how to integrate with PyAudio, how to send images and other
  improvements in existing demos.

## [0.4.0] - 2023-11-09

### Added

- Added support for capturing individual participant audio tracks.

- Added support for ejecting participants.

- Support python >= 3.7 and, on Linux, glibc >= 2.28.

### Changed

- Transcription defaults have been removed in favor of Deepgram's defaults. This
  allows to simply specify `{"model": "nova-2"}`.

- Transcription redact can now also be a list of strings as supported by
  Deepgram (e.g. `["pci"]`).

### Fixed

- Fixed a deadlock that would not allow receiving multiple simultaneous video
  renderers.

- Fixed a deadlock when a screen share was stopped.

- Fixed an issue where setting the user name could not be reflected
  automatically when requesting participants list.

- Fixed an issue that could cause joins/reconnects to not complete successfully.

- Fixed a sporadic crash that could occur when handling media streams.

### Performance

- Improved general video renderer performance.

- Improved media subscriptions stability and performance.

### Other

- Added Qt demo (similar to the existing Gtk demo).

- Qt and Gtk demos can now save the selected participant audio into a WAV file
  and can also render screen share.

## [0.3.1] - 2023-10-25

### Fixed

- Fixed an issue that could cause daily-python clients to join a session in a
  different region.

- Fixed a dead-lock that could occur when a `CallClient` is destroyed.

## [0.3.0] - 2023-10-23

### Added

- Support for sending chat messages to Daily Prebuilt
  (`CallClient.send_prebuilt_chat_message()`).

- Added Python type hints (helpful for editor completions).

- Support for Python 3.8.

### Changed

- `EventHandler.on_transcription_stopped` can now tell if transcription was
  stopped by a user or because of an error occurred.

### Removed

- Removed `detect_language` from `TranscriptionSettings`.

### Fixed

- Improved response time of `CallClient` getter functions.

- Improved low-latency performace of virtual audio devices.

- Fixed potential crash after `CallClient.leave()`.

- Improved internal safeness of participant video renderers.

- Fixed a `VirtualMicrophoneDevice` memory leak.

- Properly trigger a transcription error event if transcription can't start.

### Other

- Demos have been updated to show more real live code.

## [0.2.0] - 2023-10-03

### Added

- Support for start/stop recordings.

- Support for start/stop transcriptions and receive transcriptions messages.

### Changed

- `VirtualSpeakerDevice.read_frames()` has been improved and doesn't require the
  user to add sleeps. Therefore, it is now possible to read, for example, 10
  seconds of audio in a single call. Since the timings are now controlled
  internally, this minimizes any potential audio issues.

  The following old code:

```python
SAMPLE_RATE = 16000
READ_INTERVAL = 0.01
FRAMES_TO_READ = int(SAMPLE_RATE * READ_INTERVAL)
SECONDS_TO_READ = 10.0

for _ in range(int(SECONDS_TO_READ / READ_INTERVAL)):
    buffer = speaker.read_frames(FRAMES_TO_READ)
    time.sleep(READ_INTERVAL)
```

can be replaced with:

```python
SECONDS_TO_READ = 10
FRAMES_TO_READ = SAMPLE_RATE * SECONDS_TO_READ
buffer = speaker.read_frames(FRAMES_TO_READ)
```

### Fixed

- Fixed an issue that was causing sporadic audio gaps on macOS and in certain OS
  task scheduling scenarios.

- Network re-connections have been improved.

## [0.1.1] - 2023-09-27

### Fixed

- Fixed an issue where virtual devices could cause other Python threads to be
  blocked.

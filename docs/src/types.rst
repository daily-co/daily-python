Types
====================================

.. _AudioPublishingSettings:

AudioPublishingSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "isPublishing"
     - bool
   * - "sendSettings"
     - "speech" | "music" | `AudioSendSettings`_


.. _AudioSendSettings:

AudioSendSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "channelConfig"
     - "mono" | "stereo"
   * - "bitrate"
     - number


.. _AvailableDevices:

AvailableDevices
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "audio"
     - [ `MediaDeviceInfo`_ ]
   * - "camera"
     - [ `MediaDeviceInfo`_ ]
   * - "microphone"
     - [ `MediaDeviceInfo`_ ]
   * - "speaker"
     - [ `MediaDeviceInfo`_ ]


.. _CallClientError:

CallClientError
-----------------------------------

A string with an error message or *None*.


.. _CallParticipants:

CallParticipants
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "local"
     - `Participant`_
   * - PARTICIPANT_UUID
     - `Participant`_


.. _CallState:

CallState
-----------------------------------

"initialized" | "joining" | "joined" | "leaving" | "left"

A new :class:`daily.CallClient` instance starts in the `initialized` state. As soon as
:func:`daily.CallClient.join` is invoked, it progresses to the `joining` state,
and when the client has joined the call, it progresses further to the `joined`
state. As soon as :func:`daily.CallClient.leave` is invoked, the state changes
to `leaving`, followed by `left` when this process has completed.


.. _CanAdminPermission:

CanAdminPermission
-----------------------------------

"participants" | "streaming" | "transcription"


.. _CanSendPermission:

CanSendPermission
-----------------------------------

"camera" | "microphone" | "screenVideo" | "screenAudio" | "customVideo" | "customAudio"


.. _CanReceiveMediaPermission:

CanReceiveMediaPermission
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "video"
     - bool
   * - "audio"
     - bool
   * - "screenVideo"
     - bool
   * - "screenAudio"
     - bool
   * - "customVideo"
     - Mapping[string, bool]
   * - "customAudio"
     - Mapping[string, bool]


.. _CanReceivePermission:

CanReceivePermission
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "base"
     - bool | `CanReceiveMediaPermission`_
   * - "byUserId"
     - Mapping[string, bool | `CanReceiveMediaPermission`_]
   * - "byParticipantId"
     - Mapping[string, bool | `CanReceiveMediaPermission`_]


.. _CameraInputSettings:

CameraInputSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "isEnabled"
     - bool
   * - "settings"
     - `CameraSettings`_ or `CustomTrackSettings`_


.. _CameraSettings:

CameraSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "deviceId"
     - string (e.g. "my-video-camera")
   * - "width"
     - number
   * - "height"
     - number
   * - "frameRate"
     - number
   * - "facingMode"
     - "user" | "environment" | "left" | "right"
   * - "customConstraints"
     - `MediaTrackConstraints <https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackConstraints#properties>`_


.. _ClientSettings:

ClientSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "inputs"
     - `InputSettings`_
   * - "publishing"
     - `PublishingSettings`_
   * - "connection"
     - `ConnectionSettings`_
   * - "aboutClient"
     - dict[str, str] (custom info about your client, e.g. your app's name and version, included in the call logs for analysis; max 10 entries; keys max 64 characters (a-z, A-Z, 0-9, _, -); values max 256 characters; only used when joining)


.. _ColorFormat:

ColorFormat
-----------------------------------

"ABGR" | "ARGB" | "BGRA" | "RGBA" | "RGB" | "I420"


.. _ConnectionSettings:

ConnectionSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "initialReceiveBitrate"
     - int (your expected download bandwidth, in bits per second, between 30000 and 4294967295; the SFU starts its estimate of what it can send you from this value, and defaults to 1000000; applied when joining and when reconnecting)


.. _CustomTrack:

CustomTrack
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "id"
     - string


.. _CustomTrackInputSettings:

CustomTrackInputSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "isEnabled"
     - bool
   * - "settings"
     - `CustomTrackSettings`_


.. _CustomTrackSettings:

CustomTrackSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "customTrack"
     - `CustomTrack`_


.. _CustomVideoEncoding:

CustomVideoEncoding
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "quality"
     - "low" | "medium" | "high"
   * - "parameters"
     - `RTCRtpEncodingParameters <https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpEncodingParameters>`_


.. _DialinConnectedEvent:

DialinConnectedEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "provider"
     - string
   * - "sipCallId"
     - string
   * - "sipEndpoint"
     - string
   * - "sipFrom"
     - string
   * - "sipHeaders"
     - Mapping[string, Any]
   * - "displayName"
     - string


.. _DialinErrorDetails:

DialinErrorDetails
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sipEndpoint"
     - string
   * - "sipStatusCode"
     - number
   * - "sipReasonPhrase"
     - string


.. _DialinErrorEvent:

DialinErrorEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string (not set when "type" is "start-failed")
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "errorMsg"
     - string
   * - "type"
     - string (e.g. "start-failed")
   * - "details"
     - `DialinErrorDetails`_
   * - "provider"
     - string
   * - "sipCallId"
     - string


.. _DialinReadyEvent:

DialinReadyEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "sipEndpoint"
     - string
   * - "provider"
     - string


.. _DialinStoppedEvent:

DialinStoppedEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "provider"
     - string
   * - "sipCallId"
     - string
   * - "sipEndpoint"
     - string
   * - "sipFrom"
     - string
   * - "sipHeaders"
     - Mapping[string, Any]
   * - "sipByeHeaders"
     - Mapping[string, string]


.. _DialinWarningEvent:

DialinWarningEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "errorMsg"
     - string
   * - "provider"
     - string
   * - "sipCallId"
     - string
   * - "sipEndpoint"
     - string
   * - "sipFrom"
     - string


.. _DialoutCodecs:

DialoutCodecs
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "audio"
     - [ "PCMU" | "OPUS" | "G722" | "PCMA" ]
   * - "video"
     - [ "H264" | "VP8" ]


.. _DialoutErrorDetails:

DialoutErrorDetails
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "destination"
     - string
   * - "sipHeaders"
     - Mapping[string, string]
   * - "sipStatusCode"
     - number
   * - "sipReasonPhrase"
     - string


.. _DialoutErrorEvent:

DialoutErrorEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "errorMsg"
     - string
   * - "details"
     - `DialoutErrorDetails`_
   * - "provider"
     - string
   * - "sipCallId"
     - string


.. _DialoutEvent:

DialoutEvent
-----------------------------------

Used by the dial-out connected and answered events.

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "provider"
     - string
   * - "sipCallId"
     - string
   * - "origin"
     - string
   * - "destination"
     - string
   * - "callerId"
     - string
   * - "callerName"
     - string


.. _DialoutPermissions:

DialoutPermissions
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "canReceive"
     - `CanReceivePermission`_


.. _DialoutSettings:

DialoutSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sipUri"
     - string
   * - "phoneNumber"
     - string
   * - "provider"
     - string
   * - "displayName"
     - string
   * - "userId"
     - string
   * - "callerId"
     - string
   * - "callerName"
     - string
   * - "video"
     - bool
   * - "videoSettings"
     - `DialoutVideoSettings`_
   * - "codecs"
     - `DialoutCodecs`_
   * - "permissions"
     - `DialoutPermissions`_
   * - "extension"
     - string
   * - "waitBeforeExtensionDialSec"
     - number


.. _DialoutSendDtmfSettings:

DialoutSendDtmfSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "tones"
     - string
   * - "method"
     - "sip-info" | "telephone-event" | "auto"
   * - "digitDurationMs"
     - number


.. _DialoutStoppedEvent:

DialoutStoppedEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "provider"
     - string
   * - "sipCallId"
     - string
   * - "origin"
     - string
   * - "destination"
     - string
   * - "callerId"
     - string
   * - "callerName"
     - string
   * - "sipStatusCode"
     - number
   * - "sipReasonPhrase"
     - string
   * - "sipByeHeaders"
     - Mapping[string, string]


.. _DialoutVideoLayout:

DialoutVideoLayout
-----------------------------------

What the SIP participant sees and hears. Participant references are a
`user_id` or a session ID.

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "preset"
     - "sip-active" | "sip-grid" | "sip-single" | "sip-portrait"
   * - "maxCamStreams"
     - number ("sip-active", "sip-grid" and "sip-portrait")
   * - "participants"
     - `DialoutVideoLayoutParticipants`_ ("sip-active", "sip-grid" and "sip-portrait")
   * - "videoParticipant"
     - string ("sip-single", required)
   * - "audioParticipant"
     - string ("sip-single")
   * - "variant"
     - "vertical" | "inset" ("sip-portrait")
   * - "mainParticipant"
     - string ("sip-portrait" with "inset" variant)
   * - "insetParticipant"
     - string ("sip-portrait" with "inset" variant)


.. _DialoutVideoLayoutParticipants:

DialoutVideoLayoutParticipants
-----------------------------------

Up to 50 entries each: "*" (everyone), "owners" or a participant reference.

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "video"
     - [ string ]
   * - "audio"
     - [ string ]


.. _DialoutVideoSettings:

DialoutVideoSettings
-----------------------------------

Only applicable to SIP dial-outs with "video" set to `True`.

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "width"
     - number
   * - "height"
     - number
   * - "fps"
     - number
   * - "videoBitrate"
     - number
   * - "layout"
     - `DialoutVideoLayout`_


.. _DialoutWarningEvent:

DialoutWarningEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "userId"
     - string
   * - "actionTraceId"
     - string
   * - "errorMsg"
     - string
   * - "provider"
     - string
   * - "sipCallId"
     - string
   * - "origin"
     - string
   * - "destination"
     - string
   * - "callerId"
     - string
   * - "callerName"
     - string


.. _DtmfEvent:

DtmfEvent
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "tone"
     - string
   * - "volume"
     - number
   * - "method"
     - "sip-info" | "telephone-event" | "auto"


.. _IceConfig:

IceConfig
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "placement"
     - `IceConfigPlacement`_
   * - "iceServers"
     - [ `IceServer`_ ]


.. _IceConfigPlacement:

IceConfigPlacement
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Value
     - Description
   * - "replace"
     - Only the provided ICE servers are used
   * - "back"
     - The Daily-provided ICE servers are included first
   * - "front"
     - The provided ICE servers are included in the array first. This is the default behavior.


.. _IceServer:

IceServer
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "credential"
     - string
   * - "urls"
     - [ string ]
   * - "username"
     - string


.. _InputSettings:

InputSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "camera"
     - `CameraInputSettings`_
   * - "microphone"
     - `MicrophoneInputSettings`_
   * - "screenVideo"
     - `CustomTrackInputSettings`_
   * - "screenAudio"
     - `CustomTrackInputSettings`_


.. _JoinData:

JoinData
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "meetingSession"
     - `MeetingSession`_
   * - "participants"
     - `CallParticipants`_



.. _LiveStreamState:

LiveStreamState
-----------------------------------

"connected" | "interrupted"


.. _LiveStreamStatus:

LiveStreamStatus
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "layout"
     - `StreamingLayout`_
   * - "startedBy"
     - string
   * - "streamId"
     - string


.. _LiveStreamUpdate:

LiveStreamUpdate
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "state"
     - `LiveStreamState`_
   * - "streamId"
     - string


.. _LogLevel:

LogLevel
-----------------------------------

Off | Error | Warn | Info | Debug | Trace



.. _MediaDeviceInfo:

MediaDeviceInfo
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "deviceId"
     - string
   * - "groupId"
     - string
   * - "kind"
     - string
   * - "label"
     - string


.. _MeetingSession:

MeetingSession
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "id"
     - string


.. _MicrophoneInputSettings:

MicrophoneInputSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "isEnabled"
     - bool
   * - "settings"
     - `AudioSettings`_ or `CustomTrackSettings`_


.. _AudioSettings:

AudioSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "deviceId"
     - string
   * - "customConstraints"
     - `MediaTrackConstraints <https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackConstraints#properties>`_


.. _NetworkConnectionStatus:

NetworkConnectionStatus
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "connection"
     - "signalling" | "sendtransport" | "recvtransport"
   * - "event"
     - "connected" | "interrupted"


.. _NetworkDetailedStats:

NetworkDetailedStats
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "latest"
     - `NetworkLatestStats`_
   * - "worstVideoReceivePacketLoss"
     - number
   * - "worstVideoSendPacketLoss"
     - number


.. _NetworkLatestStats:

NetworkLatestStats
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "receiveBitsPerSecond"
     - number
   * - "sendBitsPerSecond"
     - number
   * - "timestamp"
     - number
   * - "totalRecvPacketLoss"
     - number
   * - "totalSendPacketLoss"
     - number
   * - "videoRecvBitsPerSecond"
     - number
   * - "videoRecvPacketLoss"
     - number
   * - "videoSendBitsPerSecond"
     - number
   * - "videoSendPacketLoss"
     - number


.. _NetworkStats:

NetworkStats
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "previousThreshold"
     - `NetworkThreshold`_
   * - "quality"
     - number
   * - "stats"
     - `NetworkDetailedStats`_
   * - "threshold"
     - `NetworkThreshold`_


.. _NetworkThreshold:

NetworkThreshold
-----------------------------------

"good" | "low" | "veryLow"


.. _Participant:

Participant
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "id"
     - string
   * - "info"
     - `ParticipantInfo`_
   * - "media"
     - `ParticipantMedia`_


.. _ParticipantCounts:

ParticipantCounts
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "hidden"
     - number
   * - "present"
     - number


.. _ParticipantInfo:

ParticipantInfo
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "isLocal"
     - bool
   * - "isOwner"
     - bool
   * - "joinedAt"
     - string
   * - "permissions"
     - `ParticipantPermissions`_
   * - "userId"
     - string
   * - "userName"
     - string


.. _ParticipantInputs:

ParticipantInputs
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "camera"
     - bool
   * - "microphone"
     - bool
   * - "screenShare"
     - bool


.. _ParticipantLeftReason:

ParticipantLeftReason
-----------------------------------

"leftCall" | "hidden"


.. _ParticipantMedia:

ParticipantMedia
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "camera"
     - `ParticipantMediaInfo`_
   * - "microphone"
     - `ParticipantMediaInfo`_
   * - "screenVideo"
     - `ParticipantMediaInfo`_
   * - "screenAudio"
     - `ParticipantMediaInfo`_


.. _ParticipantMediaInfo:

ParticipantMediaInfo
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "offReasons"
     - [ "user" | "bandwidth" | "sendPermission" | "receivePermission" | "remoteMute" ]
   * - "state"
     - "receivable" | "playable" | "loading" | "interrupted" | "blocked" | "off"
   * - "subscribed"
     - "subscribed" | "unsubscribed" | "staged"


.. _ParticipantPermissions:

ParticipantPermissions
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "hasPresence"
     - bool
   * - "canAdmin"
     - [ `CanAdminPermission`_ ]
   * - "canSend"
     - [ `CanSendPermission`_ ]
   * - "canReceive"
     - `CanReceivePermission`_


.. _ParticipantSubscriptions:

ParticipantSubscriptions
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - PARTICIPANT_UUID
     - `ParticipantSubscriptionSettings`_


.. _ParticipantSubscriptionSettings:

ParticipantSubscriptionSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "profile"
     - PROFILE_NAME (e.g. "base")
   * - "media"
     - `SubscriptionMediaSettings`_


.. _ParticipantUpdate:

ParticipantUpdate
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "permissions"
     - `ParticipantPermissions`_
   * - "inputsEnabled"
     - `ParticipantInputs`_


.. _PublishingSettings:

PublishingSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "camera"
     - `VideoPublishingSettings`_
   * - "microphone"
     - `AudioPublishingSettings`_
   * - "screenVideo"
     - `VideoPublishingSettings`_
   * - "screenAudio"
     - `AudioPublishingSettings`_


.. _ReceiveVideoSettings:

ReceiveVideoSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "maxQuality"
     - "low" | "medium" | "high"


.. _RecordingStatus:

RecordingStatus
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "layout"
     - `StreamingLayout`_
   * - "recordingId"
     - string
   * - "startedBy"
     - string
   * - "streamId"
     - string


.. _RemoteParticipantUpdates:

RemoteParticipantUpdates
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - PARTICIPANT_UUID
     - `ParticipantUpdate`_


.. _SipCallTransferSettings:

SipCallTransferSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "toEndPoint"
     - string
   * - "callerId"
     - string
   * - "callerName"
     - string
   * - "extension"
     - string
   * - "waitBeforeExtensionDialSec"
     - number
   * - "sipHeaders"
     - Mapping[string, string]


.. _StopDialinSettings:

StopDialinSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "sessionId"
     - string
   * - "scope"
     - "call" | "endpoint"
   * - "sipHeaders"
     - Mapping[string, string]


.. _StreamingAudioSettings:

StreamingAudioSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "bitrate"
     - number


.. _StreamingLayout:

StreamingLayout
-----------------------------------

For more details see the `layout object <https://docs.daily.co/reference/daily-js/instance-methods/start-recording#control-cloud-recording-layouts>`_.


.. _StreamingSettings:

StreamingSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "video"
     - `StreamingVideoSettings`_
   * - "audio"
     - `StreamingAudioSettings`_
   * - "maxDuration"
     - number
   * - "layout"
     - `StreamingLayout`_


.. _StreamingUpdateSettings:

StreamingUpdateSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "layout"
     - `StreamingLayout`_


.. _StreamingVideoSettings:

StreamingVideoSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "width"
     - number
   * - "height"
     - number
   * - "fps"
     - number
   * - "backgroundColor"
     - string (#rrggbb | #aarrggbb)
   * - "bitrate"
     - number


.. _SubscriptionMediaSettings:

SubscriptionMediaSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "camera"
     - "subscribed" | "unsubscribed" | `SubscriptionVideoSettings`_
   * - "microphone"
     - "subscribed" | "unsubscribed"
   * - "screenVideo"
     - "subscribed" | "unsubscribed" | `SubscriptionVideoSettings`_
   * - "screenAudio"
     - "subscribed" | "unsubscribed"


.. _SubscriptionProfileSettings:

SubscriptionProfileSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - PROFILE_NAME (e.g. "base")
     - `SubscriptionMediaSettings`_


.. _SubscriptionVideoSettings:

SubscriptionVideoSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "subscriptionState"
     - "subscribed" | "unsubscribed"
   * - "receiveSettings"
     - `ReceiveVideoSettings`_


.. _TranscriptionMessage:

TranscriptionMessage
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "participantId"
     - string
   * - "text"
     - string
   * - "timestamp"
     - string (ISO 8601)
   * - "trackType"
     - string
   * - "rawResponse"
     - Mapping[string, Any] (includes Deepgram's response if `includeRawResponse` was enabled)

.. _TranscriptionSettings:

TranscriptionSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "language"
     - string (see Deepgram's `Language <https://developers.deepgram.com/docs/language>`_)
   * - "model"
     - string (see Deepgram's `Model <https://developers.deepgram.com/docs/model>`_)
   * - "tier"
     - string (this field is deprecated, use `model` instead)
   * - "profanity_filter"
     - bool (see Deepgram's `Profanity Filter <https://developers.deepgram.com/docs/profanity-filter>`_)
   * - "redact"
     - bool | list (see Deepgram's `Redaction <https://developers.deepgram.com/docs/redaction>`_)
   * - "punctuate"
     - bool (see Deepgram's `Punctuation <https://developers.deepgram.com/docs/punctuation>`_)
   * - "endpointing"
     - bool | number (see Deepgram's `Endpointing <https://developers.deepgram.com/docs/endpointing>`_)
   * - "extra"
     - Mapping[string, Any] (any additional Deepgram settings)
   * - "includeRawResponse"
     - bool (whether Deepgram's raw response should be included in all transcription messages)
   * - "participants"
     - list[string] (session IDs of the participants to transcribe; everyone is transcribed when omitted)
   * - "instanceId"
     - string (UUID identifying this transcription instance; needed to run multiple transcriptions in the same room)

.. _TranscriptionStatus:

TranscriptionStatus
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "language"
     - string (see Deepgram's `Language <https://developers.deepgram.com/docs/language>`_)
   * - "model"
     - string (see Deepgram's `Model <https://developers.deepgram.com/docs/model>`_)
   * - "tier"
     - string (this field is deprecated, use `model` instead)
   * - "startedBy"
     - string
   * - "instanceId"
     - string
   * - "transcriptId"
     - string

.. _TranscriptionUpdated:

TranscriptionUpdated
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "participants"
     - [ string ]
   * - "instanceId"
     - string
   * - "updatedBy"
     - string


.. _VideoPublishingSettings:

VideoPublishingSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "isPublishing"
     - bool
   * - "sendSettings"
     - `VideoSendSettings`_


.. _VideoSendSettings:

VideoSendSettings
-----------------------------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Key
     - Value
   * - "maxQuality"
     - "low" | "medium" | "high"
   * - "preferredCodec"
     - "VP8" | "VP9" | "H264" | "H265"
   * - "encodings"
     - "adaptiveHEVC" | [ `CustomVideoEncoding`_ ]
   * - "allowAdaptiveLayers"
     - bool
   * - "startBitrate"
     - int (bits per second the video encoder starts sending at before bandwidth estimation adapts it, at least 1000; defaults to 1000000)
   * - "adaptiveLayerMaxBitrate"
     - int | None (caps, in bits per second, the bitrate adaptive bitrate can ramp up to; None removes a cap set before)

DEVELOPMENT RESEARCH
====================

Analysis made by Gemini, primary concepts for the application.
--------------------------------------------------------------

Given your criteria (a 5-year device update cutoff, full-duplex talkback, and ultra-low mic-to-speaker latency over a local Wi-Fi LAN), here is the exact Android stack that fits your requirements cleanly.

1. Target Android Versions (minSdk & targetSdk)

Based on your 5-year cutoff rule (excluding devices whose OS stopped receiving updates around 5 years ago, i.e., Android 8/9/10):
* Set minSdk = 31 (Android 12) or minSdk = 30 (Android 11):
   * Android 11 (API 30) was released in September 2020 and lost security updates in February 2024.
   * Android 12 (API 31) was released in October 2021 (5 years ago). Setting minSdk = 31 covers ~80%+ of active Android devices while allowing you to use modern, clean APIs (like NetworkCallback with `FLAG_INCLUDE_LOCATION_INFO` and modern foreground service types) without legacy workarounds.
   * Note: Even if you drop minSdk to 29 (Android 10) or 30 (Android 11) to catch a few extra older phones, it adds almost zero code complexity for your use case. [1](https://endoflife.date/android)
* Set targetSdk = 36 or 37: Google Play requires targeting the latest SDKs (Android 16/17).

2. Full-Duplex Audio on Android (Simultaneous Send & Receive)

Since you're already writing C++ for libsrt, bypass the high-level Java/Kotlin AudioRecord and AudioTrack classes completely—they add unnecessary buffering and JNI crossings.
* Use Google's Oboe C++ Library: Oboe is Google's official C++ wrapper over AAudio that gives you direct, low-latency hardware access and handles device-specific driver quirks automatically. [1](https://developer.android.com/games/sdk/oboe/low-latency-audio), [2](https://developer.android.com/games/sdk/oboe)
* How to wire full-duplex in Oboe:
   * Open two streams: one `Direction::Output` (speaker/headset) and one `Direction::Input` (mic).
   * Set both to `PerformanceMode::LowLatency` and `SharingMode::Exclusive`.
   * Drive everything from the Output Callback: Register an `AudioStreamDataCallback` on the output stream. Every time the speaker hardware pulls a burst of audio frames (typically every 2–5 ms at 48 kHz), perform a non-blocking read (`timeoutNanos = 0`) from the input stream inside that same high-priority thread.
   * Feed the captured mic frames into a lock-free ring buffer for your SRT sender thread, and pull incoming SRT audio frames from a lock-free jitter/ring buffer into the output buffer. [1](https://github.com/google/oboe/blob/master/docs/FullGuide.md), [2](https://developer.android.com/games/sdk/oboe/low-latency-audio)
* Echo Cancellation (Crucial for Speakerphone): If two phones are in the same room or using speakers instead of headsets, mic-to-speaker feedback will howl without Acoustic Echo Cancellation (AEC). Set `oboe::InputPreset::VoiceCommunication` on the input stream and `oboe::Usage::VoiceCommunication` on the output stream—this instructs Android's audio HAL to engage hardware AEC and noise suppression automatically.

3. Audio Format / Codec: Raw PCM vs. Opus

Because you are strictly on a single local Wi-Fi network, bandwidth is virtually free compared to the internet, so latency and CPU simplicity win:

```
| Option           | Bitrate (Mono, 48 kHz) | Algorithmic Latency  | Pros & Cons for Local Wi-Fi                          |
+------------------+------------------------+----------------------+------------------------------------------------------+
| Uncompressed PCM | 768 kbps               | 0 ms                 | Fastest & simplest. Zero encoding/decoding delay,    |
| (16-bit)         | (or 384 kbps @ 24 kHz) |                      | zero CPU overhead, trivial packetization, and immune |
|                  |                        |                      | to codec state corruption. ~0.77 Mbps is negligible  |
|                  |                        |                      | on any modern Wi-Fi.                                 |
+------------------+------------------------+----------------------+------------------------------------------------------+
| Opus (libopus)   | 32–64 kbps             | 2.5 ms – 10 ms       | Best if you expect congested Wi-Fi or many           |
|                  |                        | (frame size)         | simultaneous talkers (e.g., an intercom group).      |
|                  |                        |                      | Adds ~5–10 ms total encode+decode latency and minor  |
|                  |                        |                      | C++ integration.                                     |
+------------------+------------------------+----------------------+------------------------------------------------------+
```

Recommendation: Start with 16-bit Mono PCM at 48 kHz (matching Android's native hardware sample rate so Android doesn't run a resampler in software, which adds latency). A 5 ms chunk of 48 kHz mono 16-bit PCM is 480 bytes—well below standard Wi-Fi MTU (~1500 bytes), fitting cleanly into a single SRT live-mode packet (`SRTO_TRANSTYPE = SRTT_LIVE`) with `SRTO_PAYLOADSIZE` set accordingly. [1](https://developer.android.com/games/sdk/oboe/low-latency-audio)

> Mixin comment:
> It seems to be even the best option to support multiple formats and apply format settings to particular Wi-Fi network, per user's selection. The user should advertise the preferred selection in the self-advertisement protocol.

Summary Pipeline (End-to-End ~15–30 ms Glass-to-Glass)

1. Oboe Input (48 kHz, VoiceCommunication, LowLatency) captures 5 ms (240 frames) → Lock-free SPSC ring buffer.
2. SRT Sender Thread pops 480 bytes → `srt_sendmsg2()` over UDP 2255 (with `SRTO_LATENCY` set to ~20 ms).
3. SRT Receiver Thread calls `srt_recvmsg()` → Lock-free SPSC ring buffer.
4. Oboe Output Callback pulls 240 frames → Hardware speaker/earpiece.

AI postfix for further steps:
-----------------------------

If you'd like to explore the next piece of the architecture, let me know whether this is 1-to-1 (walkie-talkie / phone call) or 1-to-many / many-to-many (intercom / group talkback), and I can outline how to structure the SRT connections and mDNS discovery for that topology.



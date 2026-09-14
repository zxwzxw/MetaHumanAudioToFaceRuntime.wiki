# MetaHumanAudioToFaceRuntime Wiki

Version **1.4** · Updated **2026-09-14** · **UE 5.6 / 5.7 / 5.8 · Win64**

[中文文档](https://github.com/zxwzxw/MetaHumanAudioToFaceRuntime/wiki/MetaHumanAudioToFaceRuntime-Wiki%EF%BC%88%E4%B8%AD%E6%96%87%EF%BC%89)

## 1. Overview

MetaHumanAudioToFaceRuntime converts WAV files, project Sound Wave assets, and streaming PCM into runtime MetaHuman facial animation. It provides Blueprint controls, optional audio playback, facial intensity and smoothing controls, emotion blending, blink, gaze, and optional head/body motion.

The plugin accepts audio supplied by TTS or dialogue services. It does not require a microphone, and it does not provide speech synthesis, speech recognition, or a cloud dialogue service itself.

Use the package built for your engine version. The three packages share version number 1.4, but use different engine speech solvers and are not interchangeable.

## 2. What's new in 1.4

### Common improvements: UE 5.6, 5.7, and 5.8

- Speech onset blends from the currently displayed mouth pose, improving the first frame and consecutive replies. Leading silence allows the previous open mouth to relax.
- Final release treats the jaw, lips, tongue, and mouth corners separately. Motion already closing toward rest is retained, with bounded movement to prevent overshoot or rebound.
- Small residual mouth poses settle sooner. Optional `MouthRestCurves` define a character-specific resting mouth pose.
- Streaming fixes address premature face advancement during prebuffering, catch-up after starvation, repeated completion notifications, and delayed completion skipping the tail.
- Idle silence already solved at the end of a stream counts toward the configured tail.
- Existing Begin/Feed/End Blueprint signatures remain compatible with AliyunRealtimeVoice and RealtimeVoice.

### Additional model adaptation: UE 5.7 and 5.8

- `SilenceMouthGraceSeconds` defaults to 0.20 seconds. After sustained quiet input, articulation curves relax smoothly while mouth corners, dimple, and stretch expression curves retain their model/expression output. Audible speech releases this restriction.
- UE 5.7 retains Solar's emotion and lookahead inputs. Effective silence grace is the greater of the configured value and `SolverLookaheadFrames × 0.02 + 0.08` seconds.
- UE 5.8 retains Epic's StreamingADA V4 solver. Its context is initialized by the engine; the plugin no longer feeds an additional second of prewarm silence. `GetWarmupDurationSeconds()` returns 0; the model still has a one-second context.
- In UE 5.8, procedural blinking owns the core left/right blink curves when enabled. Disabling it preserves model blinking.
- If idle silence has already advanced the solver before a delayed End, an old incomplete terminal chunk is not replayed. This affects up to 20 ms of stale, previously unsolved audio; queued audio with an early End is preserved.

These additional adaptations are present in the updated 5.7/5.8 packages. They were not added to the 5.6 package in this update.

## 3. Installation and requirements

1. Close the editor before replacing an installed plugin. Back up your previous package and Blueprint settings.
2. Select the matching UE 5.6, 5.7, or 5.8 package. Install one version under `<Project>/Plugins/MetaHumanAudioToFaceRuntime/`.
3. Ensure `MetaHumanAudioToFaceRuntime.uplugin` is directly inside that folder, not inside a second nested release folder.
4. Enable the plugin and its dependencies; restart the editor. Source packages require a C++ toolchain supported by the selected Unreal Engine to compile.
5. Use a MetaHuman with its Face Skeletal Mesh Component and compatible animation setup. A Body/Torso component is needed for body motion and may participate in the assembled character's Live Link route.

| Engine package | Speech solver | Dependencies declared by the package |
|---|---|---|
| UE 5.6 | Engine-specific NNE audio-to-face path | LiveLink, MetaHumanCoreTech, MetaHumanCharacter, NNERuntimeORT |
| UE 5.7 | Solar / direct NNE inference | Same dependencies as 5.6 |
| UE 5.8 | Epic StreamingADA / SpeechAnimationSolver V4 | Same dependencies plus StreamingADA |

Win64 is the declared target platform. Do not reuse another engine version's DLLs or copy its model assets into your engine. NNE and other transitive engine dependencies must also remain available.

Legacy Quixel characters and characters assembled by the engine can use different Live Link receivers. The plugin resolves the appropriate route; retain the character's compatible Face/Body AnimBP setup instead of replacing it with an unrelated animation class.

## 4. Quick start: WAV and Sound Wave

1. Add `MetaHumanAudioToFaceComponent` to the MetaHuman Actor.
2. Set **Target Skeletal Mesh Component** to the Face component. Automatic resolution is available, but an explicit selection helps diagnose ambiguous characters.
3. Leave **Auto Apply Curves To Target** enabled.
4. Choose one audio player. Enable **Auto Play Audio** to let this component play the audio, or disable it if another system plays it.
5. Call `Start From Wav File(FilePath)` with an accessible absolute path, or `Start From Sound Wave(SoundWave)` with a project audio asset.
6. Handle `OnPlaybackError` and display `GetLastError()` if starting fails.

Use ordinary PCM WAV for file playback. Streaming input has a stricter format, described below. A file stored on your development machine is not automatically included in a packaged application.

Sound Wave extraction includes a runtime decoding path for cooked assets. If decoding fails for a streaming asset, try **Loading Behavior → Force Inline**, or supply PCM through the streaming API. Verify the chosen asset and codec in your own packaged application.

## 5. Streaming: TTS and realtime dialogue

Connect the existing audio events to these nodes:

```text
OnTtsAudioStarted(SampleRate, NumChannels)
    → Begin Audio Stream(SampleRate, NumChannels, true)

OnTtsAudioChunk(Pcm16Bytes, ...)
    → Feed Audio Stream(Pcm16Bytes)

OnTtsAudioFinished
    → End Audio Stream()
```

Input requirements:

- Signed 16-bit little-endian PCM; interleaved channels.
- Sample rate and channel count must match the values passed to Begin. 24000 Hz mono is a common example, not a conversion applied to every provider.
- Pass raw PCM bytes, without a WAV header or MP3/Opus/AAC container.
- Each chunk must contain complete audio frames: byte count divisible by `NumChannels × 2`.
- Supply audio in order on the game thread. Marshal callbacks from background threads before invoking the component.
- The plugin converts audio to the solver's 16 kHz mono input internally.

### Audio ownership

| Audio player | Component Auto Play Audio | Buffering behavior |
|---|---|---|
| AliyunRealtimeVoice or RealtimeVoice | Off | Face clock starts with the first PCM; no additional component prebuffer |
| MetaHumanAudioToFaceComponent | On | Audio and face start when the component prebuffer is ready |

For Aliyun, disable **Play TTS Locally** when this component owns playback. For other providers, disable their local audio playback option. Avoid playing the same audio twice.

The existing PCM events do not expose the external player's exact playback cursor. External synchronization uses an estimated clock; unusual buffering, seeking, or speed changes need integration-specific handling. Changing this component's `PlaybackRate` does not change an external voice player's speed.

### Completion and interruption

`EndAudioStream()` means no more PCM will arrive. It is a soft completion: queued speech and the model tail continue. Repeated End calls are ignored.

`OnPlaybackFinished` fires at playback/model-tail completion, when the final visual release starts. It does not guarantee that all release curves have reached rest.

Use `Stop()` for immediate interruption. A voice plugin may also emit its finished event when interrupted, so route an explicit interruption event to Stop when immediate cancellation is required. Calling Begin for the next reply replaces the previous stream and retains the displayed face for onset blending; a separate Stop is unnecessary for a normal reply transition.

## 6. Mouth transitions and essential settings

Property names below are code identifiers; editor display labels use spaced words.

| Property | Default | Use |
|---|---|---|
| `StartFadeInSeconds` | 0.1 s | Onset blend; 0 disables the onset transition |
| `FinishFadeOutSeconds` | 0.4 s | Base final release duration; actual duration varies by region and residual pose; 0 makes final reset immediate |
| `MouthRestCurves` | Empty | Optional mouth resting curve values; empty uses zero rest |
| `TailSilenceSeconds` | 1.0 s | Solver-only tail; no audible silence is played by this padding |
| `StreamingPrebufferSeconds` | 0.20 s | Startup buffer when this component plays audio |
| `StreamingIdleSilenceThresholdSeconds` | 0.05 s | Begin solver silence after the available audio and its playback time are exhausted; 0 disables idle padding |
| `bResetFaceOnFinish` | true | Enable final reset/release; false skips that final reset |
| `SilenceMouthGraceSeconds` | 0.20 s | Sustained quiet-input grace, updated UE 5.7/5.8 only; range 0.08–0.50 s |

`MouthRestCurves` only accepts mouth-related curves. It does not capture the AnimBP's idle face automatically or preserve an arbitrary emotion layer. Use curves supported by your character; for example, `CTRL_expressions_jawOpen` can define a subtle resting jaw.

In updated 5.7/5.8, quiet-input articulation settling also applies during pauses and file playback, independently of the final reset switch. Setting `FinishFadeOutSeconds` to 0 disables this quiet-input settling while retaining immediate final-reset behavior.

Keep defaults for an initial comparison. Shortening the tail may increase residual model motion; a one-second silent context does not guarantee all model curves become zero. The quiet-input guard is based on PCM energy, not phoneme recognition. Very soft speech can be classified as quiet, so validate soft consonants before reducing the grace.

## 7. Expressions, emotion, gaze, and motion

| Group | Main controls | Guidance |
|---|---|---|
| Face strength | `FaceIntensity`, `MouthIntensity`, `UpperFaceIntensity`, `EyeIntensity` | Tune mouth strength before amplifying the entire face |
| Smoothing | `CurveSmoothing`, `MouthSmoothingScale`, `MouthOpenSmoothingScale`, `MouthCloseSmoothingScale` | Excess smoothing can soften consonants; tune opening and closing separately |
| Emotion | `bEnableEmotionLayer`, `bAutoDetectEmotionFromAudio`, `ManualEmotionIntensity`, `AutoEmotionMaxIntensity`, `EmotionBlendSpeed` | Compare lipsync with the emotion layer off before increasing expression strength |
| Blink | `bEnableProceduralBlink`, `BlinkStrength`, `BlinkIntervalRangeSeconds`, `BlinkDurationRangeSeconds` | Updated 5.8 avoids stacking the two core model/procedural blink curves |
| Gaze | `bEnableProceduralGaze`, `GazeIntensity`, `GazeMaxYawDegrees`, `GazeMaxPitchDegrees`, `GazeSmoothingSpeed` | Tune for the camera distance and character rig |
| Head | `bEnableProceduralHeadMotion`, `HeadSpeechMotionStrength`, `HeadIdleMotionStrength`, maximum angles | Off by default; enabling can override existing head animation |
| Body | `bEnableProceduralBodyMotion`, `BodyMotionStrength`, breathing/nod/sway controls | Off by default; select the intended Body/Torso component |

Manual emotion choices: Neutral, Happy, Angry, Sad, Surprised, Nervous. `SetManualEmotion` disables automatic emotion detection; `EnableAutoEmotionDetection(true)` enables it again.

ML emotion detection is optional and off by default. Assign a compatible `EmotionRecognitionModelData` asset and configure its input length, output class indices, logits/probability mode, confidence threshold, and inference interval. Arbitrary ONNX models are not plug-and-play. Check `IsMachineLearningEmotionModelReady()` and the ML error/debug queries.

UE 5.7 has native Solar mood inputs in addition to the expression layer. UE 5.8's current wrapper supplies Neutral to its solver; the component's external emotion layer remains separate.

Available tuning presets: Custom, Realistic Dialogue, Cinematic Close-Up, Expressive Stylized, Live Stream Presenter. Use `ApplyRecommendedTuningPreset` or `ApplySelectedTuningPreset`; applying a preset can replace your saved tuning values.

## 8. Editor preview

Set **Preview Sound Wave** or **Preview Wav File Path** in the component Details panel.

- **Preview In Editor (Auto)** prefers Sound Wave, then WAV.
- **Preview Sound Wave In Editor** uses the selected asset only.
- **Preview Wav File In Editor** uses the file path only.
- Pause, resume, seek, restart, and stop preview controls are also available.

Preview temporarily enables realtime viewport ticking and restores it when stopped or the component is destroyed. After recompiling the character Blueprint, confirm the current Face component is resolved if preview appears frozen.

## 9. Blueprint reference and events

| Task | Functions |
|---|---|
| Start | `StartFromWavFile`, `StartFromSoundWave` |
| Playback | `Pause`, `Resume`, `TogglePause`, `SeekToTime`, `Restart`, `Stop`, `ResetFace` |
| Stream | `BeginAudioStream`, `FeedAudioStream`, `EndAudioStream`, `IsAudioStreaming` |
| Status | `GetPlaybackState`, `GetCurrentTimeSeconds`, `GetProgress`, `GetRemainingTimeSeconds`, `GetCurrentFrame`, `GetLastError` |
| Target diagnosis | `ResolveTargetSkeletalMeshComponent`, `GetResolvedTargetComponentName` |
| Sound | `SetMuted`, `SetAudioVolumeMultiplierValue`, `SetPlaybackRateValue` |
| Emotion | `SetManualEmotion`, `EnableAutoEmotionDetection`, `GetCurrentEmotion`, `GetCurrentEmotionIntensity` |

Playback states: Stopped, Priming, Paused, Playing, Finished, Error. Use file/asset playback controls for ordinary seek/restart workflows; do not assume those controls manipulate a cloud voice service or its external playback queue.

Events: `OnFrameGenerated`, `OnPlaybackStateChanged`, `OnPlaybackStarted`, `OnPlaybackPaused`, `OnPlaybackResumed`, `OnPlaybackSeeked`, `OnPlaybackFinished`, `OnPlaybackError`, `OnMachineLearningEmotionRecognized`.

## 10. Packaging and upgrades

Keep the matching package's Config files and its required engine plugins. Preserve the model cook entries supplied with the package: `/MetaHumanCoreTech/RealtimeAudio` for the older path and `/StreamingADA` for the 5.8 solver. Do not replace one version's Config with another version's files.

Include referenced Sound Wave/model assets in the cook. For external WAV files, arrange deployment to an accessible runtime path. Test audio decoding, face routing, and model loading in a packaged application.

Version 1.4 keeps existing Blueprint stream interfaces. Saved Blueprint values are retained, so an upgrade does not automatically replace custom values with new defaults. Source distributions omit generated Binaries/Intermediate; compile with the matching engine. Binary distributions require matching engine binaries.

## 11. Troubleshooting

| Symptom | Check |
|---|---|
| Audio plays but face does not | Start return value, last error, Face selection, Auto Apply, Live Link receiver and original AnimBP setup |
| Face moves but no audio | Audio ownership, Auto Play Audio, mute/volume, producer playback settings |
| Double sound | Enable only one audio player |
| Startup misalignment | Matching PCM format, external player latency, component prebuffer and version-specific prewarm behavior |
| Mouth hangs or reopens at the end | End notification, idle padding, release/reset settings, updated 5.7/5.8 silence grace |
| Soft consonants disappear | Excess smoothing, low mouth intensity, quiet-input grace and actual source loudness |
| Head conflicts with an animation | Disable procedural head motion or confirm the intended head receiver |
| Sound Wave fails after packaging | Cooked asset inclusion, runtime decoder errors, try Force Inline |
| Model load fails | Matching engine package, declared dependencies, original engine model assets and cook entries |

## 12. Validation scope

For the updated 5.7/5.8 1.4 packages, Editor, UnrealGame Development, and Shipping plugin builds passed. Each version passed three speech-transition automation tests and one parameter-validation test. A local 2.944-second recorded-speech inference replay covered early/late completion and expression layers off/on: four cases per engine, with no jaw reopening after the tested quiet grace and final mouth curves returning to rest.

These checks are numerical and real-model inference tests. They do not establish identical behavior for every voice/character, perfect external audio synchronization, or fully human visual performance. This adaptation round did not perform character viewport comparison, cloud dialogue sessions, full cook, or packaged runtime tests, and did not rebuild UE 5.6.

## 13. Support

Report plugin/engine version, character origin, audio format, playback owner, Blueprint settings, `GetLastError()`, and the first relevant log error. Include a short reproducible audio sample when possible.

Support: **zhoujunhua91@gmail.com**

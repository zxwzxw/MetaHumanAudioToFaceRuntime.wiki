## 1. Overview

`MetaHumanAudioToFaceRuntime` is a UE 5.6+ Win64 runtime plugin that converts WAV or streaming PCM audio into real-time MetaHuman facial animation.

Core capabilities:

- Drive lipsync and facial curves from WAV files
- Streaming audio driving (ideal for TTS/realtime dialog)
- Optional synchronized audio playback
- Procedural blink, gaze, head motion, and body micro-motion
- Emotion layer blending (rule-based / ML)
- Blueprint-callable controls and events

---

## 🆕 What's New (1.1)

**Drive from audio assets + editor-preview improvements**

- **Drive directly from a `USoundWave` asset**: new Blueprint function `Start From Sound Wave(SoundWave)` — no local WAV path needed, just pick an audio asset from your project (auto-play, `Restart`, etc. all work the same).
- **Editor preview supports two audio sources — you choose which**: the Details "Editor Preview" section adds a `Preview Sound Wave` asset slot alongside the existing `Preview Wav File Path`. Three buttons:
  - **Preview In Editor (Auto)**: uses the Sound Wave if assigned, otherwise the WAV path.
  - **Preview Sound Wave In Editor**: uses the audio asset only.
  - **Preview Wav File In Editor**: uses the local WAV path only.
  - Matching Blueprint functions: `Preview In Editor` / `Preview Sound Wave In Editor` / `Preview Wav File In Editor`.
- **Fix: "expressions sometimes don't play in the editor"**: while previewing, the plugin temporarily forces the level viewport(s) into Realtime so the editor world keeps ticking — the face no longer freezes when the viewport isn't realtime (restored automatically on stop / component destroy).
- **Fix: "plays only once in the editor"**: after a Blueprint recompile or component reconstruction the old Face component is renamed `TRASH_*` / `REINST_*` and goes stale; the resolver now detects this and re-resolves to the new Face component, so repeated previews stay reliable.

> Upgrade note: all of the above is purely additive — existing `Start From Wav File` / `Preview In Editor` APIs and behavior remain compatible.

---

## 2. Requirements

- Unreal Engine `5.6+`
- Target platform `Win64`
- Enabled plugins: `MetaHuman`, `MetaHumanCoreTech`, `LiveLink`, `NNE`, `NNERuntimeORT`
- A Face `SkeletalMeshComponent` on your MetaHuman character
- A Body/Torso `SkeletalMeshComponent` is recommended if body micro-motion is enabled

---

## 3. Blueprint Quick Start (WAV)

1. Add `MetaHumanAudioToFaceComponent` to your MetaHuman Actor.
2. Set `Target Skeletal Mesh Component` to the Face component (or leave empty to auto-resolve by component name containing `Face`).
3. (Optional) Set `Body Motion Skeletal Mesh Component` to Body/Torso.
4. Call `Start From Wav File(FilePath)` using an absolute path; or call `Start From Sound Wave(SoundWave)` to drive directly from an in-project audio asset (no file path needed).
5. Control playback using `Pause` / `Resume` / `Seek To Time` / `Restart` / `Stop`.

---

## 4. Streaming Blueprint Flow (Realtime Dialog/TTS)

Minimum flow:

- `Begin Audio Stream(SampleRate, NumChannels, PrewarmSolver)`
- Repeatedly call `Feed Audio Stream(Pcm16Bytes)`
- Call `End Audio Stream()` when done

Recommended values:

- `SampleRate = 24000`
- `NumChannels = 1`
- `PrewarmSolver = true`

Notes:

- `Feed Audio Stream` input must be **16-bit little-endian PCM, interleaved**.
- Streaming mode and WAV mode are mutually exclusive; switching mode will stop the other internally.
- `End Audio Stream` is a soft end: remaining buffered audio continues to drive animation until it naturally finishes.

---

## 5. Key Blueprint Functions

### Playback Control

- `StartFromWavFile(FilePath)`: Load and start WAV-driven playback
- `StartFromSoundWave(SoundWave)`: Drive directly from a `USoundWave` asset (no file path needed)
- `Stop()`: Stop audio and facial driving
- `Pause()` / `Resume()` / `TogglePause()`
- `SeekToTime(TimeSeconds)`: Seek to target playback time
- `Restart()`: Restart from the beginning

### Streaming Control

- `BeginAudioStream(SampleRate, NumChannels, bPrewarmSolver)`
- `FeedAudioStream(Pcm16Bytes)`
- `EndAudioStream()`
- `IsAudioStreaming()`

### Query

- `GetPlaybackState()`
- `GetCurrentTimeSeconds()` / `GetProgress()` / `GetRemainingTimeSeconds()`
- `GetCurrentFrame()`
- `GetLastError()`

### Emotion

- `SetManualEmotion(Emotion, Intensity)`
- `EnableAutoEmotionDetection(bEnable)`
- `GetCurrentEmotion()` / `GetCurrentEmotionIntensity()`

### Editor Preview

- `PreviewInEditor()` (auto: Sound Wave first, otherwise the WAV path)
- `PreviewSoundWaveInEditor()` (uses the `Preview Sound Wave` asset only) / `PreviewWavFileInEditor()` (uses the `Preview Wav File Path` only)
- `PausePreviewInEditor()` / `ResumePreviewInEditor()` / `SeekPreviewInEditor()` / `StopPreviewInEditor()`

---

## 6. Essential Parameter Meanings (Tune These First)

> Ordered by impact and frequency of use.

### 6.1 Core Drive

- `bAutoApplyCurvesToTarget`
  - Auto-apply solved facial curves to the target Face mesh.

- `PlaybackRate`
  - Global playback speed multiplier for both audio and facial animation.

- `bAutoPlayAudio`
  - Whether the component also plays audio (can be disabled for lipsync-only mode).

- `bResetFaceOnFinish`
  - Reset face curves to neutral after playback ends.

### 6.2 Expression & Smoothing

- `FaceIntensity`: Overall facial intensity
- `MouthIntensity`: Mouth/lip curve intensity
- `UpperFaceIntensity`: Upper-face intensity
- `EyeIntensity`: Eye-related intensity
- `CurveSmoothing`: Global smoothing; higher values are steadier but less responsive

### 6.3 Streaming Critical

- `StreamingPrebufferSeconds`
  - Seconds of audio to prebuffer before start; more stable but increases startup latency.

- `FinishFadeOutSeconds`
  - Fade duration from final talking expression back to neutral.

- `StreamingIdleSilenceThresholdSeconds`
  - If stream gaps exceed this threshold, silence is injected so the face decays naturally.

### 6.4 Emotion Layer

- `bEnableEmotionLayer`: Enable emotion layer
- `bAutoDetectEmotionFromAudio`: Automatic emotion detection
- `ManualEmotion` + `ManualEmotionIntensity`: Manual emotion and its intensity
- `AutoEmotionMaxIntensity`: Max blending strength for auto emotion
- `EmotionBlendSpeed`: Emotion transition blend speed

### 6.5 ML Emotion Recognition (Optional)

- `bUseMachineLearningEmotionDetection`: Enable ML-based emotion recognition
- `EmotionRecognitionModelData`: `UNNEModelData` model asset reference
- `EmotionMLInferenceIntervalSeconds`: Inference interval (avoid values that are too low)
- `EmotionMLConfidenceThreshold`: Falls back to Neutral below this threshold

### 6.6 Procedural Blink

- `bEnableProceduralBlink`: Enable switch
- `BlinkStrength`: Blink strength
- `BlinkIntervalRangeSeconds`: Blink interval range
- `BlinkDurationRangeSeconds`: Single blink duration range

### 6.7 Procedural Gaze

- `bEnableProceduralGaze`: Enable switch
- `GazeIntensity`: Gaze offset intensity
- `GazeMaxYawDegrees`, `GazeMaxPitchDegrees`: Max horizontal/vertical gaze angles
- `GazeSmoothingSpeed`: Gaze transition smoothing speed
- `bEnableOccasionalLookAtCamera`: Occasionally look at camera

### 6.8 Head and Body Motion (Advanced)

- `bEnableProceduralHeadMotion`: Procedural head motion (may conflict with existing Anim Class)
- `HeadSpeechMotionStrength`: Speech-accent head motion strength
- `bEnableProceduralBodyMotion`: Procedural upper-body micro-motion switch
- `BodyMotionStrength`: Overall body micro-motion strength

---

## 7. Recommended Tuning Baseline

For realistic dialogue scenes:

- Keep `SelectedTuningPreset = RealisticDialogue`
- `FaceIntensity = 1.0`
- `MouthIntensity = 1.05 ~ 1.15`
- `CurveSmoothing = 0.15 ~ 0.22`
- Streaming recommendation: `StreamingPrebufferSeconds = 0.12 ~ 0.20`
- Streaming recommendation: `StreamingIdleSilenceThresholdSeconds = 0.05`

---

## 8. Troubleshooting

- Mouth not moving
  - Verify `Target Skeletal Mesh Component` points to the Face component.

- Audio plays but lips are weak
  - Increase `MouthIntensity` and reduce `CurveSmoothing`.

- Streaming startup stutter
  - Increase `StreamingPrebufferSeconds` (for example, 0.20).

- Face freezes between utterances
  - Ensure `StreamingIdleSilenceThresholdSeconds > 0`.

- Emotion not visible enough
  - Enable `bEnableEmotionLayer`, raise `EmotionLayerCurveScale`, and verify your Face AnimBP consumes those curves.

- Expressions sometimes don't play in the editor (audio only, face frozen)
  - Fixed since 1.1: preview now forces the viewport into Realtime. If it still doesn't move, confirm you clicked a Preview button in the editor (not PIE) and that the target points to the Face.

- Plays only once in the editor; the second time (after editing a property / recompiling the BP) the face doesn't move
  - Fixed since 1.1: a stale `TRASH_*` target after component reconstruction is now auto-re-resolved. On older builds, click `Stop Preview In Editor` first, then preview again.

- Want to use an in-project audio asset instead of a WAV on disk
  - Use `Start From Sound Wave`, or set `Preview Sound Wave` in the Details panel and click `Preview Sound Wave In Editor`.

---

## 9. Related Docs


---

## 10. Suggested GitHub Wiki Page Split

This document can be split into:

- `Home` (condensed)
- `Blueprint Quick Start`
- `Streaming Integration`
- `Parameter Reference`
- `Troubleshooting`

---

## Appendix A — Blueprint Events

Select the component → Details → `Events` → click the green `+`.

| Event | Fires when | Params |
|---|---|---|
| `On Frame Generated` | Each solved animation frame | `Frame` (`FMetaHumanAudioToFaceFrame`) |
| `On Playback State Changed` | Playback state changes | `PlaybackState` |
| `On Playback Started` | Playback starts | — |
| `On Playback Paused` | Playback paused | — |
| `On Playback Resumed` | Playback resumed | — |
| `On Playback Finished` | Playback finished | — |
| `On Playback Error` | An error occurs | `ErrorMessage` |
| `On Playback Seeked` | A seek completes | `TimeSeconds` |
| `On Machine Learning Emotion Recognized` | ML model produces an emotion | `Emotion`, `Confidence` |

The `Frame` struct (`FMetaHumanAudioToFaceFrame`) exposes: `FrameIndex`, `TimeSeconds`, `bHasAnimation`, `Curves` (`Map<Name,Float>`), `HeadControlSwitch`, `HeadRollDegrees`, `HeadPitchDegrees`, `HeadYawDegrees`, `HeadTranslation`.

---

## Appendix B — Full Blueprint Function List

**Playback**: `StartFromWavFile`, `StartFromSoundWave`, `Stop`, `Restart`, `Pause`, `Resume`, `TogglePause`, `SeekToTime`, `ResetTargetCurves`
**Streaming**: `BeginAudioStream`, `FeedAudioStream`, `EndAudioStream`, `IsAudioStreaming`
**Query (Pure)**: `GetPlaybackState`, `GetCurrentFrame`, `GetElapsedTimeSeconds`, `GetCurrentTimeSeconds`, `GetProgress`, `GetRemainingTimeSeconds`, `GetSourceDurationSeconds`, `GetWarmupDurationSeconds`, `GetSolverWarmupCompensationSeconds`, `GetPlaybackRateValue`, `IsPaused`, `IsMuted`, `GetAudioVolumeMultiplierValue`, `GetLastError`, `GetLoadedWavFilePath`, `GetResolvedTargetComponentName`
**Setters**: `SetPlaybackRateValue`, `SetMuted`, `SetAudioVolumeMultiplierValue`
**Preset**: `ApplyRecommendedTuningPreset`, `ApplySelectedTuningPreset`
**Emotion**: `SetManualEmotion`, `EnableAutoEmotionDetection`, `GetCurrentEmotion`, `GetCurrentEmotionText`, `GetCurrentEmotionIntensity`, `EmotionToDisplayString` (static)
**Emotion ML**: `IsMachineLearningEmotionModelReady`, `GetLastMachineLearningEmotion` / `…Text` / `…Confidence` / `…Probabilities` / `…Error`
**Debug**: `GetCurrentSpeechActivity`, `GetCurrentExpressiveActivity`, `GetCurrentGazeNormalized`, `IsCurrentlyLookingAtCamera`
**Body Motion**: `ResolveBodyMotionSkeletalMeshComponent`, `GetCurrentBodyMotionRotationOffset`, `GetCurrentBodyMotionLocationOffset`, `ResetProceduralBodyMotion`
**Target**: `ResolveTargetSkeletalMeshComponent`
**Editor Preview**: `PreviewInEditor`, `PreviewSoundWaveInEditor`, `PreviewWavFileInEditor`, `PausePreviewInEditor`, `ResumePreviewInEditor`, `SeekPreviewInEditor`, `StopPreviewInEditor`

`UMetaHumanAudioToFaceBlueprintLibrary` (static helpers, apply a frame to any SkeletalMesh without the component):

- `Apply Frame To Skeletal Mesh(SkeletalMeshComponent, Frame)`
- `Clear Frame From Skeletal Mesh(SkeletalMeshComponent, Frame)`

---

## Appendix C — Complete Parameter Reference

> Every exposed property, grouped by Details category. "Adv" = under Advanced Display.

### C.1 Core

| Parameter | Default | Meaning |
|---|---|---|
| `Target Skeletal Mesh Component Reference` | — | Pick the MetaHuman **Face** SkeletalMeshComponent to drive. |
| `Target Skeletal Mesh Override` (Adv) | none | Direct pointer; takes priority over the reference above. |
| `Body Motion Skeletal Mesh Component Reference` (Adv) | — | Body/Torso component for procedural body micro-motion. |
| `Body Motion Skeletal Mesh Override` (Adv) | none | Direct pointer; takes priority. |
| `bAutoApplyCurvesToTarget` | `true` | Auto-write solved curves to the Face mesh. Off = generate frames/events only. |
| `PlaybackRate` | `1.0` | Global speed multiplier for audio + animation (min 0.01). |
| `LiveLinkSubjectNameOverride` (Adv) | none | Optional LiveLink subject name override. |
| `bAutoPlayAudio` | `true` | Also play the audio. **Disable when an external plugin (e.g. RealtimeVoice) plays the sound.** |
| `bResetFaceOnFinish` | `true` | Reset face to neutral after playback ends. |
| `AudioVolumeMultiplier` | `1.0` | Runtime playback volume multiplier (min 0). |
| `bMuted` | `false` | Mute audio only — does not affect lip/expression solving. |

### C.2 Preset

| Parameter | Default | Meaning |
|---|---|---|
| `SelectedTuningPreset` | `RealisticDialogue` | A recommended bundle of mouth/blink/gaze/sync values. Options: `Custom`, `RealisticDialogue`, `CinematicCloseUp`, `ExpressiveStylized`, `LiveStreamPresenter`. Apply via `ApplySelectedTuningPreset`. |

### C.3 Expression

| Parameter | Default | Range | Meaning |
|---|---|---|---|
| `FaceIntensity` | `1.0` | 0–2 | Overall facial expression intensity. |
| `MouthIntensity` | `1.08` | 0–2 | Extra intensity for mouth/lip curves. |
| `UpperFaceIntensity` | `0.95` | 0–2 | Upper-face (brows/eye area/emotion) intensity. |
| `EyeIntensity` | `1.0` | 0–2 | Eye-related intensity (blink, squint, gaze output). |
| `CurveSmoothing` | `0.18` | 0–0.95 | Global smoothing. Higher = steadier but slower to react. |
| `MouthSmoothingScale` | `0.35` | 0–2 | Mouth smoothing relative scale; <1 = snappier lips. |
| `UpperFaceSmoothingScale` | `1.25` | 0–2 | Upper-face smoothing scale; >1 = steadier brows. |
| `EyeSmoothingScale` | `1.1` | 0–2 | Eye smoothing relative scale. |
| `MouthOpenSmoothingScale` | `0.7` | 0–2 | Smoothing while the mouth is opening; smaller = snappier. |
| `MouthCloseSmoothingScale` | `1.15` | 0–2 | Smoothing while the mouth is closing; larger = softer. |
| `IdleFaceMicroMotionStrength` | `0.5` | 0–1 | Tiny idle brow/nose motion to avoid a waxwork look; auto-zeroed while talking. |

### C.4 Emotion

| Parameter | Default | Range | Meaning |
|---|---|---|---|
| `bEnableEmotionLayer` | `true` | — | Enable the emotion overlay layer (avoids core phoneme curves). |
| `bAutoDetectEmotionFromAudio` | `true` | — | Estimate emotion from audio energy/pauses/flux. Off = use `ManualEmotion`. |
| `ManualEmotion` | `Neutral` | enum | Emotion used when auto-detect is off or after `SetManualEmotion`. |
| `ManualEmotionIntensity` | `0.0` | 0–1 | Manual emotion overlay strength. |
| `AutoEmotionMaxIntensity` | `0.65` | 0–1 | Max strength for auto-detected emotion. |
| `EmotionLayerCurveScale` | `2.0` | 0–3 | Visibility multiplier when writing emotion to curves. 1.4–2.2 for final, up to 3.0 for debugging. |
| `bEmotionLayerWriteExpressionCurves` | `true` | — | Also write `CTRL_expressions_*` GUI/FDS curves (some Face AnimBPs need these). |
| `EmotionBlendSpeed` | `4.8` | 0.1–10 | Emotion enter/exit blend speed. |
| `bModulateEmotionBySpeech` | `true` | — | Slightly boost emotion when speaking, relax on pauses. |

### C.5 Emotion — Machine Learning (optional)

| Parameter | Default | Meaning |
|---|---|---|
| `bUseMachineLearningEmotionDetection` | `false` | Prefer the NNE/ONNX emotion model; falls back to rule-based if unset/failed. |
| `EmotionRecognitionModelData` | none | The `UNNEModelData` model asset. |
| `EmotionModelInputSampleCount` | `32000` | Fallback input sample count for dynamic-input models (16k × 2s). |
| `EmotionModelOutputClassCount` | `8` | Class count when NNE can't pre-resolve the output shape (smkrv FP32 = 8). |
| `bEmotionModelUseBatchDimensionForDynamicInput` | `true` | Dynamic input uses `[1, N]`; off = `[N]`. |
| `bEmotionModelOutputsLogits` | `true` | Softmax the output if it's logits; off if already probabilities. |
| `EmotionMLInferenceIntervalSeconds` | `0.5` | Inference interval (0.05–5); don't set too low. |
| `EmotionMLConfidenceThreshold` | `0.35` | Treat as Neutral below this top-probability (0–1). |
| `EmotionModelNeutralIndex` | `5` | Output index for Neutral (smkrv). |
| `EmotionModelHappyIndex` | `4` | Output index for Happy. |
| `EmotionModelAngryIndex` | `0` | Output index for Angry. |
| `EmotionModelSadIndex` | `6` | Output index for Sad. |
| `EmotionModelSurprisedIndex` | `7` | Output index for Surprised. |
| `EmotionModelNervousIndex` | `3` | Output index for Nervous (smkrv: map Fear=3; -1 disables). |
| `EmotionModelCalmToNeutralWeight` | `0.65` | Add Calm probability into Neutral (0–1). |
| `EmotionModelCalmIndex` | `1` | Optional Calm class index (smkrv=1; -1 disables). |
| `bLogEmotionLayerDebug` | `false` | Log which curves the emotion layer wrote and by how much. |
| `EmotionLayerDebugLogIntervalSeconds` | `0.5` | Debug log interval (only when the log toggle is on). |

### C.6 Blink

| Parameter | Default | Meaning |
|---|---|---|
| `bEnableProceduralBlink` | `true` | Enable procedural blinking. |
| `BlinkStrength` | `1.0` | Blink intensity (0–2). 0 = no blink. |
| `BlinkIntervalRangeSeconds` | `2.8–5.2` | Random interval between blinks. |
| `BlinkDurationRangeSeconds` (Adv) | `0.09–0.14` | Single close→open duration; smaller = faster. |
| `BlinkTalkingIntervalScale` (Adv) | `1.25` | Interval multiplier while talking (>1 = blink less). |
| `BlinkPauseIntervalScale` (Adv) | `0.78` | Interval multiplier on speech pauses (<1 = blink more). |
| `BlinkExpressiveIntervalScale` (Adv) | `1.2` | Interval multiplier on strong expressions. |
| `BlinkCloseCameraIntervalScale` (Adv) | `0.88` | Interval multiplier when the camera is close. |
| `BlinkSpeechActivityThreshold` (Adv) | `0.08` | Speech activity above this counts as "talking". |
| `BlinkExpressiveThreshold` (Adv) | `0.52` | Expression strength above this counts as "expressive". |
| `BlinkCloseCameraDistance` (Adv) | `160` cm | Below this distance counts as a close-up. |
| `bUseCameraDistanceForBlink` (Adv) | `true` | Adjust blink rhythm by reference-camera distance. |
| `BlinkAsymmetrySeconds` (Adv) | `0.035` | Max left/right eye blink offset for naturalness. |
| `BlinkDoubleBlinkChance` (Adv) | `0.12` | Chance to append a second blink (0–1). |

### C.7 Gaze

| Parameter | Default | Meaning |
|---|---|---|
| `bEnableProceduralGaze` | `true` | Enable procedural gaze movement. |
| `bEnableOccasionalLookAtCamera` | `true` | Allow occasional looks toward the reference camera. |
| `LookAtCameraChance` (Adv) | `0.20` | Base chance to look at the camera. |
| `LookAtCameraPauseChanceBoost` (Adv) | `0.18` | Extra chance after a sustained speech pause. |
| `LookAtCameraSpeakingChanceScale` (Adv) | `0.62` | Look-at-camera chance multiplier while talking. |
| `LookAtCameraExpressiveChanceScale` (Adv) | `0.75` | Multiplier during strong expressions. |
| `IdleGazeHoldRangeSeconds` (Adv) | `0.75–2.2` | How long an idle gaze target is held. |
| `CameraLookHoldRangeSeconds` (Adv) | `0.45–1.05` | How long a camera look is held. |
| `GazeIntensity` | `0.56` | Overall gaze offset intensity (0–1). |
| `GazeMaxYawDegrees` (Adv) | `9` | Max horizontal eye wander (1–30°). |
| `GazeMaxPitchDegrees` (Adv) | `5` | Max vertical eye wander (1–20°). |
| `GazeSmoothingSpeed` (Adv) | `7.5` | Speed of moving toward a new gaze target. |
| `IdleGazeRangeScale` (Adv) | `1.0` | Idle wander range multiplier. |
| `NearCameraGazeRangeScale` (Adv) | `0.65` | Range multiplier when the camera is near. |
| `GazeCloseCameraDistance` (Adv) | `180` cm | Below this distance counts as near. |
| `bUseCameraDistanceForGaze` (Adv) | `true` | Tighten gaze range by camera distance. |
| `GazeSpeechActivityThreshold` (Adv) | `0.08` | "Talking" threshold for gaze logic. |
| `GazePauseDurationForCameraBias` (Adv) | `0.4` s | Pause length before camera-look bias kicks in. |
| `GazeExpressiveThreshold` (Adv) | `0.52` | "Expressive" threshold for gaze logic. |
| `LookAtCameraCooldownRangeSeconds` (Adv) | `1.6–3.4` | Cooldown between camera looks. |
| `GazeSaccadeIntervalRangeSeconds` (Adv) | `0.7–1.8` | Interval between micro-saccades. |
| `GazeSaccadeStrength` (Adv) | `0.11` | Micro-saccade strength (0 = off). |
| `HeadFollowStrength` (Adv) | `0.26` | How much the head lightly follows the eyes. |
| `EyelidFollowGazeStrength` (Adv) | `0.5` | Eyelids follow vertical gaze (look down → lids lower). |
| `bUseEditorViewportCameraForGazePreview` (Adv) | `true` | Use the editor viewport camera for "look at camera" in preview. |

### C.8 Head Motion (advanced — may conflict with an existing Anim Class)

| Parameter | Default | Meaning |
|---|---|---|
| `bEnableProceduralHeadMotion` | `false` | Drive head rotation via LiveLink `HeadControlSwitch`. Keep OFF if your Anim Class already drives the head. |
| `HeadSpeechMotionStrength` | `1.0` | Speech-accent nod/sway strength (0–2). |
| `HeadIdleMotionStrength` | `0.5` | Slow idle drift strength (0–1). |
| `HeadMotionMaxPitchDegrees` | `6` | Max head pitch (0–20°). |
| `HeadMotionMaxYawDegrees` | `5` | Max head yaw (0–20°). |
| `HeadMotionMaxRollDegrees` | `4` | Max head roll (0–12°). |
| `HeadMotionSpringStiffness` | `8` | Spring stiffness (1–40). Higher = snappier. |
| `HeadMotionDampingRatio` | `0.8` | 1 = no overshoot, 0.8 = natural settle, <0.6 = bobblehead. |
| `HeadControlReleaseSeconds` | `0.6` | Seconds to hand head control back to the Anim Class on silence. |

### C.9 Body Motion (advanced)

| Parameter | Default | Meaning |
|---|---|---|
| `bEnableProceduralBodyMotion` | `false` | Procedural upper-body micro-motion (breathing/nod/pose/sway). Keep OFF if an Anim Class drives the body. |
| `BodyMotionStrength` | `1.0` | Overall body micro-motion strength (0–2). |
| `BodyBreathingStrength` | `0.55` | Breathing rise/fall strength. |
| `BodySpeechNodStrength` | `0.75` | Speech-rhythm nod strength. |
| `BodyEmotionPoseStrength` | `0.8` | Emotion-pose influence on the body. |
| `BodyGazeFollowStrength` | `0.35` | Body follows gaze direction. |
| `BodyIdleSwayStrength` | `0.45` | Idle sway strength. |
| `BodyMotionSmoothingSpeed` | `3.6` | Body motion smoothing speed (0.1–20). |
| `BodyMotionMaxPitchDegrees` | `2.2` | Max body pitch (0–8°). |
| `BodyMotionMaxYawDegrees` | `2.0` | Max body yaw (0–8°). |
| `BodyMotionMaxRollDegrees` | `1.4` | Max body roll (0–6°). |
| `BodyMotionMaxTranslationCm` | `1.4` | Max body translation (0–10 cm). |

### C.10 Sync, Streaming & Editor Preview

| Parameter | Default | Meaning |
|---|---|---|
| `bCompensateForSolverWarmup` | `false` | Pre-compensate solver warmup; off by default to guarantee A/V sync. |
| `StreamingPrebufferSeconds` | `0.20` | Audio to prebuffer before streaming starts (0–0.5). Higher = more stable, more latency. |
| `FinishFadeOutSeconds` | `0.4` | Fade from final talking expression to neutral at end-of-turn (0–2). |
| `StreamingIdleSilenceThresholdSeconds` | `0.05` | Gap before silence is fed so the face decays to neutral (0–2). 0 = off. |
| `PreviewSoundWave` | none | `USoundWave` asset used by `Preview In Editor` / `Preview Sound Wave In Editor`; takes priority over the WAV path below when set. |
| `PreviewWavFilePath` | — | WAV path used by `Preview In Editor` / `Preview Wav File In Editor` (the Auto button uses it only when `Preview Sound Wave` is unset). |
| `EditorPreviewSeekTimeSeconds` | `0.0` | Seek time used by `Seek Preview In Editor`. |

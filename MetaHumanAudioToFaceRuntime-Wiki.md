# MetaHumanAudioToFaceRuntime Wiki (English)

> GitHub Wiki draft (English)
>
> This document can be used directly as a GitHub Wiki home page or subpage content.

---

## 1. Overview

`MetaHumanAudioToFaceRuntime` is a UE 5.6 Win64 runtime plugin that converts WAV or streaming PCM audio into real-time MetaHuman facial animation.

Core capabilities:

- Drive lipsync and facial curves from WAV files
- Streaming audio driving (ideal for TTS/realtime dialog)
- Optional synchronized audio playback
- Procedural blink, gaze, head motion, and body micro-motion
- Emotion layer blending (rule-based / ML)
- Blueprint-callable controls and events

---

## 2. Requirements

- Unreal Engine `5.6`
- Target platform `Win64`
- Enabled plugins: `MetaHuman`, `MetaHumanCoreTech`, `LiveLink`, `NNE`, `NNERuntimeORT`
- A Face `SkeletalMeshComponent` on your MetaHuman character
- A Body/Torso `SkeletalMeshComponent` is recommended if body micro-motion is enabled

---

## 3. Blueprint Quick Start (WAV)

1. Add `MetaHumanAudioToFaceComponent` to your MetaHuman Actor.
2. Set `Target Skeletal Mesh Component` to the Face component (or leave empty to auto-resolve by component name containing `Face`).
3. (Optional) Set `Body Motion Skeletal Mesh Component` to Body/Torso.
4. Call `Start From Wav File(FilePath)` using an absolute path.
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

- `PreviewInEditor()` / `PausePreviewInEditor()` / `ResumePreviewInEditor()` / `SeekPreviewInEditor()` / `StopPreviewInEditor()`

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

---

## 9. Related Docs

- `Docs/USAGE.md` (basic usage)
- `Docs/StreamingGuide.md` (streaming details)

---

## 10. Suggested GitHub Wiki Page Split

This document can be split into:

- `Home` (condensed)
- `Blueprint Quick Start`
- `Streaming Integration`
- `Parameter Reference`
- `Troubleshooting`

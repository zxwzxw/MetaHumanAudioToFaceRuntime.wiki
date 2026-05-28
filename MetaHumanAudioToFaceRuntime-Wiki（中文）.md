# MetaHumanAudioToFaceRuntime Wiki（中文）

> GitHub Wiki 草稿（中文）
>
> 可直接作为 GitHub Wiki 首页或子页面内容。

---

## 1. 插件简介

`MetaHumanAudioToFaceRuntime` 是一个 UE 5.6 Win64 运行时插件，用于把 WAV 或流式 PCM 音频实时转换为 MetaHuman 面部动画。

核心能力：

- WAV 文件驱动口型与表情
- 流式音频驱动（适合 TTS/对话）
- 可选自动音频播放
- 程序化眨眼、视线、头动、身体微动
- 情绪层叠加（规则/ML）
- 蓝图可调用控制接口 + 事件

---

## 2. 依赖与前置条件

- Unreal Engine `5.6`
- 目标平台 `Win64`
- 启用插件：`MetaHuman`, `MetaHumanCoreTech`, `LiveLink`, `NNE`, `NNERuntimeORT`
- MetaHuman 角色中需有 Face `SkeletalMeshComponent`
- 若启用身体微动，建议提供 Body/Torso `SkeletalMeshComponent`

---

## 3. 蓝图快速开始（WAV）

1. 给 MetaHuman Actor 添加 `MetaHumanAudioToFaceComponent`。
2. 设置 `Target Skeletal Mesh Component` 为 Face 组件（或留空自动查找包含 `Face` 的组件）。
3. （可选）设置 `Body Motion Skeletal Mesh Component` 为 Body/Torso。
4. 调用 `Start From Wav File(FilePath)`（绝对路径）。
5. 用 `Pause` / `Resume` / `Seek To Time` / `Restart` / `Stop` 控制播放。

---

## 4. 蓝图流式接入（实时对话/TTS）

最小流程：

- `Begin Audio Stream(SampleRate, NumChannels, PrewarmSolver)`
- 持续调用 `Feed Audio Stream(Pcm16Bytes)`
- 结束时调用 `End Audio Stream()`

推荐值：

- `SampleRate = 24000`
- `NumChannels = 1`
- `PrewarmSolver = true`

说明：

- `Feed Audio Stream` 输入必须是 **16-bit little-endian PCM, interleaved**。
- 流式与 WAV 模式互斥；切换时组件内部会停止另一条路径。
- `End Audio Stream` 是“软结束”，剩余缓冲会继续播放并驱动表情直至自然结束。

---

## 5. 常用蓝图函数说明

### 播放控制

- `StartFromWavFile(FilePath)`: 加载并开始 WAV 驱动
- `Stop()`: 停止音频和面部驱动
- `Pause()` / `Resume()` / `TogglePause()`
- `SeekToTime(TimeSeconds)`: 跳转到指定时间
- `Restart()`: 从头播放

### 流式控制

- `BeginAudioStream(SampleRate, NumChannels, bPrewarmSolver)`
- `FeedAudioStream(Pcm16Bytes)`
- `EndAudioStream()`
- `IsAudioStreaming()`

### 查询

- `GetPlaybackState()`
- `GetCurrentTimeSeconds()` / `GetProgress()` / `GetRemainingTimeSeconds()`
- `GetCurrentFrame()`
- `GetLastError()`

### 情绪

- `SetManualEmotion(Emotion, Intensity)`
- `EnableAutoEmotionDetection(bEnable)`
- `GetCurrentEmotion()` / `GetCurrentEmotionIntensity()`

### 编辑器预览

- `PreviewInEditor()` / `PausePreviewInEditor()` / `ResumePreviewInEditor()` / `SeekPreviewInEditor()` / `StopPreviewInEditor()`

---

## 6. 必要参数含义（建议先调这些）

> 以下参数按“最常改 + 影响最大”优先。

### 6.1 基础驱动

- `bAutoApplyCurvesToTarget`
  - 是否自动把求解曲线写入目标 Face。

- `PlaybackRate`
  - 音频和表情整体速度倍率。

- `bAutoPlayAudio`
  - 是否由组件播放声音（仅口型可关闭）。

- `bResetFaceOnFinish`
  - 结束后是否回中性脸。

### 6.2 表情与平滑

- `FaceIntensity`: 整体脸部强度
- `MouthIntensity`: 嘴型强度
- `UpperFaceIntensity`: 上半脸强度
- `EyeIntensity`: 眼部强度
- `CurveSmoothing`: 总平滑，越大越稳但延迟更明显

### 6.3 流式关键

- `StreamingPrebufferSeconds`
  - 启动前预缓冲音频秒数；更稳但启动延迟增加。

- `FinishFadeOutSeconds`
  - 整段结束后过渡回中性的时长。

- `StreamingIdleSilenceThresholdSeconds`
  - 流中音频间隙超过该值时自动喂静音，防止卡嘴型。

### 6.4 情绪层

- `bEnableEmotionLayer`: 启用情绪层
- `bAutoDetectEmotionFromAudio`: 自动情绪识别
- `ManualEmotion` + `ManualEmotionIntensity`: 手动情绪与强度
- `AutoEmotionMaxIntensity`: 自动情绪叠加上限
- `EmotionBlendSpeed`: 情绪切换平滑速度

### 6.5 ML 情绪识别（可选）

- `bUseMachineLearningEmotionDetection`: 开启 ML 情绪识别
- `EmotionRecognitionModelData`: 指向 `UNNEModelData` 模型
- `EmotionMLInferenceIntervalSeconds`: 推理间隔（建议不要过低）
- `EmotionMLConfidenceThreshold`: 低于阈值时回归 Neutral

### 6.6 程序化眨眼

- `bEnableProceduralBlink`: 开关
- `BlinkStrength`: 强度
- `BlinkIntervalRangeSeconds`: 眨眼间隔范围
- `BlinkDurationRangeSeconds`: 单次眨眼时长范围

### 6.7 程序化视线

- `bEnableProceduralGaze`: 开关
- `GazeIntensity`: 视线偏移强度
- `GazeMaxYawDegrees`, `GazeMaxPitchDegrees`: 左右/上下最大角度
- `GazeSmoothingSpeed`: 眼神切换平滑速度
- `bEnableOccasionalLookAtCamera`: 是否偶尔看镜头

### 6.8 头动与身体微动（高级）

- `bEnableProceduralHeadMotion`: 程序化头部驱动（与已有 Anim Class 可能冲突）
- `HeadSpeechMotionStrength`: 语音重音头动强度
- `bEnableProceduralBodyMotion`: 程序化上半身微动开关
- `BodyMotionStrength`: 身体微动总强度

---

## 7. 推荐调参起点

对话场景（自然写实）：

- 保持 `SelectedTuningPreset = RealisticDialogue`
- `FaceIntensity = 1.0`
- `MouthIntensity = 1.05 ~ 1.15`
- `CurveSmoothing = 0.15 ~ 0.22`
- 流式建议：`StreamingPrebufferSeconds = 0.12 ~ 0.20`
- 流式建议：`StreamingIdleSilenceThresholdSeconds = 0.05`

---

## 8. 常见问题

- 嘴不动
  - 检查 `Target Skeletal Mesh Component` 是否指向 Face。

- 声音有但口型弱
  - 增大 `MouthIntensity`，降低 `CurveSmoothing`。

- 流式开头卡顿
  - 适当提高 `StreamingPrebufferSeconds`（如 0.20）。

- 句间表情冻结
  - 确认 `StreamingIdleSilenceThresholdSeconds > 0`。

- 情绪不明显
  - 开启 `bEnableEmotionLayer`，提高 `EmotionLayerCurveScale`，并检查 Face AnimBP 是否消费相应曲线。

---

## 9. 相关文档

- `Docs/USAGE.md`（基础使用）
- `Docs/StreamingGuide.md`（流式细节）

---

## 10. Wiki 页面拆分建议

可拆分为以下页面：

- `Home`（本页精简版）
- `Blueprint Quick Start`
- `Streaming Integration`
- `Parameter Reference`
- `Troubleshooting`

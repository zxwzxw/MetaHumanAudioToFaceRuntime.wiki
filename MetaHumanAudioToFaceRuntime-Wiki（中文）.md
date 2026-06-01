## 1. 插件简介

`MetaHumanAudioToFaceRuntime` 是一个 UE 5.6+ Win64 运行时插件，用于把 WAV 或流式 PCM 音频实时转换为 MetaHuman 面部动画。

核心能力：

- WAV 文件驱动口型与表情
- 流式音频驱动（适合 TTS/对话）
- 可选自动音频播放
- 程序化眨眼、视线、头动、身体微动
- 情绪层叠加（规则/ML）
- 蓝图可调用控制接口 + 事件

---

## 🆕 版本更新（1.1）

**音频资源直驱 + 编辑器预览增强**

- **直接用 `USoundWave` 资源驱动**：新增蓝图函数 `Start From Sound Wave(SoundWave)`，无需本地 WAV 文件路径，直接选项目里的音频资源即可驱动面部动画（同样支持自动播放、`Restart` 等）。
- **编辑器预览支持两种音频源，由你选用哪种**：Details 面板「Editor Preview」新增 `Preview Sound Wave` 资源槽，与原有 `Preview Wav File Path` 并存。三个按钮任选：
  - **Preview In Editor (Auto)**：有 Sound Wave 就用它，否则用 WAV 路径。
  - **Preview Sound Wave In Editor**：只用音频资源。
  - **Preview Wav File In Editor**：只用本地 WAV 路径。
  - 对应蓝图函数：`Preview In Editor` / `Preview Sound Wave In Editor` / `Preview Wav File In Editor`。
- **修复：编辑器里「有时不播表情」**：预览时插件会自动把关卡视口临时切到 Realtime，保证编辑器世界持续 Tick，面部不再因视口非实时而冻结（停止 / 删除组件时自动还原）。
- **修复：编辑器里「只能播一次」**：蓝图重编译或组件重建后，旧的 Face 组件会被改名为 `TRASH_*` / `REINST_*` 而失效；现在会自动检测并重新解析到新的 Face 组件，连续预览稳定可用。

> 升级提示：以上均为纯增量，原有 `Start From Wav File` / `Preview In Editor` 等接口与行为保持兼容。

---

## 2. 依赖与前置条件

- Unreal Engine `5.6+`
- 目标平台 `Win64`
- 启用插件：`MetaHuman`, `MetaHumanCoreTech`, `LiveLink`, `NNE`, `NNERuntimeORT`
- MetaHuman 角色中需有 Face `SkeletalMeshComponent`
- 若启用身体微动，建议提供 Body/Torso `SkeletalMeshComponent`

---

## 3. 蓝图快速开始（WAV）

1. 给 MetaHuman Actor 添加 `MetaHumanAudioToFaceComponent`。
2. 设置 `Target Skeletal Mesh Component` 为 Face 组件（或留空自动查找包含 `Face` 的组件）。
3. （可选）设置 `Body Motion Skeletal Mesh Component` 为 Body/Torso。
4. 调用 `Start From Wav File(FilePath)`（绝对路径）；或调用 `Start From Sound Wave(SoundWave)` 直接用项目内的音频资源驱动（无需文件路径）。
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
- `StartFromSoundWave(SoundWave)`: 直接用 `USoundWave` 资源驱动（无需文件路径）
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

- `PreviewInEditor()`（自动：优先 Sound Wave，否则 WAV 路径）
- `PreviewSoundWaveInEditor()`（只用 `Preview Sound Wave` 资源）/ `PreviewWavFileInEditor()`（只用 `Preview Wav File Path`）
- `PausePreviewInEditor()` / `ResumePreviewInEditor()` / `SeekPreviewInEditor()` / `StopPreviewInEditor()`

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

- 编辑器里有时不播表情（只有声音、脸不动）
  - 1.1 起已内置修复：预览时自动把视口切到 Realtime。若仍不动，确认是在编辑器（非 PIE）下点的 Preview 按钮，且目标指向 Face。

- 编辑器里只能播一次，改了属性 / 重编蓝图后第二次不动
  - 1.1 起已修复：组件重建后目标变 `TRASH_*` 失效会自动重新解析。旧版本可先点 `Stop Preview In Editor` 再重新预览。

- 想用项目里的音频资源而不是磁盘 WAV
  - 用 `Start From Sound Wave` 或在 Details 里设置 `Preview Sound Wave` 后点 `Preview Sound Wave In Editor`。

---

## 9. 相关文档


---

## 10. Wiki 页面拆分建议

可拆分为以下页面：

- `Home`（本页精简版）
- `Blueprint Quick Start`
- `Streaming Integration`
- `Parameter Reference`
- `Troubleshooting`

---

## 附录 A — 蓝图事件

选中组件 → Details → `Events` 区域 → 点绿色 `+`。

| 事件 | 触发时机 | 参数 |
|---|---|---|
| `On Frame Generated` | 每求解出一帧动画 | `Frame`（`FMetaHumanAudioToFaceFrame`） |
| `On Playback State Changed` | 播放状态变化 | `PlaybackState` |
| `On Playback Started` | 播放开始 | — |
| `On Playback Paused` | 播放暂停 | — |
| `On Playback Resumed` | 播放恢复 | — |
| `On Playback Finished` | 播放结束 | — |
| `On Playback Error` | 出错 | `ErrorMessage` |
| `On Playback Seeked` | 跳转完成 | `TimeSeconds` |
| `On Machine Learning Emotion Recognized` | ML 模型识别出情绪 | `Emotion`、`Confidence` |

`Frame` 结构体（`FMetaHumanAudioToFaceFrame`）字段：`FrameIndex`、`TimeSeconds`、`bHasAnimation`、`Curves`（`Map<Name,Float>`）、`HeadControlSwitch`、`HeadRollDegrees`、`HeadPitchDegrees`、`HeadYawDegrees`、`HeadTranslation`。

---

## 附录 B — 完整蓝图函数列表

**播放**：`StartFromWavFile`、`StartFromSoundWave`、`Stop`、`Restart`、`Pause`、`Resume`、`TogglePause`、`SeekToTime`、`ResetTargetCurves`
**流式**：`BeginAudioStream`、`FeedAudioStream`、`EndAudioStream`、`IsAudioStreaming`
**查询（Pure）**：`GetPlaybackState`、`GetCurrentFrame`、`GetElapsedTimeSeconds`、`GetCurrentTimeSeconds`、`GetProgress`、`GetRemainingTimeSeconds`、`GetSourceDurationSeconds`、`GetWarmupDurationSeconds`、`GetSolverWarmupCompensationSeconds`、`GetPlaybackRateValue`、`IsPaused`、`IsMuted`、`GetAudioVolumeMultiplierValue`、`GetLastError`、`GetLoadedWavFilePath`、`GetResolvedTargetComponentName`
**设置**：`SetPlaybackRateValue`、`SetMuted`、`SetAudioVolumeMultiplierValue`
**预设**：`ApplyRecommendedTuningPreset`、`ApplySelectedTuningPreset`
**情绪**：`SetManualEmotion`、`EnableAutoEmotionDetection`、`GetCurrentEmotion`、`GetCurrentEmotionText`、`GetCurrentEmotionIntensity`、`EmotionToDisplayString`（静态）
**情绪 ML**：`IsMachineLearningEmotionModelReady`、`GetLastMachineLearningEmotion` / `…Text` / `…Confidence` / `…Probabilities` / `…Error`
**调试**：`GetCurrentSpeechActivity`、`GetCurrentExpressiveActivity`、`GetCurrentGazeNormalized`、`IsCurrentlyLookingAtCamera`
**身体微动**：`ResolveBodyMotionSkeletalMeshComponent`、`GetCurrentBodyMotionRotationOffset`、`GetCurrentBodyMotionLocationOffset`、`ResetProceduralBodyMotion`
**目标**：`ResolveTargetSkeletalMeshComponent`
**编辑器预览**：`PreviewInEditor`、`PreviewSoundWaveInEditor`、`PreviewWavFileInEditor`、`PausePreviewInEditor`、`ResumePreviewInEditor`、`SeekPreviewInEditor`、`StopPreviewInEditor`

`UMetaHumanAudioToFaceBlueprintLibrary`（静态工具，不依赖组件即可把一帧写到任意 SkeletalMesh）：

- `Apply Frame To Skeletal Mesh(SkeletalMeshComponent, Frame)`
- `Clear Frame From Skeletal Mesh(SkeletalMeshComponent, Frame)`

---

## 附录 C — 完整参数说明

> 列出全部暴露属性，按 Details 分组。"Adv" 表示在 Advanced Display 下。

### C.1 核心

| 参数 | 默认值 | 含义 |
|---|---|---|
| `Target Skeletal Mesh Component Reference` | — | 选择要驱动的 MetaHuman **Face** SkeletalMeshComponent。 |
| `Target Skeletal Mesh Override`（Adv） | 空 | 直接指针；优先于上方引用。 |
| `Body Motion Skeletal Mesh Component Reference`（Adv） | — | 用于程序化身体微动的 Body/Torso 组件。 |
| `Body Motion Skeletal Mesh Override`（Adv） | 空 | 直接指针；优先生效。 |
| `bAutoApplyCurvesToTarget` | `true` | 自动把求解曲线写入 Face。关闭=只生成帧/事件。 |
| `PlaybackRate` | `1.0` | 音频+动画整体速度倍率（最小 0.01）。 |
| `LiveLinkSubjectNameOverride`（Adv） | 空 | 可选的 LiveLink Subject 名称覆盖。 |
| `bAutoPlayAudio` | `true` | 是否同时播放音频。**当外部插件（如 RealtimeVoice）负责放声时请关闭。** |
| `bResetFaceOnFinish` | `true` | 结束后是否回中性脸。 |
| `AudioVolumeMultiplier` | `1.0` | 运行时音量倍率（最小 0）。 |
| `bMuted` | `false` | 仅静音音频——不影响口型/表情求解。 |

### C.2 预设

| 参数 | 默认值 | 含义 |
|---|---|---|
| `SelectedTuningPreset` | `RealisticDialogue` | 一组推荐的口型/眨眼/视线/同步参数。可选：`Custom`、`RealisticDialogue`、`CinematicCloseUp`、`ExpressiveStylized`、`LiveStreamPresenter`。用 `ApplySelectedTuningPreset` 应用。 |

### C.3 表情

| 参数 | 默认值 | 范围 | 含义 |
|---|---|---|---|
| `FaceIntensity` | `1.0` | 0–2 | 整体面部表情强度。 |
| `MouthIntensity` | `1.08` | 0–2 | 嘴型曲线额外强度。 |
| `UpperFaceIntensity` | `0.95` | 0–2 | 上半脸（眉/眼周/情绪）强度。 |
| `EyeIntensity` | `1.0` | 0–2 | 眼部强度（眨眼、挤压、视线输出）。 |
| `CurveSmoothing` | `0.18` | 0–0.95 | 总平滑。越大越稳但反应越慢。 |
| `MouthSmoothingScale` | `0.35` | 0–2 | 嘴部平滑相对系数；<1 更跟手。 |
| `UpperFaceSmoothingScale` | `1.25` | 0–2 | 上半脸平滑系数；>1 眉毛更稳。 |
| `EyeSmoothingScale` | `1.1` | 0–2 | 眼部平滑相对系数。 |
| `MouthOpenSmoothingScale` | `0.7` | 0–2 | 张嘴时平滑；越小越跟手。 |
| `MouthCloseSmoothingScale` | `1.15` | 0–2 | 闭嘴时平滑；越大越柔。 |
| `IdleFaceMicroMotionStrength` | `0.5` | 0–1 | 静默时极轻微眉/鼻动，避免蜡像感；说话时自动归零。 |

### C.4 情绪

| 参数 | 默认值 | 范围 | 含义 |
|---|---|---|---|
| `bEnableEmotionLayer` | `true` | — | 启用情绪叠加层（尽量避开发音核心曲线）。 |
| `bAutoDetectEmotionFromAudio` | `true` | — | 根据音频能量/停顿/变化估算情绪。关闭=用 `ManualEmotion`。 |
| `ManualEmotion` | `Neutral` | 枚举 | 关闭自动识别或调用 `SetManualEmotion` 后使用的情绪。 |
| `ManualEmotionIntensity` | `0.0` | 0–1 | 手动情绪叠加强度。 |
| `AutoEmotionMaxIntensity` | `0.65` | 0–1 | 自动情绪叠加上限。 |
| `EmotionLayerCurveScale` | `2.0` | 0–3 | 写入曲线时的可见度倍率。正式 1.4–2.2，调试可到 3.0。 |
| `bEmotionLayerWriteExpressionCurves` | `true` | — | 同时写 `CTRL_expressions_*` GUI/FDS 曲线（部分 Face AnimBP 依赖）。 |
| `EmotionBlendSpeed` | `4.8` | 0.1–10 | 情绪进入/退出平滑速度。 |
| `bModulateEmotionBySpeech` | `true` | — | 说话时略增强情绪，停顿时放松。 |

### C.5 情绪 — 机器学习（可选）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `bUseMachineLearningEmotionDetection` | `false` | 优先用 NNE/ONNX 模型；未设置或失败时回退规则识别。 |
| `EmotionRecognitionModelData` | 空 | `UNNEModelData` 模型资产。 |
| `EmotionModelInputSampleCount` | `32000` | 动态输入模型的 fallback 采样数（16k×2s）。 |
| `EmotionModelOutputClassCount` | `8` | NNE 无法提前解析输出 shape 时的类别数（smkrv FP32=8）。 |
| `bEmotionModelUseBatchDimensionForDynamicInput` | `true` | 动态输入用 `[1, N]`；关闭=`[N]`。 |
| `bEmotionModelOutputsLogits` | `true` | 输出为 logits 则先 softmax；已是概率可关。 |
| `EmotionMLInferenceIntervalSeconds` | `0.5` | 推理间隔（0.05–5），不要过低。 |
| `EmotionMLConfidenceThreshold` | `0.35` | 最高概率低于此值视为 Neutral（0–1）。 |
| `EmotionModelNeutralIndex` | `5` | Neutral 输出 index（smkrv）。 |
| `EmotionModelHappyIndex` | `4` | Happy 输出 index。 |
| `EmotionModelAngryIndex` | `0` | Angry 输出 index。 |
| `EmotionModelSadIndex` | `6` | Sad 输出 index。 |
| `EmotionModelSurprisedIndex` | `7` | Surprised 输出 index。 |
| `EmotionModelNervousIndex` | `3` | Nervous 输出 index（smkrv 建议映射 Fear=3；-1 禁用）。 |
| `EmotionModelCalmToNeutralWeight` | `0.65` | 把 Calm 概率补充到 Neutral（0–1）。 |
| `EmotionModelCalmIndex` | `1` | 可选 Calm 类别 index（smkrv=1；-1 禁用）。 |
| `bLogEmotionLayerDebug` | `false` | 打印情绪层实际写入的曲线及强度。 |
| `EmotionLayerDebugLogIntervalSeconds` | `0.5` | 调试日志间隔（仅开启日志时生效）。 |

### C.6 眨眼

| 参数 | 默认值 | 含义 |
|---|---|---|
| `bEnableProceduralBlink` | `true` | 启用程序化眨眼。 |
| `BlinkStrength` | `1.0` | 眨眼强度（0–2）。0=不眨。 |
| `BlinkIntervalRangeSeconds` | `2.8–5.2` | 眨眼随机间隔。 |
| `BlinkDurationRangeSeconds`（Adv） | `0.09–0.14` | 单次闭→睁时长；越小越快。 |
| `BlinkTalkingIntervalScale`（Adv） | `1.25` | 说话时间隔倍率（>1 眨眼更少）。 |
| `BlinkPauseIntervalScale`（Adv） | `0.78` | 停顿时间隔倍率（<1 眨眼更多）。 |
| `BlinkExpressiveIntervalScale`（Adv） | `1.2` | 强表情时间隔倍率。 |
| `BlinkCloseCameraIntervalScale`（Adv） | `0.88` | 近景时间隔倍率。 |
| `BlinkSpeechActivityThreshold`（Adv） | `0.08` | 高于此值算"正在说话"。 |
| `BlinkExpressiveThreshold`（Adv） | `0.52` | 高于此值算"强表情"。 |
| `BlinkCloseCameraDistance`（Adv） | `160` cm | 低于此距离算近景。 |
| `bUseCameraDistanceForBlink`（Adv） | `true` | 按参考相机距离调整眨眼节奏。 |
| `BlinkAsymmetrySeconds`（Adv） | `0.035` | 左右眼起始最大偏移，增加自然感。 |
| `BlinkDoubleBlinkChance`（Adv） | `0.12` | 追加双眨概率（0–1）。 |

### C.7 视线

| 参数 | 默认值 | 含义 |
|---|---|---|
| `bEnableProceduralGaze` | `true` | 启用程序化视线。 |
| `bEnableOccasionalLookAtCamera` | `true` | 允许偶尔看向参考相机。 |
| `LookAtCameraChance`（Adv） | `0.20` | 看镜头的基础概率。 |
| `LookAtCameraPauseChanceBoost`（Adv） | `0.18` | 持续停顿后的额外概率。 |
| `LookAtCameraSpeakingChanceScale`（Adv） | `0.62` | 说话时看镜头概率倍率。 |
| `LookAtCameraExpressiveChanceScale`（Adv） | `0.75` | 强表情时概率倍率。 |
| `IdleGazeHoldRangeSeconds`（Adv） | `0.75–2.2` | 闲置视线目标保持时间。 |
| `CameraLookHoldRangeSeconds`（Adv） | `0.45–1.05` | 看镜头保持时间。 |
| `GazeIntensity` | `0.56` | 视线偏移整体强度（0–1）。 |
| `GazeMaxYawDegrees`（Adv） | `9` | 左右最大游移（1–30°）。 |
| `GazeMaxPitchDegrees`（Adv） | `5` | 上下最大游移（1–20°）。 |
| `GazeSmoothingSpeed`（Adv） | `7.5` | 移向新目标的速度。 |
| `IdleGazeRangeScale`（Adv） | `1.0` | 闲置游移范围倍率。 |
| `NearCameraGazeRangeScale`（Adv） | `0.65` | 近景时范围倍率。 |
| `GazeCloseCameraDistance`（Adv） | `180` cm | 低于此距离算近景。 |
| `bUseCameraDistanceForGaze`（Adv） | `true` | 按相机距离收敛视线范围。 |
| `GazeSpeechActivityThreshold`（Adv） | `0.08` | 视线逻辑的"说话"阈值。 |
| `GazePauseDurationForCameraBias`（Adv） | `0.4` s | 停顿多久后开始偏向看镜头。 |
| `GazeExpressiveThreshold`（Adv） | `0.52` | 视线逻辑的"强表情"阈值。 |
| `LookAtCameraCooldownRangeSeconds`（Adv） | `1.6–3.4` | 两次看镜头之间的冷却。 |
| `GazeSaccadeIntervalRangeSeconds`（Adv） | `0.7–1.8` | 眼球微跳间隔。 |
| `GazeSaccadeStrength`（Adv） | `0.11` | 微跳强度（0=关闭）。 |
| `HeadFollowStrength`（Adv） | `0.26` | 头部轻微跟随眼睛的强度。 |
| `EyelidFollowGazeStrength`（Adv） | `0.5` | 眼睑跟随垂直视线（往下看上睑下垂）。 |
| `bUseEditorViewportCameraForGazePreview`（Adv） | `true` | 预览时用编辑器视口相机判断"看镜头"。 |

### C.8 头部运动（高级——可能与已有 Anim Class 冲突）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `bEnableProceduralHeadMotion` | `false` | 通过 LiveLink `HeadControlSwitch` 驱动头部旋转。若 Anim Class 已驱动头部请保持关闭。 |
| `HeadSpeechMotionStrength` | `1.0` | 语音重音点头/侧摆强度（0–2）。 |
| `HeadIdleMotionStrength` | `0.5` | 缓慢怠速漂移强度（0–1）。 |
| `HeadMotionMaxPitchDegrees` | `6` | 头部最大俯仰（0–20°）。 |
| `HeadMotionMaxYawDegrees` | `5` | 头部最大偏航（0–20°）。 |
| `HeadMotionMaxRollDegrees` | `4` | 头部最大横滚（0–12°）。 |
| `HeadMotionSpringStiffness` | `8` | spring 刚度（1–40）。越大越快。 |
| `HeadMotionDampingRatio` | `0.8` | 1=无超调，0.8=自然回弹，<0.6=bobblehead。 |
| `HeadControlReleaseSeconds` | `0.6` | 静默时把头控权还给 Anim Class 的时间。 |

### C.9 身体微动（高级）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `bEnableProceduralBodyMotion` | `false` | 程序化上半身微动（呼吸/点头/姿态/摇摆）。若 Anim Class 已驱动身体请保持关闭。 |
| `BodyMotionStrength` | `1.0` | 身体微动总强度（0–2）。 |
| `BodyBreathingStrength` | `0.55` | 呼吸起伏强度。 |
| `BodySpeechNodStrength` | `0.75` | 语音节奏点头强度。 |
| `BodyEmotionPoseStrength` | `0.8` | 情绪姿态对身体的影响。 |
| `BodyGazeFollowStrength` | `0.35` | 身体跟随视线方向。 |
| `BodyIdleSwayStrength` | `0.45` | 闲置摇摆强度。 |
| `BodyMotionSmoothingSpeed` | `3.6` | 身体微动平滑速度（0.1–20）。 |
| `BodyMotionMaxPitchDegrees` | `2.2` | 身体最大俯仰（0–8°）。 |
| `BodyMotionMaxYawDegrees` | `2.0` | 身体最大偏航（0–8°）。 |
| `BodyMotionMaxRollDegrees` | `1.4` | 身体最大横滚（0–6°）。 |
| `BodyMotionMaxTranslationCm` | `1.4` | 身体最大位移（0–10 cm）。 |

### C.10 同步、流式与编辑器预览

| 参数 | 默认值 | 含义 |
|---|---|---|
| `bCompensateForSolverWarmup` | `false` | 预补偿 solver warmup；为保证音画同步默认关闭。 |
| `StreamingPrebufferSeconds` | `0.20` | 流式启动前预缓冲秒数（0–0.5）。越大越稳、延迟越大。 |
| `FinishFadeOutSeconds` | `0.4` | 整段结束后从说话表情过渡到中性的时长（0–2）。 |
| `StreamingIdleSilenceThresholdSeconds` | `0.05` | 音频间隙超过此值就喂静音，让脸放松到中性（0–2）。0=关闭。 |
| `PreviewSoundWave` | 空 | `Preview In Editor` / `Preview Sound Wave In Editor` 使用的 `USoundWave` 音频资源；已设置时优先于下方 WAV 路径。 |
| `PreviewWavFilePath` | — | `Preview In Editor` / `Preview Wav File In Editor` 使用的 WAV 路径（仅在未设置 `Preview Sound Wave` 时被自动按钮使用）。 |
| `EditorPreviewSeekTimeSeconds` | `0.0` | `Seek Preview In Editor` 使用的跳转时间。 |

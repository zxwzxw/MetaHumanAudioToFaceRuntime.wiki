# MetaHumanAudioToFaceRuntime Wiki（中文）

版本 **1.4** · 更新日期 **2026-09-14** · **UE 5.6 / 5.7 / 5.8 · Win64**

[English documentation](https://github.com/zxwzxw/MetaHumanAudioToFaceRuntime/wiki/MetaHumanAudioToFaceRuntime-Wiki)

## 1. 插件简介

MetaHumanAudioToFaceRuntime 把 WAV 文件、项目 Sound Wave 音频资源或流式 PCM 转换为运行时 MetaHuman 面部动画，提供蓝图控制、可选声音播放、表情强度和平滑、情绪叠加、眨眼、视线，以及可选头动和身体微动。

可以直接接收 TTS、实时对话服务提供的音频，不需要麦克风。插件本身不提供语音合成、语音识别或云端对话服务。

三个引擎包均为 1.4，但求解器和依赖不同。请安装匹配引擎的版本，不能混用 DLL 或模型资产。

## 2. 1.4 更新内容

### 三个引擎版本共有的改进

- 开口从当前显示的嘴型平滑进入新语音，改善首帧跳变和连续接话。前导静音允许上一句话的张嘴姿态逐步放松。
- 收尾时下颌、嘴唇、舌头和嘴角分别放松，保留向放松姿态运动的闭合速度，限制过冲和反弹。
- 小幅残留更快收敛。新增可选 `MouthRestCurves`，设置角色专用的放松嘴型。
- 修复预缓冲阶段口型提前推进、断流恢复时追赶跳帧、重复结束通知补重复拖尾，以及延迟结束跳过尾部等边界。
- 末尾已经求解过的断流静音计入 Tail Silence，减少重复补尾。
- Begin/Feed/End 蓝图接口保持兼容，AliyunRealtimeVoice、RealtimeVoice 可沿用已有接线。

### 本次 5.7／5.8 模型专项适配

- 新增 `SilenceMouthGraceSeconds`，默认 0.20 秒。持续静音超过宽限后，发音核心曲线平滑收敛；嘴角、dimple、stretch 表情保留模型／表情层输出。出现可听语音后解除限制。
- 5.7 保留 Solar 原生情绪和前瞻输入。实际宽限取设置值与 `SolverLookaheadFrames × 0.02 + 0.08` 秒中的较大值。
- 5.8 保留官方 StreamingADA V4，由引擎初始化模型上下文，不再额外喂入一秒预热静音。`GetWarmupDurationSeconds()` 返回 0，模型上下文仍为一秒。
- 5.8 开启程序眨眼时，由程序控制左右核心眨眼曲线；关闭时保留模型眨眼，避免重复叠加。
- 延迟 End 到达前若模型已处理断流静音，不再重放旧末尾不足一块的残片，最多涉及 20ms 尚未求解的旧音频；提前 End 时保留仍在排队的音频。

以上专项适配属于本次更新的 5.7／5.8 包，没有在本轮加入 5.6 包。

## 3. 安装与运行要求

1. 替换已安装插件前关闭编辑器，备份旧插件和蓝图参数。
2. 选择匹配 UE 5.6、5.7 或 5.8 的包，安装到 `<Project>/Plugins/MetaHumanAudioToFaceRuntime/`，同一项目只装一版。
3. 确认该文件夹内直接包含 `MetaHumanAudioToFaceRuntime.uplugin`，不要多套一层发布目录。
4. 启用插件及依赖，重启编辑器。源码包需使用对应引擎支持的 C++ 编译工具链。
5. 角色需要 Face Skeletal Mesh Component 和兼容的动画设置。身体微动需要 Body/Torso；部分新组装角色也通过 Body 接收 Live Link 再传到 Face。

| 引擎包 | 语音求解器 | 包内声明的依赖 |
|---|---|---|
| UE 5.6 | 对应引擎的 NNE 音频面部求解路径 | LiveLink、MetaHumanCoreTech、MetaHumanCharacter、NNERuntimeORT |
| UE 5.7 | Solar／直接 NNE 推理 | 与 5.6 相同 |
| UE 5.8 | 官方 StreamingADA／SpeechAnimationSolver V4 | 上述依赖加 StreamingADA |

声明的目标平台为 Win64。保留 NNE 等间接引擎依赖，不要从其他引擎版本复制 DLL 或模型。

旧 Quixel 角色与引擎内组装角色的 Live Link 接收位置可能不同，插件会解析对应路由。保留角色兼容的 Face／Body AnimBP，不要随意换成不接收面部数据的动画类。

## 4. 快速开始：WAV 与 Sound Wave

1. 在 MetaHuman Actor 上添加 `MetaHumanAudioToFaceComponent`。
2. 将 **Target Skeletal Mesh Component** 指向 Face。可以自动解析，但明确指定更方便排查多个组件的情况。
3. 保持 **Auto Apply Curves To Target** 开启。
4. 选择唯一的声音播放器：组件播放时开启 **Auto Play Audio**，其他系统播放时关闭。
5. 使用可访问的绝对路径调用 `Start From Wav File(FilePath)`；或用项目音频资源调用 `Start From Sound Wave(SoundWave)`。
6. 绑定 `OnPlaybackError`，启动失败时输出 `GetLastError()`。

文件驱动建议先使用普通 PCM WAV。开发电脑上的外部文件不会自动进入打包程序，需要自行部署。流式输入格式要求见下一节。

Sound Wave 提取包含 cooked 音频的运行时解码路径。流式资源解码失败时可尝试 **Loading Behavior → Force Inline**，或通过流式 API 提供 PCM。实际资源及编码格式应在自己的打包程序中验证。

## 5. 流式接入：TTS 与实时对话

沿用语音事件接线：

```text
OnTtsAudioStarted(SampleRate, NumChannels)
    → Begin Audio Stream(SampleRate, NumChannels, true)

OnTtsAudioChunk(Pcm16Bytes, ...)
    → Feed Audio Stream(Pcm16Bytes)

OnTtsAudioFinished
    → End Audio Stream()
```

输入要求：

- 有符号 16-bit、小端 PCM，多声道为交错排列。
- 采样率、声道数必须与 Begin 一致。24000Hz 单声道是常见示例，不代表每个服务都输出该格式。
- 只传 PCM 数据，不传 WAV 文件头或 MP3／Opus／AAC 压缩数据。
- 每块包含完整采样帧，字节数能被 `NumChannels × 2` 整除。
- 按顺序在游戏线程调用；后台回调需切回游戏线程。
- 插件内部转换为模型使用的 16kHz 单声道。

### 声音由谁播放

| 声音播放器 | 组件 Auto Play Audio | 缓冲行为 |
|---|---|---|
| AliyunRealtimeVoice 或 RealtimeVoice | 关闭 | 第一块 PCM 启动口型时钟，不额外等待组件预缓冲 |
| MetaHumanAudioToFaceComponent | 开启 | 组件预缓冲就绪后同时启动声音与口型 |

由组件播放时，关闭 Aliyun 的 **Play TTS Locally**；其他语音插件关闭对应本地播放选项，避免双重播放。

现有 PCM 事件不提供外部播放器的准确播放位置，因此外部同步采用估计时钟。特殊缓冲、跳转、变速需要按实际接入处理。修改本组件 `PlaybackRate` 不会改变外部语音播放器的速度。

### 结束与打断

`EndAudioStream()` 表示后续不再发送 PCM，是软结束：剩余语音和模型尾部继续处理。重复调用 End 会被忽略。

`OnPlaybackFinished` 在声音／模型尾部处理完成、最终视觉收尾开始时触发，不表示全部收尾曲线已经到达放松姿态。

立即打断调用 `Stop()`。语音插件打断时也可能发送 finished 事件，因此需要将明确的打断事件接到 Stop。正常连续接话直接 Begin 下一段即可，插件会替换旧流并保留当前显示嘴型用于开口过渡，无需额外 Stop。

## 6. 口型过渡与主要参数

下表使用代码属性名，编辑器通常显示带空格的名称。

| 属性 | 默认值 | 用途 |
|---|---|---|
| `StartFadeInSeconds` | 0.1 秒 | 开口过渡；0 关闭 |
| `FinishFadeOutSeconds` | 0.4 秒 | 最终收尾基准时长，按部位和残留幅度调整；0 立即执行最终重置 |
| `MouthRestCurves` | 空表 | 可选角色放松嘴型，空表使用零放松值 |
| `TailSilenceSeconds` | 1.0 秒 | 仅供求解器使用的尾部静音，不播放这段补充静音 |
| `StreamingPrebufferSeconds` | 0.20 秒 | 组件自己播放声音时的启动预缓冲 |
| `StreamingIdleSilenceThresholdSeconds` | 0.05 秒 | 已有音频耗尽且对应播放时间到达后开始补求解静音；0 关闭 |
| `bResetFaceOnFinish` | true | 启用最终重置／收尾；false 跳过最终重置 |
| `SilenceMouthGraceSeconds` | 0.20 秒 | 持续静音宽限，仅更新后的 5.7／5.8 有此属性，范围 0.08–0.50 秒 |

`MouthRestCurves` 只接受嘴部相关曲线，不会自动捕获 AnimBP 的待机表情，也不保证保留任意情绪层。使用角色实际支持的曲线；例如 `CTRL_expressions_jawOpen` 可设置轻微的放松下颌。

更新后的 5.7／5.8 静音发音收敛也作用于句间停顿和文件播放，独立于最终重置开关。`FinishFadeOutSeconds=0` 会关闭这项静音收敛，最终重置仍为立即执行。

先用默认值比较。缩短 Tail Silence 可能留下更多模型残留；一秒静音上下文不保证模型所有输出为零。静音检测基于 PCM 能量，不识别音素，极轻语音可能被判成静音。减少宽限前先检查轻声尾音和辅音。

## 7. 表情、情绪、视线与动作

| 分组 | 主要控制 | 调整建议 |
|---|---|---|
| 面部强度 | `FaceIntensity`、`MouthIntensity`、`UpperFaceIntensity`、`EyeIntensity` | 先调整嘴部，避免整体过度放大 |
| 平滑 | `CurveSmoothing`、`MouthSmoothingScale`、`MouthOpenSmoothingScale`、`MouthCloseSmoothingScale` | 过强平滑会削弱辅音，开口和闭口可以分别调整 |
| 情绪 | `bEnableEmotionLayer`、`bAutoDetectEmotionFromAudio`、`ManualEmotionIntensity`、`AutoEmotionMaxIntensity`、`EmotionBlendSpeed` | 先关闭情绪层比较纯口型，再增强表情 |
| 眨眼 | `bEnableProceduralBlink`、`BlinkStrength`、间隔与持续时间 | 更新后的 5.8 避免核心眨眼重复叠加 |
| 视线 | `bEnableProceduralGaze`、`GazeIntensity`、最大角度、平滑速度 | 根据镜头距离和角色眼部绑定调整 |
| 头动 | `bEnableProceduralHeadMotion`、语音／待机强度、最大角度 | 默认关闭，开启可能覆盖已有头部动画 |
| 身体微动 | `bEnableProceduralBodyMotion`、强度、呼吸／点头／摇摆 | 默认关闭，指定正确 Body/Torso 组件 |

手动情绪包括 Neutral、Happy、Angry、Sad、Surprised、Nervous。`SetManualEmotion` 会关闭自动检测，`EnableAutoEmotionDetection(true)` 可重新启用。

ML 情绪检测可选且默认关闭。配置兼容的 `EmotionRecognitionModelData`，并核对输入长度、输出类别索引、logits／概率模式、置信度阈值和推理间隔，不能假设任意 ONNX 模型都可直接使用。通过 `IsMachineLearningEmotionModelReady()` 及 ML 错误／调试查询确认状态。

5.7 除组件表情层外还有 Solar 原生情绪输入；5.8 当前求解封装传入 Neutral，外部情绪层单独工作。

预设包括 Custom、Realistic Dialogue、Cinematic Close-Up、Expressive Stylized、Live Stream Presenter。调用 `ApplyRecommendedTuningPreset` 或 `ApplySelectedTuningPreset` 应用；预设可能覆盖已有调参值。

## 8. 编辑器预览

在组件 Details 中设置 **Preview Sound Wave** 或 **Preview Wav File Path**。

- **Preview In Editor (Auto)** 优先 Sound Wave，其次 WAV。
- **Preview Sound Wave In Editor** 只使用音频资源。
- **Preview Wav File In Editor** 只使用文件路径。
- 还提供暂停、继续、跳转、重启、停止预览。

预览期间临时开启视口实时更新，停止或组件销毁后恢复。角色蓝图重新编译后若表情冻结，检查当前 Face 组件是否正确解析。

## 9. 蓝图函数与事件

| 操作 | 函数 |
|---|---|
| 启动 | `StartFromWavFile`、`StartFromSoundWave` |
| 播放控制 | `Pause`、`Resume`、`TogglePause`、`SeekToTime`、`Restart`、`Stop`、`ResetFace` |
| 流式控制 | `BeginAudioStream`、`FeedAudioStream`、`EndAudioStream`、`IsAudioStreaming` |
| 状态查询 | `GetPlaybackState`、`GetCurrentTimeSeconds`、`GetProgress`、`GetRemainingTimeSeconds`、`GetCurrentFrame`、`GetLastError` |
| 目标排查 | `ResolveTargetSkeletalMeshComponent`、`GetResolvedTargetComponentName` |
| 声音控制 | `SetMuted`、`SetAudioVolumeMultiplierValue`、`SetPlaybackRateValue` |
| 情绪控制 | `SetManualEmotion`、`EnableAutoEmotionDetection`、`GetCurrentEmotion`、`GetCurrentEmotionIntensity` |

播放状态：Stopped、Priming、Paused、Playing、Finished、Error。常规跳转／重播使用文件或资源播放流程；不要假设这些函数会操纵云端语音服务或外部声音队列。

事件：`OnFrameGenerated`、`OnPlaybackStateChanged`、`OnPlaybackStarted`、`OnPlaybackPaused`、`OnPlaybackResumed`、`OnPlaybackSeeked`、`OnPlaybackFinished`、`OnPlaybackError`、`OnMachineLearningEmotionRecognized`。

## 10. 打包与升级

保留匹配版本的 Config 及引擎依赖。保留包内模型 Cook 条目：旧路径 `/MetaHumanCoreTech/RealtimeAudio`，5.8 求解器路径 `/StreamingADA`，不要用其他引擎版本的 Config 覆盖。

引用的 Sound Wave／模型资源需要进入 Cook。外部 WAV 需部署到运行时可访问路径。在打包程序中检查音频解码、面部路由和模型加载。

1.4 保留现有流式蓝图接口。旧蓝图保存的参数仍保留，不会自动换成新默认值。源码发布包不附带生成的 Binaries／Intermediate，需要对应引擎编译；二进制包也必须匹配引擎。

## 11. 常见问题

| 问题 | 检查项目 |
|---|---|
| 有声音但脸不动 | 启动返回值、错误信息、Face 选择、Auto Apply、Live Link 接收与原 AnimBP |
| 脸动但无声音 | 播放归属、Auto Play Audio、静音／音量、上游播放设置 |
| 双重声音 | 只启用一个播放器 |
| 开始不同步 | PCM 格式、外部缓冲延迟、组件预缓冲、对应版本预热行为 |
| 结束卡嘴／再次张嘴 | End 通知、断流补静音、收尾／重置设置、更新后的 5.7／5.8 静音宽限 |
| 轻声辅音消失 | 平滑过强、嘴部强度过低、静音宽限及原音频实际响度 |
| 头部和动画冲突 | 关闭程序头动，或核对预期的头部接收路由 |
| 打包后 Sound Wave 失败 | Cook 包含情况、解码错误、尝试 Force Inline |
| 模型加载失败 | 匹配引擎包、依赖、原始引擎模型及 Cook 条目 |

## 12. 验证范围

更新后的 5.7／5.8 1.4 均通过 Editor、UnrealGame Development、Shipping 插件构建。每版通过三组口型过渡自动化测试和一组参数校验；本地 2.944 秒真实语音模型回放覆盖提前／延迟结束、关闭／开启附加表情，每版四种场景，测试静音宽限后未出现下颌重新张开，最终嘴部曲线到达放松值。

这些是数值和真实模型推理验证，不保证所有音色／角色表现一致、外部声音完全同步或完全达到真人视觉状态。本次适配没有执行角色视口对比、云端对话、完整 Cook、打包后运行，也没有重新构建 5.6。

## 13. 支持与反馈

请提供插件及引擎版本、角色来源、音频格式、由谁播放声音、蓝图设置、`GetLastError()` 和第一条相关错误日志。尽量附带可复现问题的短语音样本。

支持邮箱：**2472850602@qq.com**

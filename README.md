## Fork 同步记录 · 2026-12-23

- 更新前的包版本为 0.0.17，Fork 提交为 [`0b2193bd7f23d743e0e03a5184b4a8323f38ee46`](https://github.com/videokit-ai/videokit/commit/0b2193bd7f23d743e0e03a5184b4a8323f38ee46)。
- 本次保留的上游正式版本为 1.0.13，对应提交为 [`a273a22636e3781c23a635ac437bb6a53b1355f6`](https://github.com/videokit-ai/videokit/commit/a273a22636e3781c23a635ac437bb6a53b1355f6)。
- 当前代码基于上游 main 分支的 1.0.14，提交为 [`319f52978b7efea6de1998ef662c9d1e1a843c53`](https://github.com/videokit-ai/videokit/commit/319f52978b7efea6de1998ef662c9d1e1a843c53)。除本段记录外，文件与该提交一致。
- 旧版 0.0.17 保留在 [archive/v0.0.17](https://github.com/AboutUnity/videokit/tree/archive/v0.0.17)，包名为 `ai.natml.videokit`。
- 旧版 UPM 地址为 `https://github.com/AboutUnity/videokit.git#archive/v0.0.17`。
- 新版包名为 `ai.videokit.videokit`，UPM 地址为 `https://github.com/AboutUnity/videokit.git?path=/Packages/ai.videokit.videokit#main`。

----

# VideoKit

[![Better Stack Badge](https://uptime.betterstack.com/status-badges/v1/monitor/1o2on.svg)](https://uptime.betterstack.com/?utm_source=status_badge)

VideoKit is the only full feature user-generated content solution for Unity Engine. VideoKit allows:

- **Video recording**. Record MP4 videos, animated GIF images, WEBM videos, ProRes videos, waveform audio, JPEG image sequences, and more to come!

- **Camera streaming**. Stream the camera preview with fine-grained control over focus, exposure, zoom, and more.

- **Microphone streaming**. Stream microphone audio with control over the audio format and with echo cancellation.

- **Social Sharing**. Share images and videos with the native share sheet, and save to the camera roll.

- **Conversational Interfaces**. Build user interfaces with text-to-speech, speech-to-text, and more.

- **Cross-platform**. Build once, deploy on Android, iOS, macOS, WebGL, and Windows.

- **Source Available**. VideoKit is distributed with its C# source code available for inspection.

## Installing VideoKit
Add the following items to your Unity project's `Packages/manifest.json`:
```json
{
  "scopedRegistries": [
    {
      "name": "VideoKit",
      "url": "https://registry.npmjs.com",
      "scopes": ["ai.videokit"]
    },
    {
      "name": "Muna",
      "url": "https://registry.npmjs.com",
      "scopes": ["ai.muna"]
    }
  ],
  "dependencies": {
    "ai.videokit.videokit": "1.0.13",
  }
}
```

## Retrieving your Access Key
To use VideoKit, you will need to generate an access key. First, head over to [videokit.ai](https://videokit.ai) to create an account by logging in. Once you do, generate an access key:

![generating an access key](api-key.gif)

Then add the key to your Unity project in `Project Settings > VideoKit`:

![set the access key](https://www.videokit.ai/key.png)

> [!CAUTION]
> If your Unity project is open-source, make sure to add `ProjectSettings/VideoKit.asset` to your `.gitignore` file to keep your VideoKit access key private.

## Using VideoKit
Here are a few things you can do with VideoKit:

### Social Sharing
Share images, audio, and video files with the native share sheet with the `MediaAsset.Share` method:
```csharp
Texture2D image = ...
ImageAsset asset = await MediaAsset.FromTexture(image);
string receiverAppId = await asset.Share();
```

### Saving to the Camera Roll
Save images and videos to the camera roll with the `MediaAsset.SaveToCameraRoll` method:
```csharp
Texture2D image = ...
ImageAsset asset = await MediaAsset.FromTexture(image);
bool saved = await asset.SaveToCameraRoll();
```

### Picking from the Camera Roll
Pick images and videos from the camera roll with the `MediaAsset.FromCameraRoll<T>` method:
```csharp
// This will present the native gallery UI
var asset = await MediaAsset.FromCameraRoll<ImageAsset>() as ImageAsset;
Texture2D image = await asset.ToTexture();
// Do stuff with `image`...
```

### Camera Streaming
Stream the camera preview with the `VideoKitCameraManager` component:

![stream the camera preview](https://www.videokit.ai/camera.gif)

### Record Videos
Record MP4, HEVC, WEBM videos; animated GIF images; JPEG image sequences; and WAV audio files with the `VideoKitRecorder` component:

![recording a video](https://www.videokit.ai/video-recording.gif)

### Human Texture
Remove the background from the camera preview with the `VideoKitCameraManager` component:

![using the human texture](https://www.videokit.ai/human-texture.gif)

### Speech-to-Text
Caption audio with the `AudioAsset.Caption` method:
```csharp
AudioClip clip = ...;
var asset = await MediaAsset.FromAudioClip(clip);
var caption = await asset.Caption();
Debug.Log(caption);
```

### Text Commands
Convert a natural language prompt into a `struct` with the `TextAsset.To<T>` method. This enables features like text commands, and can be combined with audio captioning for voice control:
```csharp
using System.ComponentModel; // for `DescriptionAttribute`
using VideoKit.Assets;

struct Command { // Define this however you want

    [Description(@"The user's name")]
    public string name;

    [Description(@"The user's age")]
    public int age;
}

async void ParseCommand() {
    var prompt = "My name is Jake and I'm thirteen years old.";
    var asset = await MediaAsset.FromText(prompt);
    var command = await asset.To<Command>();
    // command = { "name": "Jake", "age": 13 }
}
```

___

## Requirements
- Unity 2022.3+

## Supported Platforms
- Android API Level 24+
- iOS 14+
- macOS 12+ (Apple Silicon and Intel)
- Windows 10+ (64-bit only)
- WebGL (requires Unity 6):
  - Chrome 91+
  - Firefox 90+
  - Safari 16.4+

## Resources
- Join the [VideoKit community on Discord](https://www.videokit.ai/community).
- See the [VideoKit documentation](https://www.videokit.ai).
- Check out [VideoKit on GitHub](https://github.com/videokit-ai).
- Contact us at [hi@videokit.ai](mailto:hi@videokit.ai).

Thank you very much!

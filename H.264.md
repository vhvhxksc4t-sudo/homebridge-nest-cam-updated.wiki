<!DOCTYPE html><head></head><p style="box-sizing: border-box; margin-top: 0px !important; margin-bottom: var(--base-size-16); caret-color: rgb(240, 246, 252); color: rgb(240, 246, 252); font-family: &quot;Mona Sans VF&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">In order to use the below FFmpeg encoders, you must specify your custom FFmpeg path in the<span class="Apple-converted-space"> </span><code style="box-sizing: border-box; font-family: var(--fontStack-monospace,ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace); font-size: 13.6px; tab-size: var(--tab-size-preference); white-space: break-spaces; background-color: var(--bgColor-neutral-muted,var(--color-neutral-muted)); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">pathToFfmpeg</code><span class="Apple-converted-space"> </span>config option, otherwise, the built-in<span class="Apple-converted-space"> </span><a href="https://github.com/homebridge/ffmpeg-for-homebridge#readme" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: var(--fgColor-accent,var(--color-accent-fg)); text-decoration: underline; text-underline-offset: 0.2rem;">ffmpeg-for-homebridge</a><span class="Apple-converted-space"> </span>will be used.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: var(--base-size-16); caret-color: rgb(240, 246, 252); color: rgb(240, 246, 252); font-family: &quot;Mona Sans VF&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">You can view the list of available FFmpeg h264 encoders via<span class="Apple-converted-space"> </span><code style="box-sizing: border-box; font-family: var(--fontStack-monospace,ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace); font-size: 13.6px; tab-size: var(--tab-size-preference); white-space: break-spaces; background-color: var(--bgColor-neutral-muted,var(--color-neutral-muted)); border-radius: 6px; margin: 0px; padding: 0.2em 0.4em;">ffmpeg -codecs | grep 264</code>.</p>
Encoder | OS | Use Case
-- | -- | --
h264_amf | Windows | Used to access AMD GPU
h264_nvenc | Windows and Linux | Used to access NVIDIA GPU
h264_omx | Raspbian | Used to access Raspberry Pi GPU
h264_qsv | Windows and Linux | Use Intel Quick Sync Video
h264_v4l2m2m | Linux | Use V4L2 API to access hardware
h264_vaapi | Linux | Use VAAPI to access hardware
h264_videotoolbox | Mac OS | Use Video Toolbox API to acces Mac hardware

In order to use the below FFmpeg encoders, you must specify your custom FFmpeg path in the pathToFfmpeg config option, otherwise, the built-in [ffmpeg-for-homebridge](https://github.com/homebridge/ffmpeg-for-homebridge#readme) will be used.

You can view the list of available FFmpeg h264 encoders via ffmpeg -codecs | grep 264.

Encoder	OS	Use Case
h264_amf	Windows	Used to access AMD GPU
h264_nvenc	Windows and Linux	Used to access [NVIDIA GPU](https://developer.nvidia.com/ffmpeg)
h264_omx	Raspbian	Used to access Raspberry Pi GPU
h264_qsv	Windows and Linux	Use [Intel Quick Sync Video](https://trac.ffmpeg.org/wiki/Hardware/QuickSync)
h264_v4l2m2m	Linux	Use [V4L2](https://en.wikipedia.org/wiki/Video4Linux) API to access hardware
h264_vaapi	Linux	Use [VAAPI](https://en.wikipedia.org/wiki/Video_Acceleration_API) to access hardware
h264_videotoolbox	Mac OS	Use [Video Toolbox](https://github.com/vhvhxksc4t-sudo/homebridge-nest-cam-updated/wiki/videotoolbox) API to acces Mac hardware
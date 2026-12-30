# 连接与隐私 · Connection and privacy

[返回首页](README.md) · [English overview](README.en.md)

[首次打开被拦截？](README.md#首次打开受阻怎么办) · [If macOS blocks the first launch](README.en.md#if-macos-blocks-the-first-launch)

## 语言 · Language

点击左上角的 EN 或“中”切换语言。按 ⌘3 打开设置，选择“跟随系统”恢复自动切换。中文系统显示简体中文，其他系统显示英文。

Click the globe to switch languages. Press ⌘3 and select System to follow macOS. Chinese uses Simplified Chinese. Other languages use English.

## 第一次连接

1. 确认 Mac 蓝牙与 Wi-Fi 已打开，相机有足够电量且没有被手机占用。若附近有同名相机，请先关闭其他相机。
2. 在预览页点“连接相机”，核对名称。机身提示配对时，检查设备后再确认。
3. 预览就绪后核对录制规格和电量。录制期间如果画面断开，请直接查看机身录像指示。
4. 完成后进入“设置”并点“断开连接”。切到相机热点时，Mac 可能暂时无法通过 Wi-Fi 上网。

### 常见问题

| 现象 | 建议 |
| --- | --- |
| 找不到相机 | 在系统设置的“隐私与安全性”里检查蓝牙、本地网络权限，断开手机连接后重试 |
| 选择的相机改过名称 | 断开后在“设置 → 我的相机”重新选择 |
| 预览和录像的帧率不同 | 顶部显示 Mac 预览刷新率，机内参数看右侧录像规格 |
| 拍照模式不能变焦 | 以机身当前允许的范围为准。若相机只报告 1×，该模式无法放大 |
| 下载遇到重名或中断 | 可核对同名文件、保留两份、重新下载或跳过。用原相机、存储介质和下载位置重试，软件会重新读取分段以核实内容 |

## 本机数据与权限

- 蓝牙用于发现相机、配对和唤醒热点。本地网络用于相机控制、监看和素材传输。定位权限用于识别无线网络名，软件不读取经纬度。
- 相机通过蓝牙提供热点凭据。应用不把热点密码写入自己的设置或日志。系统连接工具可能短时通过进程参数接收密码，macOS 也可能保存网络凭据。请在可信的个人电脑上使用。
- 设备选择、偏好、提词文稿、缩略图、素材目录缓存与日志保存在 Mac。下载默认位于“影片/ActionDesk”，可以更改保存位置。下载路径和核验记录只留在本机。不需要账号，应用不会自动上传素材或诊断信息。
- 如果版本提供赞赏入口，二维码随应用保存，付款由手机中的微信或支付宝处理。ActionDesk 不读取支付账号或支付结果。扫码时请核实收款方和金额。
- GitHub 的问题反馈是公开的。请只写必要的复现步骤和系统版本。不要上传原始日志、付款记录、设备名称、无线网络信息、序列号或私人影像。

## English

Turn on Bluetooth and Wi-Fi, disconnect the phone app, then select your camera. If two devices share a name, switch the other one off first. Disconnect from Settings when finished. After renaming your camera, select it again. Check recording status on the camera whenever a preview drops. Photo zoom depends on the range reported by the camera. Keep camera originals until local downloads have been verified.

Bluetooth pairs the device and wakes its hotspot. Local Network access carries commands, preview and media. Location permission can help identify the network name. ActionDesk does not read geographic coordinates. A macOS utility may receive hotspot credentials briefly as process arguments, and macOS may save the network. ActionDesk does not write the hotspot password to its settings or logs.

Preferences, scripts for the teleprompter, thumbnails, media indexes and diagnostic logs stay on this Mac. Downloads default to Movies/ActionDesk. Choose a folder and compare existing files, save a numbered copy, start fresh or skip. Retrying verifies the saved portion again. Transfer receipts remain on this Mac. The app does not automatically upload media or diagnostics. Optional tips are processed by the chosen payment app on your phone. ActionDesk receives no payment status.

GitHub issues are public. Share only redacted details, steps and software versions. Omit raw logs, network names, device identifiers, payment details and personal media.

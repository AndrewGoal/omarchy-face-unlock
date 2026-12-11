# Omarchy Face Unlock

为 [Omarchy](https://github.com/omacom/omarchy) 锁屏加入 **Howdy 人脸解锁**：锁屏后按一次空回车启动人脸识别，识别失败仍可输入密码，原有的密码与指纹流程不受影响。

![锁屏预览](docs/screenshot.png)

实现方式是把 Omarchy 自带的 `omarchy.lock` Quickshell 插件克隆到用户目录，在锁屏自己的认证流程里新增一个独立的 PAM 服务：

```
锁屏 LockView ──空回车──> Service.qml startFaceUnlock()
                              │
                              └─ PamContext(config: "omarchy-lock-face")
                                     └─ pam_howdy.so
```

## 特性

- 空回车才触发扫描，锁屏时摄像头不会常开
- 独立的 `/etc/pam.d/omarchy-lock-face`，不改动密码 / 指纹 / sudo 的 PAM 栈
- PAM 文件不存在时自动禁用，不会把锁屏弄坏（`facePamConfigured`）
- 识别失败提示 `Face not recognized; enter password`，直接回退密码

## 依赖

- Omarchy 4.6.0（Quickshell 锁屏）
- `howdy-git`、`python-dlib`（以及 howdy 的 dlib 模型数据）
- 一个可用摄像头（默认 `/dev/video0`）

## 安装

```bash
# 1. 克隆到任意目录
git clone https://github.com/AndrewGoal/omarchy-face-unlock.git ~/Work/omarchy-face-unlock

# 2. 复制插件文件到 Omarchy 用户插件目录
mkdir -p ~/.config/omarchy/plugins/andy.lock
cp ~/Work/omarchy-face-unlock/{Service.qml,LockView.qml,FingerprintModel.js,manifest.json,poster.sh} \
   ~/.config/omarchy/plugins/andy.lock/

# 3. 安装 PAM 服务
sudo install -m 644 ~/Work/omarchy-face-unlock/pam/omarchy-lock-face /etc/pam.d/omarchy-lock-face

# 4. 训练人脸模型（首次）
sudo howdy add
```

在 `~/.config/omarchy/shell.json` 里启用插件并停用自带的 `omarchy.lock`：

```json
"disabledPlugins": ["omarchy.lock"],
"plugins": [
  { "id": "andy.lock" }
]
```

然后 `omarchy refresh shell`。

## 使用

锁定屏幕后，**密码框留空直接按 Enter**，会启动 Howdy 扫描；识别成功立即解锁，失败或超时后照常输入密码。

## 成功率低时

没有 IR 的普通 RGB 摄像头非常依赖光线，默认参数下成功率可能很低。可以这样调：

1. `/etc/howdy/config.ini` 里放宽参数：
   - `timeout = 4` → `8`
   - `max_height = 320` → `480`
   - `certainty = 3.5` → `4.0 ~ 4.5`（数值越大越宽松，安全性相应下降）
2. 多录几个样本（不同距离、角度、开/关灯、戴/不戴眼镜）：
   ```bash
   sudo howdy add
   ```
3. 先诊断再调参，打开：
   ```ini
   [snapshots]
   save_failed = true
   [debug]
   end_report = true
   ```
   失败后查看 `/var/log/howdy/snapshots/` 的抓帧和 `Best certainty value`，判断是「没检测到脸」还是「检测到但距离超阈值」。

> 安全提醒：Howdy + RGB 摄像头可以被照片或屏幕回放欺骗，不适合高安全场景。放宽 `certainty` 会进一步降低安全性。

## 限制

- **只覆盖锁屏解锁**。当前 Omarchy 使用 greetd，且 `/etc/greetd/config.toml` 中 `[initial_session]` 为自动登录，开机不会经过人脸认证；旧版 SDDM 的 PAM 改动已被系统更新覆盖。
- 基于 Omarchy 4.6.0 当前的 `omarchy.lock`（2025-12-05）应用人脸改动，保留上游的壁纸缓存、抖动动画、session lock 状态发布等修复；只在 `Service.qml` / `LockView.qml` 中增加了人脸相关代码。
- 仅在 Omarchy 4.6.0 + Quickshell 环境验证。上游若大改锁屏，本仓库需要重新移植。

## License

MIT。基础锁屏插件来自 Omarchy，版权归 David Heinemeier Hansson；人脸接入部分版权归 Andy Teller。见 [LICENSE](LICENSE)。

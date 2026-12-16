# 噗噗 · 安卓安装与更新

噗噗是以四餐手账为中心的个人饮食和运动助手。这里提供发行说明、已签名的 APK 和用于检查版本的元数据。

## 新用户从这里开始

1. 在「今天」点早餐、午餐、晚餐或加餐旁的加号，拍照选图或写一句话。核对份量后点对勾。
   一次补记几餐时，按餐次写在同一条消息里。例如「昨天晚餐半碗米饭，今天早上两个鸡蛋」。可以分别核对，也可以一起确认。
2. 去「我的」设目标和忌口。想知道是否要加餐，直接问底栏中间的噗噗。
3. 到「厨房」把食材、饮品或零食放进库存。用「智能推荐」搭配，吃了再确认。
4. 「我的 → 新手指南」能重看教学。「内测反馈」可以整理问题并复制给邀请人。请先移除私人信息和密钥。

## 安装与升级

[查看 Gitee 上的 ARM64 版](https://gitee.com/Alime17/pupu-updates/releases) · [查看 GitHub 上的通用版与 ARM64 版](https://github.com/q825818504/pupu-updates/releases/latest)

请只分享官方安装包。个人备份包含健康数据、日记和对话，应妥善保管。在线功能使用接收者在本机配置的模型，估算的能量和份量仅供记录参考。

- 首次安装或从 1.8.0 及以前版本升级时，下载适配手机的 APK，按系统提示完成安装。要保留历史数据，请保留原应用并使用相同签名的版本。
- 后续版本可由应用自动检查。自动安装受 Android 版本、安装来源权限和手机厂商策略影响，系统要求用户确认时仍需按提示操作。
- 请核对应用 ID `cn.pupu.assistant`。签名证书的 SHA-256 为 `a0d8515b180e135fd8c8f0bb0b7a8f967228acb2271eddd9a6bd8fbf5b745a01`。
- APK 只通过发行版分发。此仓库不接收日记、模型凭据、健康记录或照片。

## v2.0.2

拍照时 AI 没有认出食物，有本机候选就能点选再估算。为 120 种本机食物配上不同的手绘图。加水和撤销时只更新水杯与进度，保留餐食、贴纸和滚动位置。

支持 Android 8.0 及以上系统。保留现有应用，直接升级以保留记录。

- ARM64 安卓手机 · [Gitee 下载](https://gitee.com/Alime17/pupu-updates/releases/download/v2.0.2/pupu-2.0.2-arm64.apk) · [GitHub 下载](https://github.com/q825818504/pupu-updates/releases/download/v2.0.2/pupu-2.0.2-arm64.apk)  
  SHA-256 `927838ac66ab797c2f50dcb0fe88a3785a2aa4cd9edd077d412130871230a7d5`

- 通用包 · [GitHub 下载](https://github.com/q825818504/pupu-updates/releases/download/v2.0.2/pupu-2.0.2.apk)  
  SHA-256 `fea87b394657f8963fd0f5d6a5fc54caa7f2ed87da077d2034bd16ea816c2794`

签名证书 SHA-256 `a0d8515b180e135fd8c8f0bb0b7a8f967228acb2271eddd9a6bd8fbf5b745a01`

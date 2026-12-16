# 小米 15 Ultra 上的 HakiOS 20G81

这是在小米 15 Ultra（`xuanyuan`，Snapdragon 8 Elite / SM8750）上运行 iOS 16.6.1（`20G81`）用户态的移植记录。内核基于 HakiOS 的 XNU 8796.121.2，真机测试通过 `fastboot boot` 临时启动。下列实验未刷写启动分区，Wi‑Fi 对照轮次导出日志后确认设备回到原厂 Android。

## 真机进度 · 2026-12-16

**后置主摄已能拍照并查看成片。** 前摄首次完成 OFE → IPE 硬件直连，输出一帧 896 × 504 NV12。遮光时画面亮度仍接近全白，曝光与色调待查。

下表汇总不同实验镜像的实测结果。各项功能尚未在同一镜像中完成联合验收。详见[分项实测记录与已知限制](docs/progress-2026-12-16.md)。

| 功能 | 已观察到的结果 |
| --- | --- |
| 启动与交互 | 进入 SpringBoard，触控、音量键、电源键锁屏与唤醒、振动均有真机记录。 |
| 图形与显示 | Adreno 830 独立 Metal 后端已用于桌面合成。原厂 GPU 档位下复测「设置」冷启动、上滑返回和多任务。面板支持 120 Hz，实际帧率随负载变化。 |
| 存储 | 已验证 UFS 读取，以及保存和恢复用户数据快照。临时启动仍可能保留应用及数据。 |
| [Wi‑Fi](docs/wifi-bringup.md) | 2.4 GHz 扫描、WPA2 关联、DHCP 租约和 Safari 打开苹果官网均有记录。 |
| [蓝牙](docs/bluetooth-bringup.md) | 发现设备、首次配对、配件重新上电后重连，以及恢复快照后手动重连。 |
| 音频与蜂窝 | 外放、语音备忘录输入、来电双向语音和静音切换已验证。普通短信能发出，收到的短信仍未在「信息」中显示。 |
| 应用安装 | Mac 通过 USB 传入 IPA，手机端确认安装并打开示例应用，更换测试包无需重建镜像。 |
| 系统界面 | 灵动岛可显示充电状态。Scene 可调整状态栏位置、切换性能档位、查看温度和频率。 |
| 相机 | LYT900 主摄 1× 拍照和成片查看已验证。前摄处于硬件单帧验证阶段。 |

## 从源码构建

公开构建说明覆盖早期启动和驱动接入。复现上表中的全部实验还需要后续的驱动与用户态改动。

[内核构建](docs/build.md) 提供固定的上游版本、arm64 Wi‑Fi 驱动和内核补丁。[15U 临时启动镜像](docs/boot.md) 提供原厂 DTB 重建、EFI、单核 RAM 镜像打包和 20G81 用户态卷配方，并记录图形版还需要的 UFS 接入。

## 项目参考

- 内核和用户态移植基于 HakiOS。实验记录中的归档提交为 `63fc2b4633bac3af8e57dadab9f5a8d4cb940438`。[HakiOS 上游仓库](https://github.com/oosexgang/hakios-xnu-kernel)
- 同机型 XNU 12377 移植提供板级启动和 Peach Wi‑Fi 初始化参考。[HakiOS 15 Ultra 移植](https://github.com/hchyhchyxh/hakios-arm64e-xuanwu)
- XNU 上的 ath12k 移植参考 UniXNU，原厂主机驱动对照使用 MiCode 的设备分支。[UniXNU Ath12kWifi](https://github.com/UniXNU/Ath12kWifi) · [MiCode xuanyuan WLAN 源码](https://github.com/MiCode/vendor_qcom_opensource_wlan/tree/xuanyuan-v-oss)

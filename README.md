# RS6x_7x mmWave SDK

![SDK](https://img.shields.io/github/v/release/possumic/RS6x_7x_mmWave_sdk?style=flat-square\&label=SDK)

![platform](https://img.shields.io/badge/platform-RS6x%20%7C%20RS7x-lightgrey?style=flat-square)

![docs](https://img.shields.io/badge/docs-English%20%7C%20%E4%B8%AD%E6%96%87-orange?style=flat-square)

<a id="english"></a>

> Language: **English** · [中文](#中文)

Official Possumic mmWave radar SDK for RS6x / RS7x SoCs — documentation, host tools, firmware images and a clean, versioned release workflow.

| Get started                                                                                                    | Resources                                                                                                                                               |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Latest release](#latest-release)** · **[Get started](#get-started)** · **[AI Possumate](#ai-possumate-en)** | [Release Notes](#release-notes-en) · [SDK layout](#sdk-layout-en) · [Partner resources](#partner-resources-en) · [CDK environment](#cdk-environment-en) |

---

## <a id="latest-release"></a>Latest release

| Item         | Value                                                                                                                                    |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| SDK version  | **V2.1.3**                                                                                                                               |
| Internal ID  | `V2.1.3_R0.0_M0.0.0.0`                                                                                                                   |
| Released     | 2026-11-26                                                                                                                               |
| Full package | [`RS6x_7x_mmWave_sdk_V2.1.3.zip`](https://github.com/possumic/RS6x_7x_mmWave_sdk/releases/latest/download/RS6x_7x_mmWave_sdk_V2.1.3.zip) |
| SHA-256      | `acc38a7f3a1d020565766fe50094763db1f9421401010ebcf7f8004150b8720e`                                                                       |

> The full archive is distributed as a GitHub Release asset (embedded Python, desktop tools and firmware images). Git clones stay small, published tags are immutable, and older Releases are kept.

## <a id="get-started"></a>Get started

1. Install **CDK V2.24.11** (see [CDK environment](#cdk-environment-en)) and download the latest release archive.
2. Extract to a path with **no Chinese characters or spaces**, e.g. `D:\Possumic\RS6x_7x_mmWave_sdk_V2.1.3` (use 7-Zip if Chinese names appear garbled).
3. Read the evaluation quick start PDF in `Software_Kit/01_Document/EN`; install the USB serial driver under `Software_Kit/03_Tool/USB Serial Driver`.
4. Configure with `RadarDebugTool`, view point clouds with `RadarAnalysisTool`, then start from `Software_Kit/02_SDK/psdf_sdk/project` and flash with `BurnTool` + `DownloadLib`.
5. Host integration examples (ESP32-S3 / Linux C / Python) are in `Software_Kit/03_Tool/HostSample`.

## <a id="ai-possumate-en"></a>AI Possumate

[AI Possumate](Software_Kit/02_SDK/psdf_sdk/ai_possumate/README_EN.md) is an automation toolkit for building, flashing and debugging Possumic SDK projects with an AI agent. It ships inside the SDK archive; download the archive from [Releases](https://github.com/possumic/RS6x_7x_mmWave_sdk/releases/latest).

- [English guide](Software_Kit/02_SDK/psdf_sdk/ai_possumate/README_EN.md) · [Chinese guide](Software_Kit/02_SDK/psdf_sdk/ai_possumate/README_CN.md) · [Tool release notes](Software_Kit/02_SDK/psdf_sdk/ai_possumate/ReleaseNote_EN.md)

## <a id="release-notes-en"></a>Release Notes

V2.1.3 adds the AI Possumate toolkit, CAN / GPADC drivers, OTA, IO-Wake-up, HIF extended header and an ObstacleAvoidance sample for RS624x / RS7241; startup calibration is now under 100 ms.

Full changes, tool updates and known issues: [Release\_Notes.md](Release_Notes.md#english). NDA-restricted names mentioned in the change log only describe version changes.

## <a id="sdk-layout-en"></a>SDK layout

```text
RS6x_7x_mmWave_sdk_V2.1.3/
├── Hardware_Kit/01_Document/{CN,EN}/     # Datasheets, hardware & PCB guides
├── Software_Kit/
│   ├── 01_Document/{CN,EN}/              # Quick start, SDK / HIF / tool manuals
│   ├── 02_SDK/psdf_sdk/                  # Source, projects, platform, ai_possumate
│   ├── 03_Tool/                          # Debug, analysis, flashing, drivers, host samples
│   └── 04_Image/                         # Pre-built firmware images
├── Readme.md
└── Release_Notes.md
```

Start from `psdf_sdk/project/`; pre-built images follow `<application>_<module>_<version_id>.img` (e.g. `ObstacleAvoidance_mrs6241_p2840_hs.img`). Some Chinese file names use GBK encoding — re-extract with 7-Zip if garbled.

## <a id="partner-resources-en"></a>Partner resources

Production test guides and production test tools are **NDA-restricted** and not distributed publicly. Radome design guides and mechanical clearance models are now included in the public SDK.

| Restricted file (real name)                                                              | Public placeholder                                                                                       |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `Hardware_Kit/01_Document/CN/RS6xxx_量产测试_指导手册_V2.8.pdf`                                  | [Placeholder](Hardware_Kit/01_Document/CN/RS6xxx_量产测试_指导手册_V2.8.pdf.md)                                  |
| `Hardware_Kit/01_Document/EN/RS6xxx_Production_Testing_Guide_V2.8_20260924.pdf`          | [Placeholder](Hardware_Kit/01_Document/EN/RS6xxx_Production_Testing_Guide_V2.8_20260924.pdf.md)          |
| `Software_Kit/03_Tool/ProductTestingAnalysisTool/FactoryTestdemo_v1.0.7z`                | [Placeholder](Software_Kit/03_Tool/ProductTestingAnalysisTool/FactoryTestdemo_v1.0.7z.md)                |
| `Software_Kit/03_Tool/ProductTestingAnalysisTool/ProductTestingAnalysisTool_V1.0.1.2.7z` | [Placeholder](Software_Kit/03_Tool/ProductTestingAnalysisTool/ProductTestingAnalysisTool_V1.0.1.2.7z.md) |

NDA partners may request access via **<sales@possumic.com>** or <https://www.possumic.com/en/contact#ct15> (include company, target chip/module, project background and NDA status). Do not post NDAs, contracts or private resources in public Issues, PRs or third-party services.

## <a id="cdk-environment-en"></a>CDK environment

Projects under `psdf_sdk/project` require **C-Sky Development Kit (CDK) V2.24.11** (Windows, ~1.58 GB, `cdk-windows-V2.24.11-20250612-1933.zip`), a third-party IDE provided by C-Sky — not bundled with the SDK or tracked in Git.

- Download: <https://www.possumic.com/en/download> (direct link / offline copy: <sales@possumic.com>).
- Install: extract to a path with no Chinese characters or spaces, run `setup.exe`, then open a `.cdkproj` in CDK. If security software flags `gpg.exe` / `7za.exe` / `md5deep.exe`, they are part of the official installer.

## Support

- Bugs and documentation fixes: [GitHub Issues](https://github.com/possumic/RS6x_7x_mmWave_sdk/issues) (include SDK version, chip/module, tool version, OS and logs) or Pull Requests.
- Community: be respectful, discuss technical issues on facts, and do not disclose private information; maintainers may remove non-compliant contributions.
- Product info: [possumic.com](https://www.possumic.com/en/product).

---

## 中文

![SDK](https://img.shields.io/github/v/release/possumic/RS6x_7x_mmWave_sdk?style=flat-square\&label=SDK)

![platform](https://img.shields.io/badge/platform-RS6x%20%7C%20RS7x-lightgrey?style=flat-square)

![docs](https://img.shields.io/badge/docs-%E4%B8%AD%E6%96%87%20%7C%20English-orange?style=flat-square)

> Language: [English](#english) · **中文**

正和微芯（Possumic）官方毫米波雷达 SDK：面向 RS6x / RS7x 系列芯片，提供文档、上位机工具、固件镜像和清晰的发版流程。

| 快速开始                                                                                                | 参考资源                                                                                                                  |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **[当前版本](#zh-latest-release)** · **[快速上手](#zh-get-started)** · **[AI Possumate](#ai-possumate-cn)** | [版本说明](#zh-release-notes) · [包结构](#zh-sdk-layout) · [商务会员文件](#zh-partner-resources) · [CDK 开发环境](#zh-cdk-environment) |

### <a id="zh-latest-release"></a>当前版本

| 项目      | 内容                                                                                                                                       |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| SDK 版本  | **V2.1.3**                                                                                                                               |
| 内部版本标识  | `V2.1.3_R0.0_M0.0.0.0`                                                                                                                   |
| 发布日期    | 2026-11-26                                                                                                                               |
| 完整发布包   | [`RS6x_7x_mmWave_sdk_V2.1.3.zip`](https://github.com/possumic/RS6x_7x_mmWave_sdk/releases/latest/download/RS6x_7x_mmWave_sdk_V2.1.3.zip) |
| SHA-256 | `acc38a7f3a1d020565766fe50094763db1f9421401010ebcf7f8004150b8720e`                                                                       |

> 完整发布包含嵌入式 Python 环境、上位机工具和固件镜像，因此通过 GitHub Release 发布。Git clone 保持轻量，已发布标签不再改动，旧版本 Release 持续保留。

### <a id="zh-get-started"></a>快速上手

1. 安装 **CDK V2.24.11**（见 [CDK 开发环境](#zh-cdk-environment)），下载最新版 Release 压缩包；
2. 解压到**不含中文和空格**的路径，例如 `D:\Possumic\RS6x_7x_mmWave_sdk_V2.1.3`（中文文件名乱码时用 7-Zip 重新解压）；
3. 先读 `Software_Kit/01_Document/CN` 中的《RS6x_7x_毫米波雷达评估_快速入门》文档；安装 `Software_Kit/03_Tool/USB Serial Driver` 下的串口驱动；
4. 使用 `RadarDebugTool` 配置参数、`RadarAnalysisTool` 观察点云，开发从 `Software_Kit/02_SDK/psdf_sdk/project` 开始，用 `BurnTool` + `DownloadLib` 烧录；
5. 主机接入示例（ESP32-S3 / Linux C / Python）见 `Software_Kit/03_Tool/HostSample`。

### <a id="ai-possumate-cn"></a>AI Possumate

[AI Possumate](Software_Kit/02_SDK/psdf_sdk/ai_possumate/README_CN.md) 是面向 Possumic SDK 工程的自动化工具包，可由 AI Agent 协助完成编译、烧录、复位与 HIF 数据分析。工具随 SDK 发布包提供，请从 [Releases](https://github.com/possumic/RS6x_7x_mmWave_sdk/releases/latest) 下载完整包后使用。

- [英文手册](Software_Kit/02_SDK/psdf_sdk/ai_possumate/README_EN.md) · [中文手册](Software_Kit/02_SDK/psdf_sdk/ai_possumate/README_CN.md) · [工具发布说明](Software_Kit/02_SDK/psdf_sdk/ai_possumate/ReleaseNote_CN.md)

### <a id="zh-release-notes"></a>版本说明

V2.1.3 新增 AI Possumate 工具、CAN / GPADC 驱动、OTA、IO-Wake-up、HIF 扩展头及 RS624x / RS7241 的 ObstacleAvoidance 示例；雷达启动校正时间优化至 100 ms 以内。

完整变更、工具更新与已知问题见 [Release\_Notes.md](Release_Notes.md#中文说明)。文中出现的受限资料名称仅用于说明版本变更。

### <a id="zh-sdk-layout"></a>包结构

```text
RS6x_7x_mmWave_sdk_V2.1.3/
├── Hardware_Kit/01_Document/{CN,EN}/     # 芯片手册、硬件与 PCB 设计指南
├── Software_Kit/
│   ├── 01_Document/{CN,EN}/              # 快速入门、SDK / HIF / 工具手册
│   ├── 02_SDK/psdf_sdk/                  # 源码、示例工程、平台代码、ai_possumate
│   ├── 03_Tool/                          # 调试、分析、烧录、驱动、主机示例
│   └── 04_Image/                         # 预编译固件镜像
├── Readme.md
└── Release_Notes.md
```

开发从 `psdf_sdk/project/` 开始；预编译镜像命名为 `<应用>_<模组>_<版本>.img`，如 `ObstacleAvoidance_mrs6241_p2840_hs.img`。包内部分中文文件名使用 GBK 编码，乱码时用 7-Zip 重新解压。

<a id="zh-partner-resources"></a>


### 商务会员文件（Partner Resources）

量产测试指南和产测工具属于 NDA 受控资料，**不在公开仓库或公开 Release 中提供下载**（天线罩设计指南与结构 Clearance 模型已随公开 SDK 包提供）。

| 受限文件（真实文件名） | 公开占位页 |
| --- | --- |
| `Hardware_Kit/01_Document/CN/RS6xxx_量产测试_指导手册_V2.8.pdf` | [占位页](Hardware_Kit/01_Document/CN/RS6xxx_量产测试_指导手册_V2.8.pdf.md) |
| `Hardware_Kit/01_Document/EN/RS6xxx_Production_Testing_Guide_V2.8_20260924.pdf` | [占位页](Hardware_Kit/01_Document/EN/RS6xxx_Production_Testing_Guide_V2.8_20260924.pdf.md) |
| `Software_Kit/03_Tool/ProductTestingAnalysisTool/FactoryTestdemo_v1.0.7z` | [占位页](Software_Kit/03_Tool/ProductTestingAnalysisTool/FactoryTestdemo_v1.0.7z.md) |
| `Software_Kit/03_Tool/ProductTestingAnalysisTool/ProductTestingAnalysisTool_V1.0.1.2.7z` | [占位页](Software_Kit/03_Tool/ProductTestingAnalysisTool/ProductTestingAnalysisTool_V1.0.1.2.7z.md) |

已签署 NDA 的客户/合作伙伴请通过官方商务渠道申请：**sales@possumic.com** / 官网表单 <https://www.possumic.com/en/contact#ct15>（请注明公司、目标芯片/模组、项目背景与 NDA 情况）。请勿在公开 Issue、PR 或第三方服务中发布 NDA、合同或私有资料。

<a id="zh-cdk-environment"></a>

### CDK 开发环境

`psdf_sdk/project` 下的工程需要 **C-Sky Development Kit（CDK）V2.24.11**（Windows，约 1.58 GB，`cdk-windows-V2.24.11-20250612-1933.zip`）。CDK 为 C-Sky 提供的第三方 IDE，不随 SDK 源码包分发，也不纳入 Git。

- 下载：<https://www.possumic.com/en/download>（直链或离线介质请联系 <sales@possumic.com>）；
- 安装：解压到**不含中文和空格**的路径，运行 `setup.exe` 后用 CDK 打开 `.cdkproj`。若安全软件报 `gpg.exe` / `7za.exe` / `md5deep.exe`，它们属于官方安装包。

### 获取帮助与贡献

- 使用问题、Bug 和文档纠错请提交 [Issue](https://github.com/possumic/RS6x_7x_mmWave_sdk/issues)（附 SDK 版本、芯片/模组型号、工具版本、操作系统与日志）或 Pull Request；
- 社区交流请互相尊重、就事论事、不公开他人隐私信息，维护者可移除不合规内容；
- 产品资料与技术支持入口：[possumic.com](https://www.possumic.com/)。

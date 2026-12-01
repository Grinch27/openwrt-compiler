# openwrt-compiler

Github Actions for OpenWrt Compile, targets x86/mt798x.

本项目旨在将 OpenWrt 编译环境部署到 Github Actions 上，主要面向 x86 和 mt798x 平台，提供自动化的编译流程。

## 项目架构

### 1. 调度、目标与执行环境

```mermaid
flowchart TB
    subgraph E["触发与调用"]
        D(["每日 21:00 UTC<br/>main / MT798x"])
        W(["每周一 00:00 UTC"])
        S("解析最新稳定分支")
        M("每周 Matrix<br/>稳定 MT798x / main x86_64 / main MT7621")
        P(["main 指定路径 Push<br/>main / Nokia EA0326GMP"])
        H(["手动 / reusable 调用<br/>手动默认 x86_64"])
        W --> S --> M
    end
    I(("输入"))
    A("call-build_allinone<br/>仓库 / 分支 / System / Subtarget / Profile")
    R("runner-image<br/>动态解析 Ubuntu x64")
    J{"Use_Container"}
    C("Container<br/>ubuntu:devel / privileged")
    N("Non-container<br/>宿主 Runner")
    V("env-indocker<br/>APT / 工具链 / 磁盘 / 路径")
    F("OpenWrt 单目标流水线<br/>见下图")
    L(["GitHub Release<br/>固件及构建元数据"])
    U["共享 Actions<br/>Grinch27/github-actions"]
    T["本仓库 Profile<br/>x86 / MT798x / MT7620 / MT7621"]
    D --> I
    M --> I
    P --> I
    H --> I
    I --> A --> R --> J
    J -->|默认 true 或 Push| C --> V
    J -->|显式 false| N --> V
    U -.-> R
    U -.-> V
    T -->|触发 SHA| F
    V -->|/builder| F --> L
    classDef entry fill:#dce7ef,stroke:#8297ac,color:#172b40;
    classDef stage fill:#e0e9e5,stroke:#81968b,color:#19362c;
    classDef ext fill:#eee7d8,stroke:#a7997d,color:#42331c;
    classDef port fill:#8fb6cb,stroke:#567d96,color:#102d3d;
    class D,W,S,M,P,H entry;
    class A,R,J,C,N,V,F stage;
    class U,T,L ext;
    class I port;
    linkStyle default stroke:#8196a9,stroke-width:1.5px;
```

- 正式入口：[计划调度与 Matrix](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/.github/workflows/call-build_schedule.yml#L9-L83) → [单目标执行器与默认参数](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/.github/workflows/call-build_allinone.yml#L21-L204)。每日与每周分支独立匹配；每周稳定分支解析失败则不执行每周 Matrix。Push 仅匹配主工作流或 Nokia Profile 路径。
- 外部依赖：[resolve-runner-image](https://github.com/Grinch27/github-actions/blob/32276b30023f935316886fc7977d8e44f44effa0/.github/actions/resolve-runner-image/action.yml#L1-L64)、[env-indocker](https://github.com/Grinch27/github-actions/blob/32276b30023f935316886fc7977d8e44f44effa0/.github/actions/env-indocker/action.yml#L13-L72)。工作流实际引用 `@main`，这里的固定 SHA 仅用于说明审阅时的实现，并非历史运行的依赖锁定。
- Profile 目录为 `System/Subtarget/Profile/`：[MT798x 全设备](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/MediaTek_Ralink_ARM/MT798x/MT798x/MT798x.config)、[Nokia 单设备](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/MediaTek_Ralink_ARM/MT798x/nokia_ea0326gmp/nokia_ea0326gmp.config)、[x86_64](https://github.com/Grinch27/openwrt-compiler/tree/75763500f2c3572db609198116b6eccf06ca4855/x86/x86_64/x86_64)、[MIPS](https://github.com/Grinch27/openwrt-compiler/tree/75763500f2c3572db609198116b6eccf06ca4855/MediaTek_Ralink_MIPS)。Docker 与 ImmortalWrt Profile 存在，但不在当前计划矩阵中，不等同于已验收支持。

### 2. 单目标配置、编译与交付路径

```mermaid
flowchart TB
    I(["仓库 / 分支 / Profile / 触发 SHA"])
    S("本仓库：固定触发 SHA<br/>/builder/self")
    U("上游：克隆指定分支<br/>/builder/target")
    I --> S --> U
    F("1. 可选 feeds.conf.default / pre-feeds-update.sh<br/>feeds update -a → feeds install -a")
    C("2. 可选 files → Profile .config<br/>按排序应用 patches → pre-defconfig.sh")
    D("3. make defconfig<br/>最终 .config")
    U --> F --> C --> D
    S -.->|Profile 文件与脚本| F
    K("4. 完整构建（非增量）<br/>dirclean → tools/install → download → make -j")
    Q("5. 查询 BIN_DIR / PACKAGE_DIR<br/>检查非空固件及唯一内核版本")
    D --> K --> Q
    T("6. 暂存 BIN_DIR 顶层文件与 .config<br/>/builder/output")
    M("7. release.md<br/>配置 SHA / 上游 SHA / 配置记录")
    Q --> T --> M --> R
    R(["Release：branch + kernel + Profile<br/>同 Tag 可更新附件"])
    R --> X(["用户下载固件 / 元数据<br/>实体设备兼容性需另验"])
    classDef input fill:#dce7ef,stroke:#8297ac,color:#172b40;
    classDef stage fill:#e0e9e5,stroke:#81968b,color:#19362c;
    classDef output fill:#eee7d8,stroke:#a7997d,color:#42331c;
    class I,S,U input;
    class F,C,D,K,Q,T,M stage;
    class R,X output;
    linkStyle default stroke:#8196a9,stroke-width:1.5px;
```

- [检出、Profile 定位与配置合并顺序](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/.github/workflows/call-build_allinone.yml#L216-L334)：当前主路径以 Profile `.config` 覆盖上游配置，再执行 DIY 和统一 `defconfig`；无本地 feeds 覆盖时使用上游 feeds。
- [清理与完整编译](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/.github/workflows/call-build_allinone.yml#L336-L349)：当前执行器每次克隆并执行 `dirclean`，未配置跨运行的 OpenWrt 构建缓存或增量编译恢复。
- [产物检查、记录及发布](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/.github/workflows/call-build_allinone.yml#L351-L474)：使用 APK/IPK 内核包识别版本，发布固件、manifest、buildinfo 等顶层文件；不复制完整包仓库。Release 标签不是上游源码 SHA，构建来源见 Release 正文中的 Configuration Commit / Source Commit。
- 辅助路径（不属于正式编译链）：[repo_artifact-dev](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/.github/workflows/repo_artifact-dev.yml#L750-L830) 克隆上游、同步 feeds、压缩并上传 Actions Artifact；[Cleanup-dev](https://github.com/Grinch27/openwrt-compiler/blob/75763500f2c3572db609198116b6eccf06ca4855/.github/workflows/Cleanup-dev.yml#L3-L60) 是手动 Release/Tag 清理入口；[历史工作流](https://github.com/Grinch27/openwrt-compiler/tree/75763500f2c3572db609198116b6eccf06ca4855/.github/archive/workflows) 已移出正式工作流目录。

### 3. 已观察的运行与交付状态

以 `75763500f2c3572db609198116b6eccf06ca4855` 为配置基线，以下为已完成运行的证据，不代表每次构建或每台设备均成功。

| 路径 | 证据与状态 |
| --- | --- |
| main / Nokia EA0326GMP | [Push Run 45176951334](https://github.com/Grinch27/openwrt-compiler/actions/runs/45176951334) 编译和发布成功；[Release](https://github.com/Grinch27/openwrt-compiler/releases/tag/main%2B6.18.64%2Bnokia_ea0326gmp) 有设备固件附件。 |
| 稳定 openwrt-25.12 / MT798x | [Job 141644651219](https://github.com/Grinch27/openwrt-compiler/actions/runs/46357393952/job/141644651219) 编译和发布成功；[Release](https://github.com/Grinch27/openwrt-compiler/releases/tag/openwrt-25.12%2B6.12.118%2BMT798x)。 |
| main / x86_64 | [Job 141644644786](https://github.com/Grinch27/openwrt-compiler/actions/runs/46357393952/job/141644644786) 编译和发布成功；[Release](https://github.com/Grinch27/openwrt-compiler/releases/tag/main%2B6.18.64%2Bx86_64)。 |
| main / MT798x 全设备 | [Run 46340668273](https://github.com/Grinch27/openwrt-compiler/actions/runs/46340668273) defconfig、host tools、下载通过，完整编译失败。 |
| main / MT7621 | [Job 141644650007](https://github.com/Grinch27/openwrt-compiler/actions/runs/46357393952/job/141644650007) 完整编译失败；同一每周 Run 的其他两项成功。 |
| Non-container / 设备实机 | 本次未取得当前执行器完整宿主构建及实体设备验证证据；未重新下载校验 Release 二进制。 |

核验日期：2026-12-01（UTC）。

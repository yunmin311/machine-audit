# Stage 05 · 虚拟化

## 目的
盘点所有虚拟机平台：登记与实体的一致性、虚拟磁盘的位置与体量、平台间冲突。

## 标准动作
1. **WSL**：`wsl.exe -l -v`（UTF-16 清洗）+ 注册表 `HKCU:\...\Lxss` 枚举——两者数量必须一致，不一致=隐藏发行版；每个发行版的 vhdx 路径与体量；`wsl --status`（默认版本/NAT-mirrored）。
2. **VirtualBox**：注册表 InstallDir + `<配置目录>\VirtualBox.xml` 的 MachineEntry 计数（0 台=纯壳安装）；驱动服务状态；目录在不在（服务在、目录不在=死服务，联动 15）。
3. **Hyper-V**：`Get-VM` 可用则列 VM；不可用（家庭版）则查 `C:\ProgramData\Microsoft\Windows\Hyper-V` 与 Public Documents 目录、`Get-CimInstance Win32_ComputerSystem` 的 HypervisorPresent。
4. **模拟器**：卸载表按 BlueStacks/LDPlayer/MuMu/Nox/雷电/夜神/逍遥/Genymotion 关键词扫描（安卓模拟器=虚拟机，且自带驱动）。
5. **虚拟磁盘全盘搜**：`*.vhd,*.vhdx,*.vdi,*.qcow2,*.vmx,*.vbox`——排除已知 WSL/Docker 路径后，孤儿磁盘文件=候选（可能是被删 VM 的遗产）；同时记录已知 WSL `ext4.vhdx` 体积（与上轮对比，即使宿主机剩余空间充足，单周增长 >2GB 且 WSL 内部应用目录 >500MB 仍须报出）。
6. **WSL 内部 Remote Server 堆积与跨边界健康（推荐用 `scripts/probe.ps1 -Action wsl`）**：Windows 文件级扫描看不到 `ext4.vhdx` 内部。对**运行中**的发行版（默认不主动拉起 `Stopped` 发行版以免产生启动 VM 副作用，未运行则标 `受限`），通过 `wsl.exe -d <distro> --exec sh -c ...` 只读巡检常见 IDE/Agent 远端服务端目录（`~/.vscode-server`、`~/.cursor-server`、`~/.windsurf-server`、`~/.trae-server`、`~/.antigravity-server`、`~/.antigravity-ide-server`、`~/.kiro-server`、`~/.codeium`），统计体积与 `bin/` 下版本目录数；联动 stage-09 交叉比对 `%APPDATA%` 下应用私有 WSL 安装日志与状态文件（如 `wsl_state.json`）。
7. **平台冲突矩阵**：VBS/Hypervisor 在跑时，VirtualBox 旧版/模拟器/反作弊的兼容性提示。

## 判定
- 注册表登记 vs 实体不一致（死服务/幽灵安装）→ 联动 15。
- 孤儿 vhdx >1GB → P2（占用+隐私：里面可能有旧系统数据）。
- WSL 内应用 server 体积 >1GB 或单应用版本目录 >2 个（IDE >500MB 或 >1 个）→ P2（静默膨胀，建议清理旧版仅保留当前+上一版）；若同时存在当前版本缺失或近期安装失败日志 → **P1**（功能性阻塞，不因磁盘余量充足而降级）。
- 虚拟网卡数量突变 → 对照基线声明。

## 坑
- `wsl -l` 输出 UTF-16 + 中文版本名（Ubuntu-24.04 之外的发行版名可能是本地化文本），且在管道中调用 `wsl.exe` 须防 stdin 卡死。
- 未运行的 WSL 发行版执行 `wsl -d <distro>` 会隐式冷启动 Linux VM——只读诊断默认仅探查 `Running` 发行版，停止态须标 `受限` 或先征得同意。
- VirtualBox MachineEntry 数与 `.VirtualBox` 目录里 VirtualBox.xml-prev 可能不同步——以主 xml 为准。
- Docker Desktop 的 WSL 发行版（docker-desktop）是机制一部分，不算"多余虚拟机"。

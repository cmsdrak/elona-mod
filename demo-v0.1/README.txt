Elona Online demo v0.1 —— 发布目录说明（上传 GitHub 用）
============================================================

生成日期：2026-12-25
本目录（D:\koyouxi\modwork\release\demo-v0.1\）中用于上传 GitHub 的文件只有 5 个：
  - ElonaOnline-demo-v0.1-mod.zip    （mod 本体，可独立运行）
  - ElonaOnline-demo-v0.1-docs.zip   （使用说明与 mod 简介，含新手双机验证实操）
  - ElonaOnline-demo-v0.1-dev.zip    （开发过程和目标：设计、任务、审查、源码改动、证据）
  - SHA256SUMS.txt                   （三个 zip 的 SHA256 与字节数）
  - README.txt                       （本文件）
`staging\` 是本地打包中间目录（游戏安装源、zip 根目录 staging、验证用），**不需要上传**。

一、三个压缩包
--------------

1) ElonaOnline-demo-v0.1-mod.zip —— mod 本体（解压即玩）
   - 作用：给 Elona+ Custom-GX-CN 2.33R.1.1 加上「标题联机入口 + 游戏内文字聊天 + 同图位置镜像」的完整可运行游戏。
   - 大小：88,433,616 字节（约 84.34 MiB / 88.43 MB）
   - SHA256：EBE775442CB5CFFAEFF28A8AF10DDFF1EDD3AD1EBC273E9479E8ABE1B6E23FD2
   - 顶层根目录：ElonaOnline-demo-v0.1/（唯一根目录，纯 ASCII）
   - 内容：1573 个文件 = 干净安装游戏本体 1568 个文件 + user/online.cfg（默认四行，45 字节，UTF-8 无 BOM、LF）
     + MOD-README.txt + mod/source/{online.hsp, screen.hsp, README.txt}。
     无 save/sav_* 存档、无 user/online.log、无 error.txt、无测试日志/截图/脚本。
   - 启动：解压后双击 elonapluscgx.exe（不要点 elonaplus.exe）。
   - exe 校验：elonapluscgx.exe 19,688,650 字节，
     SHA256 = 4553C0DFB887F42097B48227EB390B968D024FD541846389F7F21ACECA60F0D9

2) ElonaOnline-demo-v0.1-docs.zip —— 使用说明与 mod 简介
   - 作用：给玩家的说明包：mod 简介、安装/快速开始、新手手把手双机验证实操（重点讲透 cfg 修改）、
     cfg 模板、变更日志、5 张游戏内截图（相对路径引用在 README.md）。
   - 大小：3,362,913 字节（约 3.21 MiB / 3.36 MB）
   - SHA256：30C7255AE50E89A66D44D089E8D59767EE41A33325C8FD7C240EC9C4878A4E6E
   - 顶层根目录：ElonaOnline-demo-v0.1/（唯一根目录，纯 ASCII）
   - 内容（10 文件）：README.md、两机验证实操.md、online.cfg-主机示例.txt、online.cfg-客机示例.txt、
     变更日志.md、screenshots/{title-menu.png, online-menu.png, chat-host.png, chat-guest.png, marker.png}。
   - 重要提示：docs 包与 mod 包的顶层目录同名，请把 docs 包**单独解压到另一个目录**
     （如 D:\ElonaOnline-docs\），不要直接解压进游戏目录，否则 docs 的 README.md 会覆盖游戏根目录的 README.md。

3) ElonaOnline-demo-v0.1-dev.zip —— 开发过程和目标
   - 作用：完整开发档案：目标与路线、方案评估、设计/协议文档、任务卡与审查记录、源码改动说明、
     关键证据（9 张截图 + 10 份日志）、P1.5 双进程参考 demo。
   - 大小：5,564,121 字节（约 5.31 MiB / 5.56 MB）
   - SHA256：740068F31C9C52DCEAFA3EC21E1B56F9E98FF642348453509649FEE4A1713476
   - 顶层根目录：ElonaOnline-demo-v0.1-dev/（唯一根目录，纯 ASCII）
   - 内容（42 文件）：README.md；设计/（7）；任务与审查/（10，含 TASK-004 版 STATUS.md 快照）；
     源码改动/（online.hsp、screen.hsp、diff说明.md）；关键证据/（9 截图 + 10 日志）；
     参考/p15-双进程demo/（host/main.hsp、guest/main.hsp）。

二、上传 GitHub 提示
--------------------

- 推荐：用 GitHub **Releases** 发布三个 zip（新建 Release，如 tag `demo-v0.1`，把三个 zip 作为附件上传），
  仓库内只放 README / docs / 源码；这样不用把 84 MiB 的游戏本体塞进 git 历史。
- 大小限制：mod zip 约 84.34 MiB，低于 GitHub 单文件 100 MB 硬性上限，但超过 50 MB 会在网页上传/推送时给出警告；
  docs、dev 两个 zip 都很小（几 MB），可直接进仓库或一并作为 Release 附件。
- 如果确实要把 mod zip 直接提交进 git 仓库：超过 50 MB 会警告且仓库会迅速变大，建议改用 Git LFS（`git lfs track "*.zip"`）；
  不要用网页拖拽直接提交 >100 MB 的文件（会被拒绝）。
- 中文文件名编码：
  - 三个 zip 内的文件名均按 **UTF-8** 写入，并在 zip 头设置 UTF-8 语言编码标志位（bit 11 / 0x800），属标准 zip；
    用 Windows 资源管理器、7-Zip、WinRAR、PowerShell Expand-Archive、Python zipfile 解压中文名均正常。
    个别老式命令行工具或在非 UTF-8 控制台里用 `tar -tf` **列目录**时可能把中文名显示成乱码，这只是查看端编码问题，
    不影响实际解压出来的文件名；请勿据此判断 zip 损坏（可先用 PowerShell `Expand-Archive` 或 7-Zip 解压）。
  - zip 顶层根目录、`screenshots/`、`mod/source/` 等关键目录均为纯 ASCII；中文只出现在 docs/dev 的部分文档名、
    docs 的两份 cfg 模板名与 dev 的中文目录/文件名，以及原版游戏自带的中文/日文文件名。
  - 若把 docs/dev 解压后的文件直接提交到 GitHub 仓库：Git 与 GitHub 网页均以 UTF-8 处理文件名，正常显示中文；
    若本地 git 配置了 `core.quotepath`，`git status` 可能以八进制转义显示中文名，属正常现象。
- 若要单独核对压缩包完整性：`sha256sum -c SHA256SUMS.txt`（Git Bash / Linux，在本目录执行），
  或 PowerShell：`Get-FileHash -Algorithm SHA256 ElonaOnline-demo-v0.1-*.zip`。

三、打包与自检摘要（2026-12-25）
--------------------------------

- 打包：Python `zipfile`（ZIP_DEFLATED，UTF-8 文件名标志位；非 ASCII 条目全部 flag=0x800，共 mod 7 / docs 4 / dev 49 条）。
  zip 完整性 `testzip()` 均返回 None（无损坏）。
- 顶层结构：用 `tar.exe -tf` 与 PowerShell `Expand-Archive` 复核，三个 zip 各自只有唯一顶层根目录
  （ElonaOnline-demo-v0.1/、ElonaOnline-demo-v0.1/、ElonaOnline-demo-v0.1-dev/），条数分别为 1597 / 12 / 51
  （文件 1573 / 10 / 42 + 目录 24 / 2 / 9）。
- mod zip 解压自检（Expand-Archive 到临时 staging/verify-mod，验完已删）：
  * 解压文件数 1573；与打包源全量 SHA256 比对 0 差异；
  * elonapluscgx.exe 19,688,650 字节，SHA256 = 4553C0DFB887F42097B48227EB390B968D024FD541846389F7F21ACECA60F0D9
    （与构建产物、只读参照 _test/game/elonapluscgx.exe 一致）；
  * mod/source/online.hsp、screen.hsp 与源码目录字节一致；
  * user/online.cfg 为 45 字节默认四行：mode=0 / host=127.0.0.1 / port=25566 / name=Player（LF、UTF-8 无 BOM）；
  * 无 save/sav_*（save/ 只有 null.txt）、无 user/online.log、无 error.txt、无 _test/task-* 测试残留与测试截图；
  * MOD-README.txt、mod/source/README.txt 等新增文本均为 UTF-8 无 BOM。
- docs/dev 抽检（Expand-Archive 解压到临时目录，验完已删）：
  * docs 10 文件齐全；5 张截图为有效 PNG 且 README.md 相对路径引用全部存在；
    两机验证实操.md 与 elona-online/docs/两机联机验证-实操版.md 同文（SHA256 一致）；
    两份 cfg 模板为预期四行内容；README.md 已含「docs 包单独解压」提示；
  * dev 42 文件齐全（设计 7 / 任务与审查 10 / 源码改动 3 / 关键证据 19 / 参考 2 + README.md）；
    关键证据 9 张截图均为有效 PNG；源码副本与源码目录一致；参考 p15 与 elona-online/p15 一致。
- 详细报告（只读留档）：elona-online/reports/task-006-mod-verify.txt、task-006-zip-verify.txt、
  task-006-pack.log、task-006-verify.py、task-006-mod-install.log。

四、需要说明的一处笔误修正
--------------------------

TASK-006 任务卡与 TASK-004 版 STATUS.md 中 exe SHA256 写作 65 位字符串
`4553C0DFB887F42097B48227EB390B968D024FD541846389F7F721ACECA60F0D9`（多写了一个 7，非合法 SHA256）；
实际构建产物、_test/game 与发布包内 exe 的 SHA256 均为 64 位：
`4553C0DFB887F42097B48227EB390B968D024FD541846389F7F21ACECA60F0D9`。
发布文档（MOD/source/README.txt、变更日志.md、diff说明.md、dev README 及 dev 快照 STATUS.md）已统一修正为实际 64 位值，
并记录在项目 `agent/QUESTIONS.md` Q-005 与本目录 README.txt。

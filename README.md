# H-RUST

上游是 [Horizon](https://github.com/horizon-rust/horizon)，跟它的 nightly 走，打个补丁，做成解压即用的 Linux 包。

## 用

Releases 页的 `nightly-offline`，附件就是最新的包（每次构建覆盖，只有一个）：

```bash
tar -xzf horizon-linux-x86_64-offline-*.tar.gz
./horizon-launcher
```

包内没有套一层目录，解开就是 `horizon-launcher` 和 `data/`，不用再 `cd`。

首次启动会把随包的 `data/versions/` 装进 `~/.local/share/horizon-launcher/`，选中该版本，
并关掉自动更新。之后不再需要这个解压目录（约占 180 MB，可以删）。

### 改名字

界面：**设置 → 账号 → Play offline**，输入名字点 **Use this name**。

命令行：

```bash
./horizon-launcher account offline YourName   # 加一个离线名并选中
./horizon-launcher account                    # 看现在是谁在玩
./horizon-launcher account select YourName    # 在多个名字间切换
./horizon-launcher account forget-offline YourName
```

顶栏会显示当前离线名；Home 标题旁显示实际版本 tag。

## 发

Horizon 那三条 workflow 都读上游 nightly，与 `state/*.json` 比对，没变化就跳过。产物发到**滚动 Release**：
每个 workflow 一个固定 tag，每次构建覆盖附件。两条 Sunrise 链另算，见下一节。

| Workflow | Release tag | 附件 |
|---|---|---|
| `release-offline.yml` | `nightly-offline` | `horizon-linux-x86_64-offline-<日期>-<时分>.tar.gz` — 启动器 + 本体，一个包自足 |
| `release-game.yml` | `nightly-game` | `horizon-linux-x86_64-<版本 tag>.tar.gz` — 上游 nightly 包原样转发 |
| `native-mod.yml` | `native-mod` | `horizon-linux-x86_64-native-offline-<日期>-<时分>.tar.gz` — 启动器 + 带小地图的版本目录，解压即玩，约 130 MB |
| `release-sunrise-offline.yml` | `sunrise-offline` | `sunrise-linux-x86_64-offline-<日期>-<时分>.tar.gz` — Sunrise 启动器 + 官方本体，不编译不补丁 |
| `release-sunrise-native-pack.yml` | `sunrise-native` | `<build>-<N>mods-<日期>-<时分>.tar.gz` — 编好的 native mod 版本，约 130 MB |
| `release-sunrise-native-offline.yml` | `sunrise-native` | 同上版面，但运行时换成本仓库编的补丁版，解压即离线可玩，约 131 MB |
| `release-sunrise-patched.yml` | `sunrise-patched` | 9 个运行时文件（82.9 MB），不含 mod，覆盖进 `<离线包>/data/versions/<tag>/` |
| `watch-sunrise-native.yml` | （不发版） | 每天北京时间 11:17 看一眼：清单里的 mod 能在同一个 build 上凑齐、且 Release 里还没有，就触发上一条；凑不齐就安静退出 |
| `cache-launcher.yml` | `launcher-cache` | 把上游某个 `launcher@X.Y.Z` 的附件原样搬一份留底，防上游整仓消失（31 MB，可选） |

game 的附件名就是上游那个版本，比如 `horizon-linux-x86_64-nightly-2026-11-20-0a875da.tar.gz`；
offline 的带构建时刻（北京时间），比如 `horizon-linux-x86_64-offline-2026-11-21-1643.tar.gz`。
名字每次都变，所以每个 Release 上始终只有一个附件，旧的会被删掉。

每次运行另留一份 artifact（保留 3 天），方便核对某一次的具体产物。

同一个 nightly 上修 bug 重跑：手动 `Build offline`，勾 `force=true`，附件会被覆盖。

### native mod（带小地图的离线包）

`native-mod.yml` 编 minimap 的 native mod，并把编出来的整个版本目录打进一个离线包：

```
horizon-linux-x86_64-native-offline-<日期>-<时分>.tar.gz      约 130 MB
├── horizon-launcher
├── data/versions/native-<commit 短码>-<hash>/   完整版本目录：loader、SDK 库、mod .so
└── PLAY-OFFLINE.txt
```

解开直接 `./horizon-launcher`：启动器自己把 `data/versions` 复制进数据目录、写 `.installed`、
设为选中，不需要安装脚本，不需要底座 nightly，也不需要编译。不带 `.local`
（811 MB 资源缓存，首启重建，约 1–2 分钟）。

**只对同一个 commit 的本体有效**：`.so` 里嵌着 identity `<commit> <mod> <ver> <rustc>`，
本体换了 nightly 就会被当「made for another Horizon version」拒载，只能重编。

编法不是复刻 rustc 参数：workflow 下官方 AppImage，用它自己的 `native-build` 子命令编，
和启动器在桌面里点 Build 是同一条代码路径。mod 源取上游 tag `v0.7.9`，`pin_commit` 与
`pin_nightly` 把它的 `[native]` 改到目标 nightly 再编，源码一行不动。

LOD 移植：11-21 之后上游把 tile 换成 span 压缩的 `TileColumns`（`len`/`iter` 全 crate 私有），
mod 那三处访问会直接编不过。脚本会看目标版本的 `lod.rs` 决定要不要打
`tools/ci/native-mod-lod-surface.patch`，改走 `Lod::surface` 按块列取样。

`native-build` 的前置条件「版本必须 prepared」在 CI 里被跳过了：它只问
`.local/horizon-client/<mc>/horizon-resources.json` 能否解析（`backend.rs` 的 `prepared_at`），
而编译只读 SDK 的 rmeta 与 mod 源码，一个字节都不读游戏资源。所以脚本写个 `{}` 进去就够，
不用下载 Minecraft、不用 Java、不用等几分钟反编译。编译约 3 分钟，组离线包再加约 3 分钟
（290 MB 全目录 gzip，最大那个 `libhorizon_mod_host.so` 只压到 41%）。

```bash
gh workflow run native-mod.yml -f mod_ref=v0.7.9 \
  -f pin_commit=<40 位 commit> -f pin_nightly=nightly-<日期>-<短码> -f install_tag=nightly
bash tools/ci/build-native-mod.sh       # 本机（首次约 1.1 G 下载：SDK 276 MB + rust 592 MB）
```

这个 workflow 没有 push 触发：它会替换 Release 附件，而 inputs 的默认值指向旧的 nightly。

runner 上还要 ALSA 与 libudev 的 `-dev` 头文件（编 wgpu/winits 用），workflow 里有这一步。

## Sunrise

两条**完全独立**的链，和上面 Horizon 那几条不共享任何脚本或状态。Sunrise 本体自带离线入口
（`sunrise-client --name NAME`），所以不需要打补丁；`--developer-single-player` 是个硬拦截，
但它只在被传进来时才拦，绕开的方式就是「不传」。

### `release-sunrise-offline.yml` → `sunrise-offline`

纯下载 + 组装：官方启动器包 + 官方 `sunrise-linux-x86_64.tar.gz`，解成
`data/versions/<tag>/` 再写 `.installed`。约 103 MB，不编译、不联网取源码。
包里三个入口：`PLAY-OFFLINE.sh` 直连本体、`run-offline.sh` 起启动器、`offline-wrapper.sh` 兜底。

版面是 `data/` = 启动器数据目录，`run-offline.sh` 同时导出 `SUNRISE_LAUNCHER_HOME` 与
`SUNRISE_HOME` —— 少一个会去读 `location.json` 而串到玩家自己装的版本上。

### `release-sunrise-native-pack.yml` → `sunrise-native`

用官方启动器自己的 `native-build` 编 native mod，把编好的版本目录打成离线包（不含资源）。
约 130 MB：`sunrise-client` + 十二个 `.so` + SDK 库，资源由使用者 `./run-offline.sh prepare` 从
自己的 Minecraft 生成。

八个不显然的地方：

- **`builds` / `mods` 留空就自动求最新**。要带的 mod 清单在 `sunrise/native-mod-slugs.txt`
  （watch 链读的是同一份），`plan-native-pack.py` 反求交集取最新 build，再在该 build 上给每个
  mod 挑最高可用版本 —— 所以手动 dispatch 什么都不填就是「当下最新的可用包」。只填一个 build
  会问「这个 build 上各 mod 能用哪版」；`mods` 留空给多个 build 会直接报错（各 build 的可用
  版本不同，得把 mods 写全）。`publish` 默认 `true`，watch 触发的那条链也直接发 Release。
- **runner 必须 `ubuntu-22.04`**。launcher 二进制最高要 `GLIBC_2.35`，22.04 正好是。24.04 是
  2.39，`frontier` 里的 `atan2f` 会被绑到 `GLIBC_2.43`，包拿到老发行版上直接起不来。
  `make-native-pack.sh` 把 2.35 做成闸门，超了不发包。
- **`launcher_tag` 默认 `launcher@1.3.9`**（留空仍 = 取最新，只是默认值钉一份已知能用的）。
  三个比它新的版本各自卡在不一样的地方，都实跑过，换之前先看这里：
  - **1.3.10 / 1.3.11**：产物校验会拒掉「所有 mod 都只依赖 SDK 自带 API」的组合 —— 同一套
    build + mod，报 `invalid native SDK output`，1.3.9 正常出包。含 wayfarer 的组合在 1.3.10 下
    反而能过，因为它依赖 `serde`/`serde_json`/`log`，会多编出一个 `libsunrise_registry_shared.so`，
    正好把校验补齐；去掉 wayfarer 之后就没有这个库了。
  - **1.4.0**：#710 把上面那条校验修了（未盖章的动态库多一条合法来源 —— `prebuilt-package/deps`
    里那份与 SDK runtime slice 逐字节相同就用 slice 那份），实测确实能出包，133 MB。但它的
    prepare 阶段要求登录账号，桌面启动器一进准备就弹登录 —— 离线自用包不能要，所以不换。
  留空时查的是 `sunrise-org/sunrise` 的 `launcher@X.Y.Z`（真去下载的那个仓库），不查
  `sunrise-org/sunrise-launcher` 的 `vX.Y.Z` —— 两套 tag、两个仓库、同步有先后，混着传会拼出
  404 的 URL。实际用到的版本写在包内 `BUILD-INFO.txt` 的 `Launcher:` 行里。
- **mod 按 `slug@version` 取，不按 slug**。`mods install <slug>` 拿的是最新 release，而 native mod
  只在自己 pin 的那个 build 上能用。`fetch-sunrise-mods.py` 读注册表索引，钉版本、校验 sha256、
  解开成源码目录。
- **一个 job 里循环多个 build**，不用 matrix：每个 build 都得 `launcher install` 一份完整本体
  （约 300 MB），matrix 每个 job 都要重来一遍。
- **不下载 Minecraft**。`native-build` 只读 SDK 的 rmeta 和 mod 源码，一个字节都不碰游戏资源；
  它要的「已 prepared」判定只看 `.local/sunrise-client/<mc>/sunrise-prepare.json` 里的
  `output_version`（26 字节）。workflow 拿这一版自己的 `sunrise-prepare --check` 问出该写哪个
  数（11-24 要 8、11-25 要 9，不能硬编码），于是省掉 1.2 GB 下载和 694 MB 导出，编译从 142 秒
  降到 81 秒。要逐字节核对就传 `game_files=real`，走完整 prepare。
- **包里有两个版本目录**：`native-<base>-<hash>` 和同名 base，后者是前者的硬链接副本
  （tar 记成链接条目，包大小不变，仍 132 MB）。启动器从 `sunrise-release.json` 的 `build`
  字段认标签，也就是 base 名，所以 `prepare` 要往 `versions/<base>/.local/` 里写；少这一份就死在
  `.preparing.lock: No such file or directory`，一个资源都导不出来。文档原话：
  「Client builds share their base version's prepared resources」。用符号链接顶替不行，导出能过，
  收尾报 `invalid data`。
- **直连前要删 `data/run-leases/`，别镜像资源**。客户端那道 cache lease 闸（退出码 78，
  `cannot acquire launcher cache leases: … is in the launcher's data folder`）的判据是
  **目录里有没有 `run-leases/`**：换了 `SUNRISE_HOME` 一样报，删掉标记立刻能起，资源放在
  `data/versions/<base>/.local/` 原地也能用（实测首帧 78 ms）。租约只写「启动器自己装的版本」，
  `prepare` 认的是 base，所以包里 `native-<hash>` 永远拿不到租约。`play-offline.sh` 在 exec 前
  删这个标记；`./run-offline.sh prepare` 下次会自己重建，所以不是一次性的。早期版本把资源
  硬链接镜像到 `./resources/` 属于误判，已去掉。

```bash
# 什么都不填：当下最新能凑齐的 build + 各 mod 在该 build 上的最高可用版本
gh workflow run release-sunrise-native-pack.yml

# 复现一个已知组合（钉 build 和版本）
gh workflow run release-sunrise-native-pack.yml \
  -f builds=dev-2026-11-26-ba1f24e \
  -f mods='frontier@1.0.4 supercam@1.0.3 dynamic-fps@0.5.5'
```

### `release-sunrise-native-offline.yml` → `sunrise-native`

把上面两条串成一条：先按 `ba1f24e` 编补丁版本体，再让启动器编 native mod，然后**整套覆盖**
运行时，按 native pack 的版面发同一个 `sunrise-native` tag。约 131 MB，解开 `./PLAY-OFFLINE.sh`
直接进。三个不显然的地方：

- **只换 `libsunrise_official.so` 不够**。补丁删的四处拒绝分散在三个 crate，其中一部分编进了
  `libsunrise_mod_host.so`（162 MB）。只换 official.so 时能出帧、`content from 3 mod(s)` 也照常，
  但带 `--developer-single-player` 仍报 `sunrise.developer_offline.single_player`。**判据是这条
  不再报错，不是「能起、mod 能加载」**——后者会给出假绿。
- 补丁版本体必须由 `ba1f24e` + rust 1.99.1 编：native mod 的 identity 严格比对 build 与 rustc，
  官方那三个 mod 只有这一版。
- 覆盖进去的 9 个文件与 `native-build` 那份只差构建指纹，ABI 一致，混着用能跑。

`build-sunrise-native-mod.yml` 留着当探针：只收集 `.so` 和 `build.log`，不打包，环境不对的时候
先跑它比跑正式链省事。

## 改

```bash
git clone https://github.com/sintrs/H-RUST.git && cd H-RUST
# 改 tools/ci/offline-port.patch、脚本、workflow
git add -A && git commit -m '...' && git push
```

补丁是唯一的真相。改补丁不要手改 hunk 计数：

```bash
# 干净的上游源码里
git apply tools/ci/offline-port.patch
# 改文件，然后
git add -A && git diff --cached > tools/ci/offline-port.patch
git stash -u && git apply --check tools/ci/offline-port.patch   # 确认能干净贴上
```

上游改了相关源文件时 `git apply` 会红，跑一次 `probe-port.yml` 就知道。

### 两道闸

`git apply` 只看上下文行，不看行为：上游把一个函数改成空实现，补丁照样贴得干净，编出来也能跑，
只是功能没了。所以打完补丁之后、打包之后各有一道检查：

| 检查 | 时机 | 抓什么 |
|---|---|---|
| `check-port-invariants.py` | 补丁贴完后 | 补丁依赖的 25 个上游契约。谁挪了就说谁挪了 |
| `smoke-offline-package.sh` | 打包装好之后 | 解开真实的包跑一次：二进制起得来、随包版本被装进数据目录、离线名存得住并生效、`play` 不被账号挡住、不会自我更新 |

两道都是真跑，不是 grep 过一遍就算。本地也能跑：

```bash
python3 tools/ci/check-port-invariants.py <打过补丁的源码目录>
bash tools/ci/smoke-offline-package.sh <离线包.tar.gz> <版本 tag>
```

## 限制

只出 Linux x86_64，glibc ≥ 2.35。本体不重编，直接用上游 nightly 的产物。

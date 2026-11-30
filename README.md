# dsh-outbound

给 **DeepSeek Harness（DSH）桌面版** 用的出站代理插件。

一句话：**模型请求永远直连，其余流量按你的代理走；代理挂了不会悄悄全直连，而是只放行你指定的应急站点。**

装好之后，你只需要在 **设置 → 通用 → 出站代理** 里选一个策略，之后开关系统代理（比如 Clash 的「系统代理」开关）就会自动生效，不用再重启 DSH、也不用改 `~/.dsh/.env`。

## 它能做什么

- **模型请求直连**：`deepseek.com` 永远在 `no_proxy` 里，模型回话不依赖代理是否可用。
- **其余流量走代理**：`web_fetch`、普通 `fetch()`、插件/宿主启动的子进程都跟随你选的代理。
- **跟随系统代理**：每 2 秒重读一次 Windows 系统代理开关，开关代理后约 2~3 秒自动切换，不需要重启 DSH。
- **失败关闭（fail-closed）**：每 5 秒经代理做一次真实健康检查；代理不可用时只放行「应急直连名单」里的站点，其他请求直接报网络错误，避免悄悄泄露真实 IP。
- **三种模式**：跟随系统代理 / 手动指定代理 / 全部直连。
- 设置入口：**设置 → 通用 → 出站代理**。

## 它解决什么问题

DSH 原生只在启动时读一次代理环境变量，之后没有运行时开关：

- 模型请求和网页抓取走同一条路，没法按用途分开；
- 代理关掉后 `web_fetch` 直接失败，不会自动回落；
- 切换代理要改 `~/.dsh/.env` 并重启 DSH。

本插件把策略装进 `@deepseek-ai/dsh-http-proxy` 的进程级 active 策略：`dsh-web-fetch-http` 每次请求都会调用 `proxyRouteFor(url)`，普通 `fetch()` 读全局 undici dispatcher，宿主启动的子进程通过导出的 `HTTP(S)_PROXY` / `NO_PROXY` 跟随（模型发起的命令除外，见「已知边界」）——换策略立刻生效。

---

## 安装前准备

1. **确认 DSH 版本**：需要 DeepSeek Harness 桌面版 `>=0.2.1-rc.2 <0.3.0`（在 `0.2.1-rc.3` 上完成全部验证）。DSH 桌面版会自己准备好运行环境，你**不需要**单独安装 Node.js、npm 或 pnpm。
2. **找到 profile 目录**（排错时会用到）：
   - Windows：`%USERPROFILE%\.dsh\profiles\desktop`
   - macOS / Linux：`~/.dsh/profiles/desktop`
3. **需要联网**：从 npm 或 GitHub 安装时需要能访问对应站点；离线环境请用「方式三：本地压缩包」。
4. **建议先备份配置**：把 profile 目录里的 `cordis.patch.yml` 复制一份（文件名随意，如 `cordis.patch.yml.bak`），出问题时可以随时覆盖回去。

> 下面四种方式**任选一种**，效果相同：都会把插件作为 DSH 的组合包（bundle）安装，之后 `pnpm install` 不会再把它清掉。
> 推荐顺序：方式一（界面安装）→ 方式二（插件市场）→ 方式三（本地压缩包）→ 方式四（命令行）。

---

## 方式一：在 DSH 界面里安装（推荐，最省事）

适合：能正常打开 DSH 的桌面用户。不需要命令行。

### 第 1 步：打开「添加插件」

1. 打开 DSH。
2. 点 **设置**（侧栏的齿轮图标）。
3. 切到 **插件** 页。
4. 点右上角的 **「+ 添加插件」**，弹出安装对话框。

### 第 2 步：在对话框里填安装源

对话框的输入框根据你的情况填下面**任意一种**：

- **A. npm 包名**（插件发布到 npm 后可用）
  ```
  dsh-outbound
  ```
  想固定版本就写 `dsh-outbound@0.1.1`。

- **B. 本地目录**（离线可用，最稳）
  1. 打开 https://github.com/shu-224224/dsh-outbound
  2. 点绿色的 **Code → Download ZIP**，下载并解压；
  3. 在对话框里填**解压后文件夹的绝对路径**，例如：
     ```
     C:\Users\you\Downloads\dsh-outbound-main
     ```
  > 这种方式是用「链接」把本地目录挂进 DSH 的，**装好后这个解压目录不能删除或移动**，否则插件会失效。

- **C. Git 地址**（联网可用）
  ```
  https://github.com/shu-224224/dsh-outbound
  ```
  > DSH 会先做一次 `git ls-remote` 连通性检查（默认 5 秒超时）。如果你的网络连不上 GitHub，请改用 A 或 B。

### 第 3 步：安装

5. **安装源**保持默认即可（国内网络慢时可以选「中国大陆镜像源」，只影响 npm / GitHub 拉取）。
6. 点 **「安装」**，等待提示安装成功（通常不到 1 分钟）。
7. **完全退出 DSH**（包括托盘图标：右键托盘 → 退出），然后重新打开 DSH。
8. 打开 **设置 → 通用**，看到 **「出站代理」** 卡片 → 安装成功。

> 如果装完没有「出站代理」卡片：先按 `F5` 刷新页面；还不行就彻底退出 DSH（确认任务管理器里没有残留进程）再重开，见「常见问题」。

---

## 方式二：插件市场安装

适合：想一键安装、并且插件已被插件市场收录时（收录需要社区 PR 合并，见文末「如何让插件进市场」）。

1. 打开 DSH。
2. 进 **设置 → 插件 → 插件市场**。
3. 搜索 `dsh-outbound` 或「出站代理」。
4. 点 **安装**。
5. 完全退出 DSH 再打开。
6. **设置 → 通用 → 出站代理** 出现即成功。

> 市场条目指向本仓库 GitHub Release 挂的 `dsh-outbound.tgz`，所以**不依赖 npm 发布**。
> 如果搜不到，说明条目还没被收录，请先用方式一或方式三。

---

## 方式三：本地压缩包（离线 / 固定版本）

适合：离线环境、公司内网，或想固定某个版本。

1. 打开 https://github.com/shu-224224/dsh-outbound/releases
2. 下载最新 Release 里的 **`dsh-outbound-0.1.1.tgz`**（或从其他可信来源拿到这个文件）。
3. 打开 DSH → **设置 → 插件 → 「+ 添加插件」**。
4. 在输入框里填 **tgz 文件的绝对路径**，例如：
   ```
   C:\Users\you\Downloads\dsh-outbound-0.1.1.tgz
   ```
   > 不要解压这个文件，直接把 `.tgz` 的路径填进去。
5. 点 **安装**，等待完成。
6. 完全退出 DSH 再打开。
7. **设置 → 通用 → 出站代理** 出现即成功。

---

## 方式四：命令行安装（npm 包）

适合：想脚本化安装、批量部署，或习惯命令行。**需要先完全退出 DSH。**

1. 彻底退出 DSH（包括托盘）。
2. 打开 **PowerShell**（普通用户即可，不需要管理员）。
3. 执行：
   ```powershell
   dsh plugin --profile desktop add dsh-outbound@0.1.1
   ```
   如果提示 `dsh` 不是可识别的命令，用完整路径：
   ```powershell
   & "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add dsh-outbound@0.1.1
   ```
4. 等待 pnpm 安装完成，确认没有红色报错。
5. 重新打开 DSH。
6. **设置 → 通用 → 出站代理** 出现即成功。

升级时把版本号换成新版本；卸载：
```powershell
dsh plugin --profile desktop remove dsh-outbound
```

> 桌面版 CLI 会执行 `pnpm add`，成功后对依赖树做一次 reconcile（校验 `dsh.bundle.patch`、把包写进 `dsh.profile.bundles`、应用包内 patch）。它比界面安装少了兼容性预检和显式启用步骤，所以**日常安装/升级仍推荐方式一**。

---

## 安装后确认（第一次使用）

1. **模型能正常对话** —— 说明模型直连没有被破坏。
2. **设置 → 通用** 出现 **「出站代理」** 卡片。
3. 打开系统代理后，让 DSH 抓取 `https://www.google.com/robots.txt` 返回 200；关掉系统代理后约 2~5 秒内，Google 直连失败而 `https://www.baidu.com/robots.txt` 仍返回 200。
4. （可选）把系统代理指向一个不存在的端口（如 `127.0.0.1:9`）→ 名单外站点全部失败，`emergencyDirectHosts` 里的站点仍能直连；改回正常代理后自动恢复。
5. （可选）Clash 的「连接」列表里能看到 DeepSeek Harness 发往代理的连接；关掉系统代理后这些连接消失。

---

## 第一次配置

打开 **设置 → 通用 → 出站代理**，会看到：

| 控件 | 说明 |
| --- | --- |
| **代理策略** | `跟随系统代理`（默认，只认 Windows 系统代理开关）、`手动指定代理`（固定使用下面填的地址）、`直连（从不使用代理）` |
| **代理地址** | 只在「手动指定代理」时必填，只支持 `http://` / `https://`，例如 `http://127.0.0.1:7890`；不接受账号密码 |
| **模型流量绕过代理** | 默认勾选。`deepseek.com` 始终直连，模型请求不受代理健康影响 |
| **应急直连名单** | 代理不可用时仍直连的站点，每行一个（也可用逗号分隔），例如 `baidu.com`、`bilibili.com`。默认空 = 完全失败关闭 |
| **保存** | 点保存后**立即生效，无需重启** |

> 代理地址请不要填带用户名/密码的 URL（会明文落盘），也不支持 SOCKS。
> 高级用户可以直接改 profile 里的 `cordis.patch.yml`（找到顶层 `- id: dsh-outbound` 的 `config:` 段）；保存后 1 秒左右生效。

---

## 升级

安装方式对应的升级方式：

- **界面安装 / 插件市场**：在 **设置 → 插件 → 已安装** 列表里重新添加新版本（市场里点更新）。
- **命令行安装**：完全退出 DSH 后执行：
  ```powershell
  dsh plugin --profile desktop add dsh-outbound@<新版本>
  ```
- **本地压缩包**：下载新 tgz，按方式三重新添加。

升级**不会重置**你的配置：配置保存在 profile 的 `cordis.patch.yml`（用户 patch 层），与插件版本无关。

---

## 卸载

- **界面安装 / 插件市场 / 压缩包安装**：**设置 → 插件 → 已安装** 里找到 `dsh-outbound`，点卸载；然后完全退出 DSH 再打开。
- **命令行安装**：完全退出 DSH 后执行：
  ```powershell
  dsh plugin --profile desktop remove dsh-outbound
  ```
- **彻底清理（可选）**：确认 `cordis.patch.yml` 里没有残留的 `dsh-outbound` 配置（有 `- id: dsh-outbound` 覆盖项的话一并删掉），再检查 `node_modules\dsh-outbound` 是否已删除。

---

## 临时停用（不卸载）

三种任选：

1. **插件页开关**：**设置 → 插件 → 已安装** 里把 `dsh-outbound` 的开关关掉，重启 DSH。
2. **环境变量**：启动 DSH 前设置 `DSH_OUTBOUND_DISABLE=1`，插件完全不接管。
3. **配置文件**：把 `cordis.patch.yml` 里 `dsh-outbound` 的 `enabled` 改成 `false`，保存后生效。

> 停用后 DSH 会回到自带的启动时策略（如果 `.env` 里配了代理，就会按那份配置走）。

---

## 常见问题

**Q1：装完了，但「设置 → 通用」里没有「出站代理」。**
- 先按 `F5` 刷新页面（插件的前端部分需要重新加载）。
- 确认 **设置 → 插件 → 已安装** 里有 `dsh-outbound` 且开关是打开的。
- 完全退出 DSH（含托盘，确认任务管理器里没有 `DeepSeek Harness` 进程）再打开。
- 仍不行就重装一次（方式一/三），并保留安装时的报错信息。

**Q2：安装时报 `not-bundle` / 找不到组合包。**
说明安装源里的 `package.json` 没有 `dsh.bundle.patch`：多半是填错了目录（填到了子目录或解压错文件）。确认填的是**仓库根目录**（里面有 `package.json` 和 `cordis.patch.yml`）。

**Q3：开关系统代理后，`web_fetch` 的行为没变化。**
- 这是「跟随系统代理」模式，需要 2~5 秒生效，请稍等再试。
- 检查 Windows 设置 → 网络和 Internet → 代理，确认系统代理确实已打开（`ProxyEnable=1`）。
- 如果代理端口不可用：先等最多约 7 秒进入 fail-closed（只有应急名单直连），修好代理后会自动恢复。

**Q4：模型不回复 / 一直转圈。**
- 确认 **模型流量绕过代理** 是勾选状态（默认勾选）。
- 在浏览器能打开 `https://api.deepseek.com` 的前提下，模型请求应该永远直连；如果仍然失败，检查是否手动改过配置（例如 `mode: manual` 指向了不通的代理）。
- 想临时排查：停用插件（见「临时停用」）再试，能定位是不是插件引起。

**Q5：装完过一阵子插件被删了 / 失效了。**
只可能发生在**旧的手工安装方式**（手工复制 `node_modules\dsh-outbound` + 手写 `cordis.patch.yml`）——它不在 pnpm 依赖树里，可能被 `pnpm install` 清掉。请改用本 README 的方式一/二/三/四重新安装；新方式会写进 `dsh.profile.bundles`，不会被清理。

**Q6：想彻底回退。**
退出 DSH → 用安装前备份的 `cordis.patch.yml` 覆盖回去 → 删除 `node_modules\dsh-outbound`（如果用的是方式三/四，也按方式卸载）→ 重开 DSH。命令行安装的回退同理：`dsh plugin --profile desktop add dsh-outbound@旧版本`。

**Q7：macOS / Linux 上能用吗？**
能用「手动指定代理」和「全部直连」；「跟随系统代理」只在 Windows 上读注册表，macOS / Linux 会退回使用 DSH 启动时的代理环境变量。

---

## 已知边界

- **模型请求**由宿主 Node 的全局 `fetch` 发出，走 `no_proxy` 直连；`keepModelDirect: false` 时模型请求也会跟随代理。
- **模型发起的命令**（Agent 执行的 `bash` / `pwsh` 等）不会继承插件发布的代理环境变量，这是 DSH 的行为；需要时请在命令里自行加 `-x` / `http_proxy`。
- **系统代理**只在 Windows 上读取注册表（`HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings`）；macOS / Linux 的 `system` 模式退回启动时的代理环境变量。
- 只支持 `http://` / `https://` 代理；SOCKS 和带账号密码的代理 URL 会被拒绝。
- `noProxy` 只接受主机名或域名后缀，`*`、CIDR 等条目会被丢弃并告警；不读取注册表的 `ProxyOverride`。
- 注册表里配置了 PAC（`AutoConfigURL`）时只告警、不解析。
- fail-closed 下所有非应急站点都会失败；请按需填写 `emergencyDirectHosts`（如 `["baidu.com", "bilibili.com"]`）。
- 「跟随系统代理」依赖 Windows 注册表轮询，代理开关到生效之间有最多约 2 秒的延迟。

---

## 配置项参考

下面是 `cordis.patch.yml` 里 `dsh-outbound` 配置段的全部字段（设置页只暴露其中常用项）：

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 总开关；`false` 时恢复启动时的策略 |
| `mode` | `system` | `system` / `manual` / `direct` |
| `proxy` | `''` | `manual` 模式下的代理地址，如 `http://127.0.0.1:7890` |
| `keepModelDirect` | `true` | 模型请求（`deepseek.com`）始终加入 `no_proxy` 直连 |
| `noProxy` | `[]` | 额外直连主机列表，如 `["internal.example.com"]` |
| `emergencyDirectHosts` | `[]` | 代理不可用时仍直连的站点，默认空即完全失败关闭 |
| `fallbackToDirect` | `false` | 代理不可用时是否退回全部直连（会暴露真实 IP，不推荐） |
| `probeUrl` | `https://www.gstatic.com/generate_204` | 健康检查地址 |
| `pollIntervalMs` | `2000` | 重读代理目标的周期；`0` 表示只在设置变更时重装 |
| `probeIntervalMs` | `5000` | 健康检查周期；`0` 表示关闭探测 |
| `probeTimeoutMs` | `2500` | 单次健康检查超时 |

---

## 开发

### 模块结构

| 文件 | 职责 |
| --- | --- |
| `lib/index.js` | Cordis 入口：配置 schema、目标读取、生命周期 |
| `lib/engine.js` | 轮询 / 探测 / 重装策略的状态机 |
| `lib/plan.js` | 由配置 + 代理目标推导出要发布的策略 |
| `lib/bypass.js` | 组装 `no_proxy`（模型直连、回环、应急名单） |
| `lib/probe.js` | 经代理做健康检查 |
| `lib/system-proxy.js` | 读取 Windows 系统代理与 `ProxyOverride` |
| `lib/settings.js` | 配置归一化与校验 |
| `lib/client.js` | 设置页「出站代理」表单（Web 端） |
| `scripts/install.ps1`、`scripts/install.sh` | 旧 profile（不由 pnpm 管理）的 legacy 安装 / 修复脚本，仅升级、卸载场景使用 |
| `test/` | 单元测试（配置、策略、注册表解析、引擎） |

### 测试

```powershell
node --test          # 44 个用例（Node 22+ 自动发现 test/*.test.mjs）
npm run check        # 全部 lib 文件的语法检查
```

### 如何让插件进市场

插件市场（`dshmarket`）的目录来自 [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) 生成的 `plugins.json`。要收录：

1. fork [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)；
2. 把本仓库的 `market/data-plugins-shu-224224__dsh-outbound.yml` 复制为上游的 `data/plugins/shu-224224__dsh-outbound.yml`；
3. 提 PR（一个 PR 最多 3 条，不要手动改 README——它由脚本生成）。

---

## 许可

[MIT](LICENSE)

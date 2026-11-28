<!-- markdownlint-disable MD033 MD041 -->

<p align="center">
  <a href="https://caddyserver.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/caddy-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/caddy-light.svg">
      <img src="assets/caddy-light.svg" alt="Caddy" width="550">
    </picture>
  </a>
</p>

<h3 align="center">EasyCaddy — 集成精选插件的 Caddy 非官方构建</h3>

<p align="center">
  <a href="https://github.com/MinimaxFlora/EasyCaddy/actions/workflows/build.yml"><img src="https://github.com/MinimaxFlora/EasyCaddy/actions/workflows/build.yml/badge.svg?branch=master" alt="构建状态"></a>
  <a href="https://img.shields.io/github/v/release/MinimaxFlora/EasyCaddy"><img src="https://img.shields.io/github/v/release/MinimaxFlora/EasyCaddy" alt="最新版本"></a>
  <a href="https://caddy.tatalvpai.vip"><img src="https://img.shields.io/badge/APT-caddy.tatalvpai.vip-3d6b50" alt="APT 软件源"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README_ZH.md">简体中文</a> ·
  <a href="README_JA.md">日本語</a> ·
  <a href="README_KR.md">한국어</a>
</p>

<p align="center">
  <a href="#项目特点">项目特点</a> ·
  <a href="#安装">安装</a> ·
  <a href="#内置模块">内置模块</a> ·
  <a href="#支持的架构">架构</a> ·
  <a href="#构建与发布">构建</a> ·
  <a href="#安全与可信性">安全</a>
</p>

> **非官方发行版。** EasyCaddy 是独立维护的第三方构建，与 Caddy 项目没有隶属、赞助或背书关系。Caddy 名称及徽标归其各自权利人所有。

EasyCaddy 基于上游 [Caddy](https://github.com/caddyserver/caddy) 官方源码，集成一组经过筛选的第三方模块，编译后重新打包为 Debian `.deb` 软件包，并通过签名 APT 仓库发布：

**[https://caddy.tatalvpai.vip](https://caddy.tatalvpai.vip)**

项目希望把常用的 Caddy 扩展模块整理成一个开箱即用、版本可追溯、安装和升级方便的软件包，让用户无需自行编译 Caddy。

## 项目特点

- **跟随上游：** 基于 Caddy 官方稳定版 Release Tag 构建，不维护 Caddy 核心分支。
- **版本锁定：** 插件版本统一记录在 [`config/plugins.lock.json`](config/plugins.lock.json)，不使用不确定的浮动分支。
- **多架构构建：** 提供 8 种 Linux 架构的二进制文件和 Debian 软件包。
- **APT 分发：** 提供 GPG 签名的软件源、软件包索引和自动安装脚本。
- **构建可追溯：** Release 附带 SHA-256 校验和、构建信息、插件锁文件、工具链信息、架构矩阵及 CycloneDX SBOM。
- **自动维护：** 每周一检查上游是否发布新稳定版本，同时支持手动指定版本构建。
- **规范打包：** 以对应版本的官方 Debian 软件包为基础，替换定制二进制并应用项目维护的打包修复。

## 安装

### 一键安装

适用于受支持的 Debian / Ubuntu 系统：

```bash
curl -fsSL https://caddy.tatalvpai.vip/install.sh | sudo bash
```

安装脚本会依次完成：

1. 检查操作系统和 Debian 软件包架构。
2. 下载 APT 公钥，并校验完整 GPG 指纹。
3. 添加 EasyCaddy APT 软件源和软件包优先级规则。
4. 检测并禁用官方 Caddy APT 软件源，避免同版本软件包来源冲突。
5. 安装或重新安装 Caddy，检查预期模块、验证现有 Caddyfile，并尝试启动 systemd 服务。

只检查安装流程、不实际修改系统：

```bash
curl -fsSL https://caddy.tatalvpai.vip/install.sh | sudo bash -s -- --dry-run
```

### 手动配置 APT

如果希望自行配置软件源：

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg

curl -fsSL https://caddy.tatalvpai.vip/public.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/easycaddy-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/easycaddy-archive-keyring.gpg] https://caddy.tatalvpai.vip/ ./" \
  | sudo tee /etc/apt/sources.list.d/easycaddy.list

printf 'Package: caddy\nPin: origin "caddy.tatalvpai.vip"\nPin-Priority: 1001\n' \
  | sudo tee /etc/apt/preferences.d/easycaddy

sudo chmod 0644 /usr/share/keyrings/easycaddy-archive-keyring.gpg
sudo chmod 0644 /etc/apt/sources.list.d/easycaddy.list
sudo apt update
sudo apt install --reinstall caddy
```

在信任公钥之前，请通过可信渠道核对完整指纹：

```bash
curl -fsSL https://caddy.tatalvpai.vip/public.key | gpg --show-keys
```

预期指纹：

```text
5D07 1390 261F C2DE BE57  7C7B 129D C816 26FF 07EE
EasyCaddy Repository <easycaddy@users.noreply.github.com>
```

EasyCaddy 的软件包名称和版本号与上游 Caddy 保持一致。因此，如果系统已经安装了相同版本，普通的 `apt install caddy` 可能会提示软件包已是最新版本。`--reinstall` 可以强制 APT 从已配置并优先选择的 EasyCaddy 软件源重新安装。

> **注意：不要同时启用官方 Caddy APT 软件源。** 两个仓库发布的软件包名称和版本号相同，可能导致 APT 选择错误的软件包来源。自动安装脚本会检测并禁用官方 Caddy 软件源；手动配置时，请自行禁用官方源并保留 EasyCaddy 的 pin 规则。

### 验证安装

```bash
caddy version
caddy list-modules
```

快速检查额外模块：

```bash
caddy list-modules | grep -E 'dns.providers|rate_limit|security|layer4|dynamic_dns|webdav|cache|geoip2|cloudflare'
```

### 更新升级

```bash
sudo apt update
sudo apt install --only-upgrade caddy
apt-cache policy caddy
```

**不要使用 `caddy upgrade`。** 该命令会下载上游官方二进制，可能覆盖 EasyCaddy 当前的定制二进制，导致额外模块丢失。请始终通过 APT 更新软件包。

APT 网站保留最近 3 个版本。更早版本的软件包仍可从对应的 [GitHub Release](https://github.com/MinimaxFlora/EasyCaddy/releases) 下载。

## 内置模块

模块集合经过筛选，具体版本和元数据统一维护在 [`config/plugins.lock.json`](config/plugins.lock.json)。

| 模块 | 主要功能 |
| --- | --- |
| [caddy-dns/cloudflare](https://github.com/caddy-dns/cloudflare) | Cloudflare DNS-01 DNS 验证 |
| [caddy-dns/alidns](https://github.com/caddy-dns/alidns) | 阿里云 DNS-01 DNS 验证 |
| [caddy-dns/tencentcloud](https://github.com/caddy-dns/tencentcloud) | 腾讯云 DNSPod DNS-01 验证 |
| [mholt/caddy-ratelimit](https://github.com/mholt/caddy-ratelimit) | HTTP 请求限流 |
| [greenpau/caddy-security](https://github.com/greenpau/caddy-security) | 身份认证、访问控制、MFA、OAuth/OIDC 门户 |
| [mholt/caddy-l4](https://github.com/mholt/caddy-l4) | TCP/UDP 四层代理、SNI 路由 |
| [mholt/caddy-dynamicdns](https://github.com/mholt/caddy-dynamicdns) | 动态 DNS 更新 |
| [mholt/caddy-webdav](https://github.com/mholt/caddy-webdav) | WebDAV 文件服务 |
| [caddyserver/cache-handler](https://github.com/caddyserver/cache-handler) | HTTP 响应缓存 |
| [zhangjiayin/caddy-geoip2](https://github.com/zhangjiayin/caddy-geoip2) | 基于 GeoIP2 的匹配器 |
| [WeidiDeng/caddy-cloudflare-ip](https://github.com/WeidiDeng/caddy-cloudflare-ip) | 从 Cloudflare 请求头恢复客户端真实 IP |

插件锁文件记录每个模块的版本、用途、上游地址、许可证、维护状态、Caddy 兼容性说明和 CI 冒烟测试模块。CI 会检查最终二进制是否包含预期模块。

部分模块需要额外配置或数据文件。例如，`caddy-geoip2` 需要自行准备 MaxMind GeoIP2 / GeoLite2 数据库；DNS Provider 需要配置对应云厂商的 API 凭据。启用前请阅读各模块上游文档。

## 支持的架构

EasyCaddy 构建以下 Linux 平台：

| 架构 | Release 下载 | APT 软件源 |
| --- | :---: | :---: |
| x86-64（`amd64`） | ✓ | ✓ |
| ARM64（`arm64`） | ✓ | ✓ |
| ARMv7（`armv7`） | ✓ | ✓ |
| ARMv6（`armv6`） | ✓ | — |
| ARMv5（`armv5`） | ✓ | ✓ |
| PowerPC 64 位小端（`ppc64le`） | ✓ | ✓ |
| RISC-V 64 位（`riscv64`） | ✓ | ✓ |
| IBM Z（`s390x`） | ✓ | ✓ |

**为什么 ARMv6 不提供 APT？** 上游 Debian 软件包元数据将 ARMv6 和 ARMv7 都标记为 `armhf`。同一个 APT 索引无法安全区分包名、版本号和 Debian 架构完全相同的两个软件包。因此 ARMv6 的 `.deb` 和 `.tar.gz` 仅作为 GitHub Release 资产提供；APT 中的 `armhf` 软件包对应 ARMv7 构建。

### 兼容性状态

项目明确区分运行时验证和交叉编译：

- **已完成运行时验证：** Debian GNU/Linux 13 / `amd64`，验证范围包括 APT 安装、软件包重新安装、模块加载、systemd 启动和 HTTP 冒烟测试。
- **已完成构建与打包检查：** GitHub Actions 使用的 Ubuntu 26.04 环境。
- **尚未完成运行时验证：** 其他所有架构，以及其他 Debian / Ubuntu 发行版。

详细记录见 [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md)。交叉编译成功不代表已经在对应硬件上完成运行测试。

## 构建与发布

项目使用 GitHub Actions 自动构建和发布。

1. 工作流解析 Caddy 上游最新稳定版 Release，或使用 `workflow_dispatch` 指定的版本 Tag。
2. 从 [`config/build-matrix.json`](config/build-matrix.json) 读取架构构建矩阵。
3. 使用 [`xcaddy`](https://github.com/caddyserver/xcaddy)，按 `config/plugins.lock.json` 中锁定的版本编译 Caddy。
4. 打包脚本下载对应版本的官方 Caddy `.deb`，校验上游 SHA-512，替换 Caddy 二进制，应用 Debian 打包修复并重新生成软件包。
5. CI 检查软件包内容、预期模块、示例 Caddyfile，并执行可用的打包质量检查。
6. Release 发布 Debian 软件包、独立 tarball、SHA-256 校验和、构建信息、插件/工具链/架构配置及 CycloneDX SBOM。
7. APT 发布任务生成软件包索引、签名仓库元数据，并部署到 GitHub Pages。

### 手动触发构建

进入 **Actions → Build Caddy with plugins → Run workflow**。

可设置的参数：

- `upstream_version`：指定上游稳定版 Tag，例如 `v2.11.9`。留空则自动获取最新稳定版。
- `force`：强制重新构建并覆盖同名 Release。

自动任务每周一 UTC 03:00 执行。如果对应版本的 Release 已存在，工作流会跳过构建；手动运行并启用 `force` 后才会重建。

### 仓库结构

```text
config/
  build-matrix.json       Linux 架构矩阵与 APT 架构策略
  plugins.lock.json       插件版本锁定及元数据
  toolchain.json          Go、xcaddy、Syft 工具链版本

.github/
  workflows/
    build.yml             构建、Release 与 Pages 部署
    ci.yml                Pull Request 质量检查
  scripts/
    make-deb.sh           基于官方 Debian 包重新打包
    make-apt-repo.sh      生成并签名 APT 软件源
    ci/                   构建、打包、配置和站点检查

pages/
  index.html              项目网站
  install.sh              安装脚本
  uninstall.sh            卸载与恢复脚本
  diagnose.sh             只读诊断脚本
  assets/                 网站样式、脚本、图标和图片

assets/                   README 徽标资源
docs/                     兼容性与审计说明
README.md                 英文说明
README_ZH.md              简体中文说明
README_JA.md              日文说明
README_KR.md              韩文说明
```

## 安全与可信性

### APT 仓库签名

APT 仓库元数据由 EasyCaddy 专用 GPG 密钥签名。安装脚本会在添加软件源之前校验下载公钥的完整指纹。

- [公开 GPG 公钥](https://caddy.tatalvpai.vip/public.key)
- [APT 软件源](https://caddy.tatalvpai.vip)

不要仅因为公钥通过 HTTPS 下载就直接信任它。请通过可信的独立渠道核对指纹。

### 构建来源与依赖清单

GitHub Release 附带 SHA-256 校验和、构建信息、准确的插件锁文件、工具链和架构配置，以及 amd64 二进制的 CycloneDX SBOM，方便检查构建产物和依赖来源。

### 安装、卸载与恢复

安装脚本会备份它修改的文件，并支持 `--dry-run` 预览。卸载脚本会删除 EasyCaddy APT 软件源、pin 和 keyring；存在安装备份时，会尝试恢复原始软件源文件。

默认卸载只移除软件包，不会清除 Caddy 配置、证书、日志和站点数据。清理配置属于显式破坏性操作，必须同时指定 `--purge` 和 `--yes`。

默认卸载：

```bash
curl -fsSL https://caddy.tatalvpai.vip/uninstall.sh | sudo bash
```

保留 Caddy 软件包，仅移除 EasyCaddy APT 配置：

```bash
curl -fsSL https://caddy.tatalvpai.vip/uninstall.sh | sudo bash -s -- --keep-package
```

预览卸载操作：

```bash
curl -fsSL https://caddy.tatalvpai.vip/uninstall.sh | sudo bash -s -- --dry-run
```

### 只读诊断

遇到安装失败或服务无法启动时，可以运行：

```bash
curl -fsSL https://caddy.tatalvpai.vip/diagnose.sh | sudo bash
```

诊断脚本会输出系统和软件包信息、APT 软件源及 pin、已加载模块、Caddyfile 校验结果、systemd 状态和近期日志，不会修改系统。公开分享诊断结果前，请检查其中是否包含敏感日志或配置内容。

## 已知限制

- EasyCaddy 是非官方第三方构建，不提供任何担保。生产环境使用前，请先在自己的环境中验证。
- 插件版本能够编译和加载，不代表所有插件功能组合都经过完整测试。
- 目前只有 Debian 13 amd64 完成文档所述的运行时验证；其他目标仅完成交叉编译和打包，不宣称已通过运行测试。
- GeoIP2 功能需要自行提供并维护数据库。
- Security 门户模块会增加依赖、二进制体积和构建时间。
- Cloudflare Real IP 模块在锁文件中标记为低活跃维护状态。保留它是因为其能够通过当前 Caddy 版本的编译和加载检查；正式依赖前请自行评估维护风险。
- 不同工具链和构建环境可能导致 Go 二进制无法逐字节复现。项目提供 Release 校验和及构建元数据供核验。

## 参与贡献

欢迎提交 Bug、插件需求、文档改进和 Pull Request。

提交修改前请注意：

1. 阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)。
2. 修改插件时同步更新 `config/plugins.lock.json`，并检查 `THIRD_PARTY_NOTICES.md`。
3. 架构和兼容性说明应与 `config/build-matrix.json`、`docs/COMPATIBILITY.md` 保持一致。
4. 尽可能运行相关本地检查，并在 PR 中说明实际测试范围。

相关链接：

- [Caddy 官方文档](https://caddyserver.com/docs/)
- [Caddy 上游源码](https://github.com/caddyserver/caddy)
- [EasyCaddy Releases](https://github.com/MinimaxFlora/EasyCaddy/releases)
- [APT 软件源](https://caddy.tatalvpai.vip)
- [兼容性记录](docs/COMPATIBILITY.md)
- [安全策略](SECURITY.md)
- [支持说明](SUPPORT.md)
- [第三方许可证声明](THIRD_PARTY_NOTICES.md)

## 许可证

EasyCaddy 仓库使用 [`LICENSE`](LICENSE) 中声明的许可证。第三方模块仍遵循各自的许可证，详见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

---

<p align="center">
  为希望让 Caddy 更强大的你而构建。
</p>

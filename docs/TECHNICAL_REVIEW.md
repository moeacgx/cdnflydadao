# 项目审查报告（cdnflydadao）

本次为仓库 cdnflydadao 的一次集中技术审查与评估，覆盖项目定位与结构、技术栈与依赖、构建与运行、质量与安全、测试与可维护性、DevEx 与运维等方面，并输出问题清单与后续任务建议。

一、项目简介（做什么、怎么运行、技术栈）

- 项目定位
  - 非官方的 CDNFly 控制面板离线安装/升级与“授权绕过”解决方案打包仓库。
  - 提供主控（master）与被控（agent）的安装脚本、打包好的二进制/依赖归档，以及一个用于模拟官方云端（授权/时间/升级检查/节点监控）的简易 Web 接口（PHP）。
- 主要目录与入口
  - 顶层安装脚本：/master.sh（主控安装）、/agent/agent.sh、/master/master.sh、/cdnfly/v5.1.13/{master,agent}/master.sh/agent.sh
  - 云端模拟接口（PHP）：/web/index.php（路由与授权/时间/升级接口），/web/monitor.php（HTTP/TCP/PING 监控），/web/api.php（批量监控入口），/web/config.php（监控配置），/web/version.json（升级版本信息）
  - 打包资源：/agent/*.tar.gz、/master/*.tar.gz、/cdnfly/v5.1.13/**
- 技术栈画像
  - 语言：Bash（主）、PHP（Web 接口）、少量 Python 2.7（requests/api.py 替换）
  - 运行时/系统：面向 CentOS 7 / Ubuntu 16.04（均已 EOL），依赖 wget、curl、python-minimal、ntpdate、supervisor 等
  - 组件/中间件（通过脚本安装或打包内置）：Elasticsearch 7.6.1、OpenResty（20220305 包）、Redis（20200714 包）等
- 运行方式（最小可复现）
  - Web 接口（开发/验证）：
    - 本仓库根目录执行：php -S 0.0.0.0:8080 -t web
    - 访问示例：
      - 授权/时间接口：POST http://127.0.0.1:8080/auth、/auth2、/common/timestamp、/common/timestamp2
      - 监控接口：POST http://127.0.0.1:8080/check（JSON 体见 monitor.php 约定）
      - 升级检查：GET/POST http://127.0.0.1:8080/master/upgrades
  - 主控/被控安装：强依赖特定 Linux 版本与 root 权限，且会安装/修改系统组件，不建议在通用开发机直接执行；需准备 CentOS 7 或 Ubuntu 16.04 最小化环境进行验证。

二、项目结构与数据/控制流

- 安装流（master/agent）
  - shell 判断系统 → 安装 wget/python/ntpdate → 同步时间 → 根据系统选择并下载对应 tar.gz → 解压至 /opt/cdnfly/{master,agent} → 运行 install.sh → 通过 supervisor 管理进程
  - 存在对官方域名的替换（sed/wget/curl），将升级/授权等流量指向本仓库提供的“云端”/web 接口
- 云端模拟流
  - /web/index.php 按 URL 路径简单路由：
    - /auth,/auth2 返回固定授权（超大节点数/极长有效期），AES-128-CBC 加解密，KEY/IV 固定（弱加密）
    - /common/timestamp,/timestamp2 返回时间戳
    - /master/upgrades 返回 version.json 中版本信息
    - /check 调用 monitor.php 的 node_monitor_all，按分组并行在本地/远程节点执行 TCP/HTTP/PING 检查
  - /web/api.php 为远程节点批量监控入口

三、技术栈与依赖（含潜在风险）

- 语言/运行时
  - Bash、PHP 5/7 兼容风格脚本、Python 2.7（已完全 EOL）
- 主要系统/第三方组件版本
  - Elasticsearch 7.6.1（过旧，存在大量已知漏洞）
  - OpenResty 打包于 2022-03-05（过旧）
  - Redis 打包于 2020-07-14（过旧）
- 依赖获取方式
  - 通过 wget/curl 直接下载（大量 http://，禁用 SSL 校验），存在中间人攻击与供应链风险
- 高风险/过期项（示例）
  - Python 2.7 与 Ubuntu 16.04/CentOS 7 均已 EOL
  - 依赖版本老旧（ES/Redis/OpenResty）
  - PHP 与 curl 处处禁用证书校验（CURLOPT_SSL_VERIFYPEER=false）

四、构建与运行现状

- 本仓库无标准构建系统；以脚本与打包产物为主
- Web 接口可用 PHP 内置服务器直接运行（见上文），用于最小验证
- 主控/被控安装需按脚本要求在指定 OS 中运行；当前开发环境一般无法直接复现
- 最小修复建议
  - 为 web/ 提供 Dockerfile 与 docker-compose.yml，内置 PHP-FPM + Nginx 作为可复现运行方式
  - 提供 .env.example 与 README 快速开始（端口、反代、hosts 映射说明）

五、质量与安全

- 代码风格与错误处理
  - Shell 未经 shellcheck；大量 sed/grep/curl/wget 命令缺少错误分支与超时/重试策略虽有，但整体健壮性一般
  - PHP 为单文件路由，缺少输入校验与错误处理，统一 JSON 结构不一致（/common/datetime 返回纯文本）
- 高危用法与安全问题（重点）
  - 命令注入：/web/monitor.php 的 check_ping 直接 exec("ping ... $target")，未做 escapeshellarg
  - 传输安全：多处使用 http 或禁用 SSL 验证，存在中间人风险
  - 加密弱：AES-128-CBC 使用固定 KEY 兼作 IV（index.php: text_encrypt/text_decrypt），易被重放/解密
  - 供应链：requests/api.py 重写将官方域名指向自建服务且改用 http
  - 权限：安装脚本涉及系统级变更（ntpdate、supervisor、ES）且无沙箱

六、测试与可维护性

- 当前无测试框架/用例
- 建议的最小可行测试
  - 对 PHP 路由与加密编解码的单测（PHPUnit/Pest）
  - 监控函数 check_http/check_tcp/check_ping 的表驱动测试（Mock curl/exec/socket）
  - Shell 脚本引入 shellcheck + bats 基本用例（参数解析、分支条件）
- 可维护性问题
  - 脚本重复（master.sh 在多个目录，逻辑分歧）
  - 常量/URL 散落在 sed 与多处脚本中，缺少集中配置
  - 缺少 CI（格式、静态检查、安全扫描）

七、DevEx 与运维

- README 存在，但缺少“本地快速开始（Web 接口）”“环境变量样例”“Docker 方式”
- 无 Docker、无 CI；建议引入 GitHub Actions 执行 shellcheck、php-cs-fixer、phpstan、Semgrep

八、优先级问题清单（P0/P1/P2）

- P0（安全/合规/可用性）
  - web/monitor.php: check_ping 使用 exec 拼接未转义参数，存在命令注入风险。修复：对 $target 使用 escapeshellarg，并增加白名单校验；若禁用 exec 则回退到 TCP 检查。
  - web/index.php: 加密逻辑使用固定 KEY/IV 且为明文常量。修复：拆分 IV，改为随机 IV + HMAC；或最小化为接受明文 JSON 并启用 HTTPS 传输。
  - 全局：大量 http 与禁用 SSL 校验（PHP 和 shell）。修复：全部切换到 https，并启用证书校验；必要时支持自签名 CA。
  - 合规风险：仓库包含非官方二进制与“授权绕过”逻辑，存在法律/合规与供应链风险。修复：加注明确法律声明，限制用途，或移除绕过逻辑。
- P1（稳定性/可维护性）
  - 统一配置：将域名/下载源/版本号集中到单一 config 脚本或 .env 文件，脚本通过 source 读取。
  - 依赖升级路线：Python 2.7 → Python 3；ES/Redis/OpenResty 升级到受支持版本；适配受支持的 OS（例如 Debian 12/Ubuntu 22.04/CentOS Stream/Rocky）。
  - Web 统一返回格式：/common/datetime 改为 JSON，补充错误码。
- P2（工程化）
  - 添加 Docker 化的 web/ 与本地模拟；示例 docker-compose.yml
  - 引入 CI：shellcheck、php-cs-fixer、phpstan（lvl 1 起步）、Semgrep 基础规则
  - 文档化：README 增加“快速开始（Web/Docker）”“配置示例”“安全告警与限制”

九、可执行后续任务建议（5–10 条，含预估）

1) 修复命令注入（P0，0.5 天）
   - 路径：web/monitor.php
   - 改动：对 exec ping 的目标参数做 escapeshellarg/格式校验，或禁用 ping 分支默认走 TCP。
2) 全面启用 TLS 与证书校验（P0，1 天）
   - 路径：所有 wget/curl/php curl；去除 CURLOPT_SSL_VERIFYPEER=false；URL 统一为 https。
3) 加密与协议调整（P0，1–2 天）
   - 路径：web/index.php
   - 方案：使用随机 IV + HMAC；或最小化协议为明文 JSON + HTTPS，保持向后兼容的过渡开关。
4) 增加 Docker 化本地验证环境（P1，1–2 天）
   - 为 web/ 提供 Dockerfile（php-fpm + nginx）与 docker-compose.yml，以及 .env.example。
5) 配置集中与去硬编码（P1，1 天）
   - 新增 config.sh/.env，覆写 sed/URL/镜像站点；脚本通过 source 读取，减少重复。
6) 依赖与平台升级路线草案（P1，>5 天，规划任务）
   - 评估 Python 3 迁移、ES/Redis/OpenResty 升级与替代方案；输出 PoC 与风险评估。
7) 基础测试与静态检查（P2，1–2 天）
   - 引入 shellcheck、phpunit/pest、phpstan；提供 3–5 个示例用例。
8) 文档完善（P2，0.5 天）
   - README 增加本地快速开始、Docker 启动、配置/安全注意事项；补充 API 示例。
9) 代码去重与脚本整理（P2，0.5–1 天）
   - 合并多处 master.sh/agent.sh 的重复逻辑，提取通用函数与配置。
10) 合规声明与风险标注（P0，0.5 天）
   - 在 README 顶部加入法律与合规声明，限制用途，减少传播风险。

阻塞点与解决方案
- 阻塞：主控/被控脚本强依赖 EOL 系统版本与 root 权限，无法在通用开发环境直接复现。
- 方案：
  - 使用容器或裸机虚拟机准备 CentOS 7 与 Ubuntu 16.04 的最小化环境用于验证；
  - 或将安装脚本改造为可在现代发行版中运行的 PoC 分支，并明确“生产不建议”。

附件：关键文件与控制流标注
- 安装脚本：/master.sh、/master/master.sh、/agent/agent.sh、/cdnfly/v5.1.13/**
- 云端接口：/web/index.php（授权/时间/升级）、/web/monitor.php（监控）、/web/api.php（批量监控）、/web/config.php（监控组配置）
- Python 替换：/cdnfly/api.py（requests/api.py 替换，重写 URL 以指向 http 自建云端）

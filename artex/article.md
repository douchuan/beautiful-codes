# ARTEX 应对策略 (译文)

自2026年7月发布以来，AI驱动渗透测试框架**ARTEX**已被大量威胁行为者滥用，用于加速网络侦察、凭据爆破、Web应用漏洞利用等攻击流程。

过去数周，微软披露多起利用ARTEX的攻击活动：攻击者借助该工具在公开代码仓库搜寻泄露密钥、实施供应链入侵、扫描互联网暴露系统寻找可利用点。这些事件充分展现威胁团伙如何利用ARTEX实现攻击链全流程自动化。攻击者设定攻击范围与目标后，ARTEX的AI智能体会生成可校验的攻击目标，拆解各阶段战术步骤，调用工具对目标发起攻击，构建知识图谱记录探测到的资产与执行结果，最后向攻击者输出报告。根据攻击者配置以及目标防御水平不同，ARTEX可在短短数分钟完成从侦察到获取目标组织高权限持久访问的完整链路。

> **重要提示：ARTEX本身并未创造全新攻击技术，它调用大量已成熟的传统渗透测试工具与攻击手法**
> 虽然ARTEX通信会携带所调用工具的部分特征，但攻击者可以随意篡改源IP、User‑Agent等网络指标，以此绕过静态特征、简单签名类检测规则。
> 识别ARTEX最稳定有效的信号来自**行为特征**：
> - 短时间内爆发海量请求
> - 高速重试同类攻击手段，失败后立刻切换下一阶段动作
>
> 整体完全是**机器级执行速度，区别于人工攻击者操作节奏**

本文完整拆解ARTEX框架，包含架构、能力，同时给出网络、系统层面攻击痕迹识别方法。微软Defender全系列产品可对ARTEX驱动攻击进行检测、阻断。安全防御团队可依照文中建议，缩减互联网暴露面、加固账号密钥、限制横向移动路径，降低ARTEX及同类自主AI攻击带来的风险。微软同时建议客户开启Microsoft Defender XDR的**自动攻击阻断**功能，在攻击发生时隔离受感染设备。

为帮助防御方跟上机器级攻击速度，**Microsoft Perception**可以协同红队、蓝队、绿队智能体，自动发现可利用弱点、调查威胁、修复风险，全部关键操作由安全团队人工审批。随着威胁方越来越多地使用AI，微软发布本篇文档，帮助防护系统、密钥、身份凭证与网络，抵御AI辅助网络攻击。

## ARTEX：公开可用的AI驱动进攻安全框架

ARTEX全称“AI自主渗透测试系统”，是一套AI驱动的渗透测试平台。后端基于Go语言开发，协调多个大语言模型（LLM）智能体；几乎无需人工介入，即可完成攻击全链路：攻击面侦察、漏洞探测、漏洞利用、结果验证、生成报告。内置Next.js Web前端界面，后端存储采用PostgreSQL数据库。

ARTEX核心定位是Web应用渗透测试工具，内置的攻击知识库重点覆盖HTTP应用与API漏洞：
- SQL注入
- 服务端模板注入SSTI
- XML外部实体注入XXE
- 文件上传漏洞
- 认证绕过
- 不安全直接对象引用（IDOR）

ARTEX智能体同时支持通用网络侦察、凭据爆破。获取初始访问权限后，还可通过交互式Shell在网络内横向移动。**默认情况下，ARTEX不会对自身恶意行为做任何混淆处理**。

## AI智能体架构
ARTEX采用多智能体分工模式:
- 攻击者定义目标范围
- **目标智能体（Goals agent）** 将整体任务拆解成一系列可验证子目标
- **规划智能体（Planner agent）** 持续读取知识图谱（存储已发现资产、漏洞信息），输出简短攻击指令“意图（intents）”
- **工作智能体（Worker agents）** 认领指令，调用真实Shell和渗透工具执行攻击
- **报告智能体（Reporter agent）** 输出确认漏洞，附带复现步骤与POC验证代码

执行结果、新资产、确认漏洞全部回写到知识图谱。知识图谱一旦更新就会唤醒规划智能体，继续下达下一步行动。循环往复，直到全部目标达成，或是到达任务时间/步骤上限。

> 架构流程图说明：攻击者设定目标范围 → 目标智能体拆解目标 → 规划智能体输出攻击意图 → 工作智能体调用工具执行；所有结果写入知识图谱；满足停止条件后，报告智能体输出结果并回传给攻击者。

攻击者可配置ARTEX对接几乎任意大模型：前沿闭源大模型、开源权重模型，甚至经过篡改移除安全护栏、人工微调后的模型。因此ARTEX攻击流量不受单一厂商安全管控约束，也无法依靠某一家大模型服务商遥测数据来发现攻击行为。

框架还有可选的模型池切换功能：当某个大模型因配额耗尽、密钥无效、限流、报错而不可用时，自动切换备选模型；支持自定义优先级、冷却时间，保障长时间攻击任务可以跨多个服务商、多个API密钥持续运行。

## 能力特性
ARTEX智能体通过调用工具完成攻击意图。攻击者还可以自行追加任意工具；框架预装工具集构成它的基础能力，覆盖:

- 网络侦察
- Web应用测绘
- WebShell上传
- 浏览器自动化攻击

### 内置基础工具
- nmap：网络发现与端口扫描，识别主机、开放服务及其版本
- nc(netcat)：通用网络工具，建立TCP/UDP连接、端口监听、原始数据传输
- telnet：基础TCP交互客户端，探测文本类网络服务
- whois：域名、IP注册信息查询
- dig：DNS诊断工具
- curl：HTTP命令行客户端，构造请求，解析头部、鉴权、API返回内容
- wget：网页下载工具
- Playwright+Chromium：浏览器自动化，驱动真实Chromium浏览器，完整操控HTTP交互
- node：JavaScript运行时
- python3：通用脚本运行环境
- git：拉取、审查代码仓库与提交历史
- ripgrep：高速递归文本检索，匹配字符串、正则模式
- jq：命令行JSON处理器，过滤、转换API结构化输出

### 攻击者经常额外加装的扩展攻击工具
- sqlmap：检测利用SQL注入漏洞
- hydra：多协议并行密码爆破工具
- medusa：模块化网络登录爆破，针对各类服务做认证测试
- ncrack：Nmap生态高速远程服务密码测试
- nuclei：模板驱动漏洞扫描，检测各类配置缺陷、已知漏洞
- nikto：Web服务器扫描，扫描危险文件、老旧组件、错误配置
- gobuster：字典爆破Web目录、DNS子域名、虚拟主机
- ffuf：Web模糊测试，对路径、参数、Header、主机名做替换爆破
- Msfconsole(Metasploit)：漏洞利用框架，集成漏洞模块、载荷、后渗透能力
- john（John the Ripper）：离线哈希密码破解
- hashcat：GPU加速离线密码恢复

结合可用工具与攻击者设定目标，ARTEX可执行非常丰富的动作。截至2026‑11微软观测到的攻击能力如下：

#### 网络侦察
- 端口与服务扫描
- DNS枚举探测
- HTTP探测、页面内容爬取
- 导入外部资产扫描平台输出资产清单

#### Web应用侦察
- 拉取JS包、SourceMap、配置文件、API文档，提取后端路由
- 无头浏览器爬虫（支持模拟登录态）
- 枚举REST、WebSocket、SSE服务推送接口

#### Web应用漏洞利用
- 公开软件已知漏洞利用
- 认证绕过（未签名Token、篡改OAuth回调）
- SQL注入、SSTI、XXE注入
- 文件上传漏洞、不安全直接对象引用IDOR

#### 凭据攻击
- 弱密码测试、密码喷洒、暴力猜解
- 滥用账号找回流程

#### 持久化
- 上传WebShell

#### 凭据窃取
- 读取.env、配置文件、私钥、/etc/shadow获取密钥
- 数据库dump导出
- Kerberoasting攻击（榨取Kerberos票据）

#### 横向移动
- 窃取凭据后复用凭证跨主机访问

#### 云身份滥用
- 使用窃取的账号凭证登录云平台
- 梳理云权限
- Microsoft Graph接口侦察
- 添加应用凭据维持持久访问
- 分配高权限角色实现权限提升
- 读取云密钥管理服务内密钥、令牌

## 识别ARTEX网络活动
ARTEX不会创造新攻击技术，但它融合人工攻击者灵活的攻击链路与恶意软件的高速精准。检测难点在于区分：

- 人工操作
- 普通自动化工具
- ARTEX这类AI自主框架产生的流量

防御人员可重点关注三类证据：

1. **行为模式（最可靠信号）：机器速度爆发式活动**
ARTEX多个工作智能体可并行工作，反复重试战术直到成功或者超时。攻陷主机/拿到凭据后，会立刻高速开启下一阶段攻击。人工攻击者在各攻击阶段之间会存在思考、操作间隔；而AI框架几乎无停顿。该行为特征也适用于其他同类AI进攻框架。

2. **短时间内单源IP产生大量异常流量**
ARTEX默认不做流量混淆，短时间爆发大量请求，是自动化攻击重要线索。

3. **少量流量会携带框架特有User‑Agent，但极易被攻击者篡改绕过静态规则**

| 类型 | 值 | 说明 |
|---|---|---|
| User‑Agent | `artex‑enrich/*` | 对新发现Web资产发起简短GET请求；不跟随重定向，仅读取页面标题就断开连接 |
| User‑Agent | `norma/*` | ARTEX内置网页抓取工具直接发起请求时使用，区别于Shell调用curl/wget |

**诱捕防御手段建议**：部署蜜罐、诱饵、陷阱服务（Tarpit）、虚假成功结果，把AI攻击流量引向虚假目标。例如Microsoft Sentinel欺骗组件，给智能体提供看起来有价值但无实际意义的目标；陷阱服务消耗攻击者算力与时间；伪造攻击成功结果可以误导AI智能体终止攻击。蜜标（Honeytoken）可以提前预警AI劫持算力行为。微软测试表明，这类手段可有效减少流向真实业务资产的攻击流量，产出高置信度溯源线索。

## 识别ARTEX系统侧活动
获取初始权限后，ARTEX经常调用系统自带高危工具（certutil、curl、wget、netcat）上传WebShell、植入远控RAT，建立持久访问。由于ARTEX默认不混淆行为，传统失陷检测手段依然有效，重点观测以下现象：
1. Web服务进程（w3wp.exe、php‑fpm、httpd、apache2、Java应用服务器）生成启动sh/bash/cmd.exe/PowerShell子进程
2. Web可访问目录、上传目录出现新增/被篡改脚本文件（php/jsp/jspx/asp/aspx/ashx）；包括数据库进程修改日志路径向Web目录写入WebShell
3. 出现一批名称自增、生命周期很短的WebShell；AI不断修正错误直到命令正常执行
4. 高频读取`/etc/shadow`、`.env`、私钥、云凭据配置文件；大批量导出数据库
5. 反向Shell；服务器向外请求webhook、文件分享站点下发脚本、回传命令执行结果
6. 系统内同时运行2‑3条攻击链；就算部分路径被阻断，还会持续尝试新攻击路径

## 缓解与防护指南

> ARTEX没有创造新攻击技术，只是以机器速度批量执行传统渗透工具。防护核心思路：
> - 在扫描发现漏洞前减少暴露面
> - 抑制请求爆发
> - 保护密钥凭据
> - 攻击发生后自动遏制入侵

### 缩减互联网暴露面
1. 使用**Microsoft Defender外部攻击面管理**清点所有公网主机、网站服务（包含未知影子资产）；配合**Defender漏洞管理**优先修复那些可以通向敏感数据、高权限身份的互联网暴露资产。ARTEX第一步就是端口扫描与Web目录枚举，所有对外暴露资产都会成为它的目标。
2. Web应用与API防护：WAF由检测模式切换为防护模式，拦截SQL注入等攻击，而不是仅做日志记录；开启网关层速率限制、机器人防护，限制单客户端短时间最大请求数。Azure API管理服务遵循OWASP API Top10，强制鉴权、对象级授权、限流。ARTEX会发送数百次请求探测可用路径，抓取API文档寻找内部路由，测试注入、越权、认证绕过漏洞。

### 测绘、验证攻击路径
1. 提前测绘：利用安全暴露管理、云防御的攻击路径分析，找到通向核心资产的收敛瓶颈点，评估入侵爆炸半径；对核心资产做分类标记；使用高级狩猎查询企业暴露图，模拟攻击者视角看资产连通关系。ARTEX本身就会构建知识图谱记录资产漏洞，我方提前测绘就能预判它下一步行动路径。
2. 在合规前提下定期红队演练，补充漏洞扫描的不足；Azure环境渗透测试必须遵守微软授权测试规则，禁止无节制自动化扫描，禁止使用不属于己方的密钥。ARTEX会扫描公开代码仓库盗取密钥，演练前要明确测试人员如何处理外部泄露凭据。
3. 引入Microsoft Perception Recon智能体：读取Azure资源、Entra ID身份权限关系，识别横向移动、权限提升路径。该模块只做只读分析，需要配合授权渗透测试验证真实可利用攻击链。

### Web服务器加固
1. 所有公网服务器部署端点防护，Linux服务器启用Defender for Servers；开启防篡改；非微软杀毒环境Windows设备打开EDR阻断模式；Exchange服务器启用「阻止服务器创建WebShell」攻击面缩减规则。
2. 严格限制Web服务器出站访问，仅放行业务必需目标；防火墙启用威胁情报过滤；在Defender终端中封禁已知恶意IP、域名。ARTEX会调用curl、netcat下载远控木马，使用webhook回传命令输出。

### 账号与登录安全
1. 全部用户启用条件访问策略，强制MFA多因素认证；管理员启用抗钓鱼MFA；禁用老旧协议；推广无密码抗钓鱼登录；启用Entra ID风险策略，中高风险登录要求MFA或者直接阻断。来自威胁基础设施IP会触发“已确认威胁行为者IP”高风险告警。
2. 服务主体（Service Principal）配置工作负载身份条件访问，阻断异常位置、高风险登录；工作负载身份风险检测可以识别GitHub泄露凭据带来的异常登录。
3. 禁用弱口令，开启Entra密码保护（部署到本地AD），配置智能锁定。微软观测Storm‑0940使用ARTEX单次活动产生151000次登录失败，峰值每分钟2900次失败。

### 保护应用密钥与权限
1. 禁止代码硬编码密钥；泄露密钥立刻轮换；尽量托管身份替代密钥；代码库开启密钥推送保护；虚拟机、云平台开启密钥扫描；任何在代码、配置文件（.env）中发现的密钥全部作废替换。微软观测案例中AI智能体从GitHub搜到客户端密钥到窃取Azure密钥保管库数据，全程仅耗时5分钟。
2. 管控应用注册、用户授权、高权限角色：限制可注册应用的人员；限制普通用户不能给未验证应用授予宽泛权限；使用Defender for Cloud Apps应用治理审计应用数据访问；特权身份管理PIM启用限时角色激活；持续监控应用凭据变更、角色分配。Storm‑0940攻击中，ARTEX会给应用新增凭据，甚至应用自行给自己分配全局管理员角色。

### 云资源与数据防护
1. 最小权限RBAC：服务主体、托管身份只分配业务必须权限；防范XXE/SSRF读取实例元数据拿到角色凭据后横向扩散。ARTEX可解析窃取凭据的全部权限，曾利用XXE读取云元数据获取凭证，并利用被攻陷OAuth应用在Azure虚拟机执行脚本。
2. 加固密钥保管库、存储账号：关闭存储账号共享密钥认证，阻止Blob匿名读取；App Service发布禁用基础认证；Foundry工具禁用本地认证仅允许Entra登录；开启Defender for Key Vault、Storage、Resource Manager、App Service、关系数据库、AI威胁防护。ARTEX拿到凭据后会通过Kudu云管理接口执行命令，重点瞄准AI服务密钥。

### 限制横向移动，开启自动攻击阻断
1. 域控制器部署Defender for Identity传感器，覆盖AD凭据窃取、侦察行为告警。
2. 消除可复用静态密码：使用组托管服务账号；Windows LAPS自动轮换本地管理员密码，避免一台失陷后密码全网复用；云防御开启JIT即时访问，RDP、SSH管理端口按需开启。ARTEX拿到密码后会利用SSH、WinRM做横向移动。
3. **开启自动攻击阻断、自动调查响应**。Storm‑0940事件观测：从初始探测到拿到特权访问，整个过程不足3小时。

## Microsoft Defender检测告警
> 注意：下面告警也可能由非ARTEX的其他威胁触发，不能单独作为判定依据。

### Microsoft Defender杀毒
行为检测：`Behavior:Win64/ArtexAI`

### Defender for Endpoint（终端检测）
**执行类告警**
后台进程启动、可疑文件释放执行、可疑文件流入、隐藏文件运行、网络服务启动可疑进程、管道命令、可写目录启动程序、可疑脚本、Web PHP进程拉起Shell、可疑Shell命令执行。

**持久化**
Web服务器可能被攻陷、可疑Cron任务创建。

**防御规避**
文件添加可执行权限、混淆/反混淆、时间类规避、解码编码脚本、修改文件权限、路径删除。

**凭据访问**
敏感文件可疑访问。

**发现侦察**
可疑端口扫描。

**数据收集**
敏感数据文件枚举、文件拷贝、本机数据采集。

**横向移动**
RDP远程桌面会话。

**命令控制**
反向Shell、访问远程可疑服务、异常curl行为。

### Defender for Identity（身份检测）
Kerberoasting各类变体告警、DCSync域复制攻击、Kerberos/NTLM暴力破解、LDAP密码喷洒、账号枚举、敏感属性LDAP查询、SPN服务主体名枚举、随机UA恶意登录、服务主体密钥泄露、异常服务主体登录、异常Entra Graph查询等。

### Entra ID Protection身份风险检测
风险：确认威胁行为者IP、密码喷洒、泄露凭据、恶意IP、匿名IP、异常地理位置登录、陌生登录特征；
工作负载身份风险：泄露凭据、异常登录、服务主体异常活动、可疑/恶意应用。

### Defender XDR跨平台告警
单IP大量服务主体登录、OAuth应用疑似失陷、威胁情报IP访问Graph API、应用自行分配全局管理员角色、密码喷洒后账号被攻陷、异常OAuth设备码认证、来自国家级威胁基础设施登录。

### Defender for Cloud Apps云应用安全
服务主体新增角色、应用给自己分配高权限、可疑OAuth注册、异常邮件读取、异常Graph/SharePoint访问、来自异常ISP的OAuth活动、密码喷洒关联IP登录、大量登录失败；
应用治理告警：KeyVault大量读取失败、OAuth异常UA、异常Graph PowerShell查询、长期休眠OAuth突然访问ARM资源等；
行为指标：`MultipleFailedLoginAttempts`（多次登录失败）。

### Defender for Cloud云防护告警
KeyVault密钥异常列举查询、高操作量、异常应用访问密钥库；
存储账号：公网容器被发现、大量数据导出；
资源管理器：可疑IP执行ARM操作、可疑角色分配；
数据库：潜在SQL注入、暴力破解；
AI威胁防护：异常UA、Tor来源访问、AI资源异常调用、高风险初始访问操作。

### Microsoft Sentinel
密码喷洒针对Entra应用、畸形User‑Agent、源IP异常拒绝率、端口协议异常。

### Microsoft Security Copilot
嵌入Defender门户，支持事件总结、文件分析、身份分析、生成狩猎查询、事件报告，也可以独立部署，构建自定义AI智能体插件。

## 威胁狩猎
> ⚠️ 狩猎查询返回空不等于没有攻击，前提是你已经采集完整日志。

**必须采集的审计日志：**
1. Entra ID审计日志、登录日志（包含服务主体登录）输出至Log Analytics；
2. Microsoft Graph活动日志，记录应用调用Graph时User‑Agent；
3. Web服务器IIS日志、App Service诊断日志；
4. WAF防火墙访问与阻断日志。

### Microsoft Perception（AI安全助手）提示词
1. **调查ARTEX类自主AI入侵活动**
```
Investigate recent Defender XDR evidence of automated intrusion activity consistent with an agentic AI penetration testing framework such as ARTEX. Look for bursts of web requests, scanning, or failed sign‑ins from one source; web server processes that run shell commands or download tools such as curl, wget, or netcat; new script files in web folders; reads of credential and secret files; and service principal sign‑ins followed by credential changes, privileged role assignments, Microsoft Graph or Azure Resource Manager enumeration, or Key Vault and Storage access. Return prioritized findings with verdict, affected entities, timeline, supporting alerts and incidents, and evidence‑based next steps. Separate confirmed evidence from assumptions.
```

2. **ARTEX事件分诊提示**
```
Find and summarize recent Defender XDR alerts and incidents in which activity from the same source moves from one attack stage to the next within minutes, such as web application exploitation followed by web shell activity, credential access, or cloud identity abuse. Prioritize activity with user agents that contain artex‑enrich or norma. Return affected entities, timeline, supporting alerts and incidents, verdict, and evidence‑based next steps.
```

### Defender XDR高级Kusto狩猎查询

> 4 组查询：
> - Web服务短时间大量Shell调用
> - Web/数据库进程写入Web脚本
> - 批量读取密钥配置文件
> - 单IP短时间大量服务主体登录尝试。

#### 查询1：Web服务器进程5分钟内频繁拉起Shell与下载工具
```kusto
// Shells and download tools started by web or application server processes
let WebServerProcesses = dynamic(["w3wp.exe", "httpd", "apache2", "nginx", "lighttpd",
    "java", "node"]);
let ShellsAndTools = dynamic(["sh", "bash", "dash", "zsh", "cmd.exe", "powershell.exe",
    "pwsh", "pwsh.exe", "curl", "wget", "nc", "ncat", "certutil.exe", "python3", "perl"]);
DeviceProcessEvents
| where InitiatingProcessFileName in~ (WebServerProcesses)
    or InitiatingProcessFileName startswith "php"
| where FileName in~ (ShellsAndTools)
| summarize DistinctCommands = dcount(ProcessCommandLine), Tools = make_set(FileName, 20),
    SampleCommands = make_set(ProcessCommandLine, 25), FirstSeen = min(Timestamp),
    LastSeen = max(Timestamp)
    by DeviceId, DeviceName, InitiatingProcessFileName, bin(Timestamp, 5m)
| where DistinctCommands >= 10
| order by DistinctCommands desc
```

#### 查询2：Web/数据库进程向Web目录新建、修改脚本文件（WebShell）
```kusto
// Script files created or changed by web server or database server processes
let ScriptExtensions = dynamic(["php", "phtml", "jsp", "jspx", "asp", "aspx", "ashx",
    "asmx"]);
let WebServerProcesses = dynamic(["w3wp.exe", "httpd", "apache2", "nginx", "lighttpd",
    "java", "node"]);
let DatabaseProcesses = dynamic(["mysqld", "mariadbd", "postgres", "sqlservr",
    "sqlservr.exe"]);
DeviceFileEvents
| where ActionType in ("FileCreated", "FileModified", "FileRenamed")
| extend Extension = tolower(extract(@"\.([^.]+)$", 1, FileName))
| where Extension in (ScriptExtensions)
| where InitiatingProcessFileName in~ (WebServerProcesses)
    or InitiatingProcessFileName in~ (DatabaseProcesses)
    or InitiatingProcessFileName startswith "php"
| summarize Files = dcount(FileName), FileNames = make_set(FileName, 25),
    Folders = make_set(FolderPath, 10),
    DatabaseWrites = countif(InitiatingProcessFileName in~ (DatabaseProcesses))
    by DeviceId, DeviceName, InitiatingProcessFileName, bin(Timestamp, 10m)
| where DatabaseWrites > 0 or Files >= 3
| order by DatabaseWrites desc, Files desc
```

#### 查询3：10分钟内单次设备读取3种以上密钥/敏感配置文件
```kusto
// Commands that reference three or more kinds of credential and secret files
let SecretFiles = dynamic(["/etc/shadow", ".env", "id_rsa", "id_ecdsa", "id_ed25519",
    ".aws/credentials", ".azure/", ".kube/config", ".git‑credentials", ".pgpass",
    ".my.cnf", "wp‑config.php", "web.config", "appsettings.json"]);
DeviceProcessEvents
| where ProcessCommandLine has_any ("shadow", "env", "id_rsa", "id_ecdsa", "id_ed25519",
    "credentials", "azure", "kube", "pgpass", "cnf", "config", "appsettings")
| extend SecretFile = SecretFiles
| mv‑expand SecretFile to typeof(string)
| where ProcessCommandLine contains SecretFile
| summarize SecretFileTypes = dcount(SecretFile), SecretFilesSeen = make_set(SecretFile),
    SampleCommands = make_set(ProcessCommandLine, 20), FirstSeen = min(Timestamp)
    by DeviceId, DeviceName, AccountName, bin(Timestamp, 10m)
| where SecretFileTypes >= 3
| order by SecretFileTypes desc
```

#### 查询4：同一个IP一小时内对3个以上服务主体账号发起登录（含artex/norma UA）
```kusto
// Service principal sign‑ins for several applications from one IP address
EntraIdSpnSignInEvents
| where IsManagedIdentity == false
| summarize ServicePrincipals = dcount(ServicePrincipalId),
    SucceededFor = dcountif(ServicePrincipalId, ErrorCode == 0),
    FailedSignIns = countif(ErrorCode != 0),
    InvalidOrExpiredSecret = countif(ErrorCode in (7000215, 7000222)),
    ArtexUserAgent = countif(UserAgent has_any ("artex", "norma")),
    Applications = make_set(ServicePrincipalName, 20),
    Resources = make_set(ResourceDisplayName, 20), UserAgents = make_set(UserAgent, 10),
    FirstSeen = min(Timestamp), LastSeen = max(Timestamp)
    by IPAddress, bin(Timestamp, 1h)
| where (ServicePrincipals >= 3 and SucceededFor >= 1 and FailedSignIns >= 1)
    or ArtexUserAgent > 0
| order by ServicePrincipals desc
```

### Microsoft Sentinel查询
#### 查询A：机器速度Web请求爆发，匹配ARTEX默认User‑Agent
```kusto
// Requests per client IP per minute, with default ARTEX and tool user agents flagged
union isfuzzy=true
    (W3CIISLog
    | project TimeGenerated, LogSource = "IIS", ClientIP = cIP, Path = csUriStem,
        Status = tostring(scStatus), UserAgent = csUserAgent, Target = Computer),
    (AppServiceHTTPLogs
    | project TimeGenerated, LogSource = "App Service", ClientIP = CIp, Path = CsUriStem,
        Status = tostring(ScStatus), UserAgent, Target = CsHost),
    (AGWAccessLogs
    | project TimeGenerated, LogSource = "Application Gateway", ClientIP = ClientIp,
        Path = RequestUri, Status = tostring(HttpStatus), UserAgent, Target = Host)
| extend AgentType = case(
    UserAgent has_any ("artex", "norma"), "ARTEX default",
    UserAgent matches regex @"^(curl|Wget|python‑requests|Python‑urllib|Go‑http‑client)/",
        "Tool default",
    UserAgent has_any ("HeadlessChrome", "Nmap"), "Tool default",
    "Other")
| summarize Requests = count(), DistinctPaths = dcount(Path),
    ClientErrors = countif(Status startswith "4"),
    ArtexAgentRequests = countif(AgentType == "ARTEX default"),
    ToolAgentRequests = countif(AgentType == "Tool default"),
    UserAgents = make_set(UserAgent, 10), Targets = make_set(Target, 10)
    by ClientIP, LogSource, bin(TimeGenerated, 1m)
| where ArtexAgentRequests > 0 or (DistinctPaths >= 100 and ClientErrors >= 50)
| order by ArtexAgentRequests desc, DistinctPaths desc
```

#### 查询B：同一身份一小时内，既新增应用凭据，又分配目录角色权限
```kusto
// Credential changes and role assignments made by the same identity within an hour
AuditLogs
| where Result =~ "success"
| where OperationName in ("Add service principal credentials", "Add member to role",
    "Add app role assignment to service principal")
    or OperationName contains "Certificates and secrets management"
| extend Stage = iff(OperationName has_any ("credentials", "Certificates"), "Credential",
    "Role")
| extend ActorUpn = tostring(InitiatedBy.user.userPrincipalName),
    ActorServicePrincipalId = tostring(InitiatedBy.app.servicePrincipalId),
    ActorAppId = tostring(InitiatedBy.app.appId),
    TargetName = tostring(TargetResources[0].displayName)
| extend Actor = coalesce(ActorUpn, ActorServicePrincipalId, ActorAppId)
| summarize Stages = make_set(Stage), Operations = make_set(OperationName),
    Targets = make_set(TargetName, 20), FirstSeen = min(TimeGenerated),
    LastSeen = max(TimeGenerated)
    by Actor, ActorAppId, bin(TimeGenerated, 1h)
| where array_length(Stages) == 2
| order by FirstSeen desc
```

## MITRE ATT&CK攻击技术映射
### 资源开发
- T1588.007 获取能力：人工智能：攻击者从公开仓库获取ARTEX，搭配商业/自建大模型
- T1588.002 获取能力：工具：运行时下载各类进攻工具脚本

### 侦察
- T1595.001主动扫描：IP网段扫描（nmap端口扫描）
- T1595.002主动扫描：漏洞扫描，探测Web/API注入、越权漏洞
- T1595.003主动扫描：字典爆破目录端点文件名
- T1594 扫描受害方网站：爬取JS、SourceMap、API文档挖掘后端路由

### 初始访问
- T1190 利用面向公网应用：利用Web注入、文件上传、认证缺陷
- T1078 有效账号：复用窃取/输入的账号访问主机业务
- T1078.004有效账号：云账号：Storm‑0940利用窃取应用凭证访问Microsoft365租户
- T1199 可信关系：攻陷第三方授权应用后向下游租户横向

### 执行
- T1059 命令与脚本解释器：WebShell、反向Shell执行Shell/PowerShell/Python
- T1651云管理命令：拿到凭据后调用Kudu等云管理接口执行命令

### 持久化
- T1505.003服务软件组件：WebShell上传；甚至修改数据库日志写入WebShell
- T1098.001账号操纵：添加云应用凭据维持访问

### 权限提升
- T1098.003账号操纵：分配云高权限角色，观测到应用自行分配全局管理员

### 凭据访问
- T1110.001暴力破解：密码猜解
- T1110.003暴力破解：密码喷洒
- T1552.001不安全凭据：读取配置文件、.env、密钥
- T1003.008操作系统凭据导出：读取Linux /etc/shadow
- T1552.005不安全凭据：云实例元数据API，XXE漏洞读取云角色凭证
- T1558.003窃取伪造Kerberos票据：Kerberoasting
- T1003.006操作系统凭据导出：DCSync导出域凭据

### 发现侦察
- T1087.004账号发现：云账号，调用Graph API枚举租户账号
- T1087.002账号发现：域账号，枚举AD域对象高权限组
- T1580云基础设施发现：解析窃取凭据权限，枚举全部云资源

### 横向移动
- T1021远程服务：SSH、WinRM，凭据复用横向跳转

### 数据收集
- T1213.006信息库数据：SQL注入导出数据库内容
- T1530云存储数据：窃取凭据批量读取云存储对象

### 命令与控制
- T1090代理：可配置代理；攻击者会轮换VPN/Tor规避封禁
- T1102.002 Web服务：双向通信，利用webhook.site回传命令输出

---

### 参考链接

1. AI‑driven, large‑scale nation‑state campaign using ARTEX enables supply chain compromise（微软）
2. ARTEX abuse expands as cybercriminals target financial sector（微软）
3. Threat actors use agentic AI tooling to find and abuse exposed secrets（微软）
4. AI, Scripts, Operator: Inside the ConnectWise Attack（Huntress）
5. ARTEX in the Wild: Storm‑0940 Expands Targeting of IT and Software Vendors（Wiz）
6. ARTEX and Friends: Enter Agentic Offensive Frameworks（Google威胁情报）
7. VAPOR PANDA Uses AI‑Driven ARTEX to Scale a Global Espionage Campaign（CrowdStrike）
8. Unknown Threat Actor Uses AI‑Driven ARTEX to Target South Korean Finance（CrowdStrike）

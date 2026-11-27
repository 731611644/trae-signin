# trae-signin — TRAE SOLO 纯签到工具

TRAE Work (SOLO CN) 的轻量签到工具。只做三件事：**登录 → 签到 → 查积分**，没有任何 OpenAI API 反代或对话功能。

基于 [traework2api](https://github.com/Sliverkiss/traework2api) 精简而来。

纯 Go 标准库，零第三方依赖。

## 功能

| 功能 | 说明 |
|------|------|
| **登录** | `login.sh` 生成登录链接 → 浏览器登录 → 粘贴回调 → 自动换 token 落盘 |
| **签到** | 批量遍历 `auths/` 下所有账号，自动刷新过期 token，逐个签到 |
| **到账校验** | 签到后回查确认，接口返回成功但积分未到账会标记为 `UNCONFIRMED`（不谎报成功） |
| **积分拆分** | 分别显示「月赠额度」与「签到奖励额度」，一眼看出签到有没有加分 |
| **Bark 通知** | 签到完成后自动推送到 Bark（iOS 通知） |
| **定时签到** | GitHub Actions 每天定时执行 |

## 快速开始

```bash
# 1. 安装依赖（需要 Go 1.21+ 和 Python 3）
# macOS: brew install go python3
# Ubuntu: apt install golang python3

# 2. 克隆仓库
git clone https://github.com/<your-username>/trae-signin.git
cd trae-signin
chmod +x login.sh signin.sh

# 3. 登录账号
./login.sh
# → 浏览器打开链接 → 手机号/验证码登录 → 粘贴回调链接

# 4. 签到
./signin.sh
# → 自动刷新 token → 签到 → 显示积分 → Bark 通知
```

## Bark 通知配置

签到完成后自动推送到 Bark。通过环境变量设置（**不要把真实 Key 写进仓库**）：

```bash
export BARK_URL="https://api.day.app/你的Key"
./signin.sh
```

推送内容示例：

> **✅ TRAE 签到成功**
> 总计2 | 成功1 | 已签1 | 未确认0 | 失败0
> 弎水 ALREADY 总600(签到+100)
> 用户0670362 ✅ OK 总600(签到+100)

> **⚠️ TRAE 签到未确认**
> 总计2 | 成功0 | 已签1 | 未确认1 | 失败0
> 弎水 ALREADY 总600(签到+100)
> 用户0670362 UNCONFIRMED 总500(签到0)

## ⚠️ 关键：必须使用真实设备号

签到接口会校验 `x-device-id`，**必须是 TRAE 客户端真实注册过的设备号**，否则一律返回：

```json
{"code": 9074, "message": "当前参与用户太多，请稍后再试"}
```

> **这句话是骗人的。** 跟"人多不多"没关系，真实原因是设备校验不通过。

### 为什么随机设备号不行

- 自己生成的 32 位 hex / UUID → 服务端直接忽略 → `9074`
- **走一遍 OAuth 登录也不会把设备号注册成可信设备** → 照样 `9074`
- 真号只能从**装过 TRAE 客户端并登录过的机器**上取

### 怎么取真实设备号

在装了 TRAE 客户端的机器上，打开客户端的 `storage.json`（Windows 通常在
`%APPDATA%\TRAE SOLO CN\` 或 `%APPDATA%\Trae\`），搜索 `iCubeAuthInfo://icube-dc`：

```json
"iCubeAuthInfo://icube-dc:1234567890123": "dGMFEAAA..."
                        ^^^^^^^^^^^^^^^
                        这串数字就是设备号（12~20 位十进制，示例中为占位值）
```

**注意**：不要用 `telemetry.devDeviceId`（UUID 格式，会被拒绝）。
设备号是**纯数字**。

### 一台设备一天只能签一个账号

```
9095 = 当前设备今日已经签到
```

签发额度是按**设备**算的，不是按账号。所以：

| 场景 | 需要几台设备 |
|---|---|
| 签 1 个账号 | 1 台 |
| 签 N 个账号 | **N 台**（每台都要装过 TRAE 客户端并登录） |

同一设备号填给多个账号，第二个起必然 `9095`。

### 用法

```bash
# 登录时指定设备号（不再随机生成）
DEVICE_ID=1234567890123 ./login.sh

# 已有凭证文件的话，直接改 deviceId 字段即可
```

## 签到状态说明

| 状态 | 含义 |
|---|---|
| `✅ OK` | 签到成功，且已回查确认积分到账 |
| `ALREADY` | 今日已签到，无需重复 |
| `BAD_DEVICE` | 设备号未被服务端认可（`code=9074`），需按上文更换真实设备号 |
| `UNCONFIRMED` | 签到接口返回成功，但回查发现积分未到账，**不计为失败但会告警** |
| `DISABLED` | 账号被服务端禁用签到，不计为失败 |
| `FAIL` | 网络错误、HTTP 4xx/5xx 或 token 刷新失败 |

> **关于「假成功」**：TRAE 的 `claim` 接口在业务失败时**仍返回 HTTP 200**，真正的结果在响应体的 `code` 字段里（`0` 为成功，`9074` 为设备校验失败）。本工具会解析 `code`，并按 3s → 12s 退避重试；重试后仍失败会**回查积分确认到账**，只有确实进账才判为成功。

## 积分构成说明

TRAE 的积分由**多个独立到期的包**组成，`总计` 是它们的合计：

| 包 | 来源 | 有效期 |
|---|---|---|
| 每月登录赠送 | 每月自动发放（通常 500） | 按自然月 |
| 签到奖励 | 每日签到发放（100/天） | 自签到日起 31 天 |

所以「签到成功但总积分没涨」的常见原因是：**签到包是独立的一份，且会单独过期**。本工具已把两项拆开显示在 `月赠` / `签到` 两列。

## 定时签到

### 方式一：GitHub Actions（推荐）

最稳定的方案，不依赖本地环境，GitHub 服务器每天自动触发。

**配置步骤：**

1. Fork 或推送本仓库到你的 GitHub

2. 在仓库 Settings → Secrets and variables → Actions 中添加以下 Secrets：

   | Secret 名称 | 值 | 说明 |
   |---|---|---|
   | `TRAE_AUTH_1` | 账号1 的完整凭证 JSON | `auths/trae-*.json` 的文件内容 |
   | `TRAE_AUTH_2` | 账号2 的完整凭证 JSON | 同上，多个账号依次添加 |
   | `BARK_URL` | `https://api.day.app/你的Key` | Bark 推送地址 |

3. 每天北京时间 08:00 自动执行，也可在 Actions 页面手动触发

> 凭证 JSON 格式（登录后从 `auths/trae-*.json` 复制）：
> ```json
> {"account":{"uid":"...","nickname":"..."},"auth":{"accessToken":"...","refreshToken":"...","expiresAt":1786858238,...}}
> ```

### 方式二：Crontab

```bash
# 每天 08:00 签到
crontab -e
# 添加：
0 8 * * * cd /path/to/trae-signin && bash signin.sh >> signin.log 2>&1
```

## 目录结构

```
cmd/
└── signin/main.go      签到入口

internal/
├── auth/auth.go        凭证文件解析与原子写回
└── upstream/upstream.go 上游 API 客户端（签到/积分/刷新 token）

login.sh                登录脚本
signin.sh               签到脚本（含 Bark 通知）
crontab.txt             Crontab 配置参考
auths/                  （gitignored）凭证文件
```

## API 端点

本工具调用 TRAE 官方 API：

| 端点 | 用途 |
|------|------|
| `api.trae.com.cn/.../ExchangeToken` | 用 refreshToken 换 accessToken |
| `api.trae.cn/.../checkin_credits/status` | 查询签到状态 |
| `api.trae.cn/.../checkin_credits/claim` | 执行签到 |
| `api.trae.cn/.../ide_user_ent_usage` | 查询积分余额 |

## 安全说明

- 所有 token 仅保存在 `auths/` 目录（已 gitignored），不会上传到 Git
- 终端输出只显示 UID/昵称/积分，不打印 token
- `login.sh` 回调链接使用 `read -s` 不回显，避免终端留痕

## 致谢

- [traework2api](https://github.com/Sliverkiss/traework2api) — 原项目，本工具的精简来源
- [Bark](https://github.com/Finb/Bark) — iOS 通知推送工具

## License

MIT


安装运行环境
 
在 Termux 中执行：
 
bash
  

pkg update -y
pkg install -y bash python git coreutils grep sed
 
 
如果安装过程中出现：
 
text
  

Configuration file ...
(Y/I/N/O/D/Z) [default=N] ?
 
 
你是新安装、没有自己改过配置，输入大写：
 
text
  

Y
 
 
然后回车。后面再次出现同类提示，也这样处理。
 
安装完成后检查：
 
bash
  

python3 --version
git --version
 
 
两个命令都能显示版本号，就可以继续。
 
四、下载第二个项目
 
bash
  

cd ~
git clone https://github.com/Maquer/trae-signin.git
cd trae-signin
chmod +x login.sh signin.sh
 
 
如果提示目录已经存在，执行：
 
bash
  

cd ~/trae-signin
chmod +x login.sh signin.sh
 
 
五、获取第一个账号的完整凭证
 
1. 输入第一个账号的设备 ID
 
bash
  

cd ~/trae-signin
read -p "请输入第一个账号的设备ID: " DEVICE_ID
 
 
输入第一个真实设备号并回车，然后运行：
 
bash
  

DEVICE_ID="$DEVICE_ID" bash login.sh
 
 
2. 打开授权网址
 
脚本会显示一个以官方域名开头的地址：
 
text
  

https://www.trae.cn/authorization?...
 
 
复制到 Chrome 等浏览器打开，登录第一个 TRAE 账号。
 
3. 复制回调网址
 
登录成功后，浏览器会跳到：
 
text
  

http://127.0.0.1:18080/authorize?后面还有很长一串参数
 
 
页面显示“无法访问”是正常现象。
 
复制地址栏里的完整网址，必须包含  ?  后面的全部参数。
 
4. 粘贴回 Termux
 
回到 Termux，把完整回调网址粘贴进去并回车。
 
终端不会显示粘贴内容，这是脚本的安全设计，不是没有粘贴成功。
 
成功后，脚本会：
 
获取  accessToken ；
​
获取  refreshToken ；
​
写入  expiresAt ；
​
获取 UID 和昵称；
​
生成  auths/trae-第一个UID.json 。
 
 login.sh  最后显示的“当前积分”统计方式比较简单，数字不准也不影响凭证。
 
六、获取第二个账号的完整凭证
 
为了避免浏览器仍然登录第一个账号：
 
使用新的浏览器无痕窗口；或者
​
先在浏览器中退出第一个 TRAE 账号。
 
然后回到 Termux：
 
bash
  

cd ~/trae-signin
read -p "请输入第二个账号的设备ID: " DEVICE_ID
DEVICE_ID="$DEVICE_ID" bash login.sh
 
 
重复浏览器授权过程，但这次登录第二个 TRAE 账号。
 
成功后，目录中应当有两个不同 UID 的文件：
 
text
  

auths/trae-第一个UID.json
auths/trae-第二个UID.json
 
 
如果两个文件名中的 UID 一样，说明第二次可能又登录了第一个账号，需要重新执行第二个账号的登录流程。
 
七、检查 JSON 是否完整
 
可以用 MT 管理器通过 Root 查看：
 
text
  

/data/data/com.termux/files/home/trae-signin/auths/
 
 
每份 JSON 重点确认：
 
 accessToken  有值；
​
 refreshToken  有值；
​
 expiresAt  是非  0  的时间戳；
​
 deviceId  有值；
​
 account.uid  有值。
 
个人账号的：
 
json
  

"enterpriseId": ""
 
 
为空是正常的，不需要填写。
 
不要把 JSON 移到公共下载目录，也不要截图分享。
 
八、Fork 项目到自己的 GitHub
 
打开 Maquer/trae-signin；
​
登录 GitHub；
​
点击 Fork → Create fork；
​
进入自己账号下的  trae-signin  仓库。
 
公共 Fork 使用默认的  ubuntu-latest  Actions Runner 通常免费。私有仓库才需要关注每月 Actions 分钟数；这个项目不需要添加随机等待。
 
九、配置两个 Secrets
 
进入你自己的仓库：
 
text
  

Settings
→ Secrets and variables
→ Actions
→ New repository secret
 
 
手机网页找不到这些按钮时，可以切换“桌面版网站”。
 
第一个账号
 
用 MT 管理器打开第一个 JSON，全选并复制完整内容，然后添加：
 
text
  

Name: TRAE_AUTH_1
Secret: 第一个账号的完整 JSON
 
 
第二个账号
 
清空剪贴板，再复制第二个 JSON，添加：
 
text
  

Name: TRAE_AUTH_2
Secret: 第二个账号的完整 JSON
 
 
注意：
 
名称必须完全一致；
​
粘贴完整 JSON，不是文件路径；
​
不要额外添加 ```json、引号或说明文字；
​
两个 JSON 分别放两个 Secret，不要拼接。
 
 BARK_URL  是可选的 iOS Bark 通知，不使用就不用添加。
 
十、启用 Actions 并手动测试
 
进入仓库顶部的 Actions。
 
如果提示：
 
text
  

Workflows aren’t being run on this forked repository
 
 
点击：
 
text
  

I understand my workflows, go ahead and enable them
 
 
然后：
 
点击左侧 TRAE 每日签到；
​
点击 Run workflow；
​
选择  main ；
​
点击绿色 Run workflow；
​
等运行完成后，点击绿色的  signin ；
​
展开 执行签到 查看结果。
 
两个账号都正常的结果应满足：
 
text
  

总计=2
禁用=0
未确认=0
设备异常=0
失败=0
 
 
并且：
 
text
  

签到成功数 + 已签数 = 2
 
 
其中：
 
 OK ：本次签到成功；
​
 ALREADY ：今天已经签到，正常；
​
 9074 / BAD_DEVICE ：设备号未被认可；
​
 9095 ：该设备今天已经给其他账号签到；
​
绿色  Success  只代表工作流执行完成，仍要看签到汇总。
 
十一、之后如何自动运行
 
workflow 已配置：
 
yaml
  

cron: '0 0 * * *'
 
 
也就是：
 
text
  

UTC 每天 00:00
= 北京时间每天 08:00 左右
 
 
GitHub 定时任务可能延迟，不保证整点执行。
 
之后：
 
不需要打开 Termux；
​
不需要手机联网或保持开机；
​
GitHub 每天读取两个 Secrets 并自动签到；
​
可在 Actions 中查看标记为  Scheduled  或  on: schedule  的记录。

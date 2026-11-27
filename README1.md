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

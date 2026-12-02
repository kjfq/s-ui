# S-UI面板搭建教程，非常好用！支持vless+reality,hysteria2,anytls,tuic协议等，s-ui怎么使用一键脚本搭建anytls
视频教程：▶ https://youtu.be/SOVt7ZHHePo

## 步骤
### 一、VPS购买：https://www.vultr.com/?ref=9827682

### 二、搭建工具下载
FinalShell [下载地址>>](https://kjfx.lanzoui.com/iqm6Uosbzha) ， 备用下载地址（含MAC版）：[点击下载>>](http://www.hostbuf.com/t/988.html)

### 三、搭建代码：

    bash <(curl -Ls https://raw.githubusercontent.com/alireza0/s-ui/master/install.sh)

### 四、准备工作（可选）
- 更新系统<br>
apt update && apt upgrade -y

- 安装 curl<br>
apt install curl -y

- 关闭防火墙：<br>
sudo ufw disable

- 查看防火墙状态：<br>
sudo ufw status

- 放行端口：<br>
sudo ufw allow 80<br>
sudo ufw allow 443<br>
提示：80/443/S-UI面板对应的端口/节点端口需要放行，如果关闭防火墙了这一步可以忽略

### 五、域名注册和托管到 CloudFlare 教程：[点击查看>>](https://youtu.be/3rRZY0-CH0E)

### 六、使用客户端下载
Windows（v2rayN）：[点击下载>>](https://github.com/2dust/v2rayN/releases/latest/download/v2rayN-windows-64.zip)<br>
Android（v2rayNG）：[点击下载>>](https://github.com/2dust/v2rayNG/releases/download/2.3.15/v2rayNG_2.3.15_arm64-v8a.apk)<br>
IOS（shadowrocket）：https://github.com/ttcn/AppleID<br>
Clash Verge：[点击下载>>](https://github.com/clash-verge-rev/clash-verge-rev/releases/latest)<br>
Clash Meta：[点击下载>>](https://github.com/MetaCubeX/ClashMetaForAndroid/releases/download/v2.11.37/cmfa-2.11.37-meta-arm64-v8a-release.apk)

### 其它内容
Reality 目标网站 SNI

    www.intel.com
    www.amd.com
    www.samsung.com
    www.apple.com
    www.amazon.com

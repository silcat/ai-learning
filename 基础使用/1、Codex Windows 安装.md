# Codex Windows 安装步骤

这里默认你要安装的是 `Codex 桌面版`，不是命令行版 `Codex CLI`。


## 第 1 步：准备账号

* 注册chatgpt账号:[https://chatgpt.com](https://chatgpt.com)
* 接号平台地址：https://hero-sms.com/cn
````
注册chatgpt账号需要外国手机号码注册，需要接号平台代收验证码完成注册，需要付费。
````

## 第 2 步：下载 Codex Windows 版

https://openai.com/zh-Hans-CN/codex/

## 第 3 步：运行安装程序
* 先安装nodeJs
* 下载完成后，双击安装包
* 会跳转window store进行下载安装


## 第 4 步：启动 Codex 并登录

安装完成后，打开 `Codex`。

首次启动一般会让你登录 `ChatGPT` 账号。

常见流程：

1. 点击 `Log in`
2. 浏览器打开登录页
3. 输入你的 ChatGPT 账号
4. 授权后自动回到 Codex

## 第 5步：验证是否安装成功

你可以直接输入一句测试：

```text
你是谁
```
如果 Codex 能返回,那就说明安装成功了。

## 常见问题
### 0. 无法访问外网
- [科学上网](https://github.com/bannedbook/fanqiang)
- [免费节点分享](https://yoyapai.com/457)

### 1. 注册账号时需要外国手机号

- 找到接号平台注册

### 2. 登录后没反应

- 关闭 Codex 重新打开
- 确认浏览器已完成登录
- 尝试切换默认浏览器后再试

### 微软商店无法使用

- 检查系统自动更新状态是否未开启，需要开启才可以使用。
- 下载Windows Update Blocker 软件设置状态。


### 4. 国内网络环境加载慢

- 可能会出现登录页慢、同步慢、下载慢
- 这种情况通常不是安装包本身的问题，而是网络访问问题

## 如果你装的是 CLI，不是桌面版

那安装命令通常是：

```bash
npm install -g @openai/codex
```

然后在终端里运行：

```bash
codex
```

## 官方参考

- [Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/)
- [ChatGPT Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes%253F.class)
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540)
- [Codex CLI Getting Started](https://help.openai.com/en/articles/11096431)

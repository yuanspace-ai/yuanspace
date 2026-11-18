# 元空间 · Yuan Space

**yuanspace** 是元空间的开源执行器，目前 2.0 开发中，尚未发布可用版本。

元空间是一个 AI 创作工作台：主站 [yuan.space](https://yuan.space)。

## 本仓库装的是什么

执行器包（任务格式、命令行、本地工作台）、桌面端、全部客户端页面、插件机制、示例与 skills，以及**客户端与元空间服务共用的部分**：接口合约、数据定义、登录握手的客户端一半、能力目录格式。以上内容以 **Apache License 2.0** 开源。

## 双模式

执行器是装在你自己电脑上干活的那一端：接收任务、调用工具、产出结果。它从设计上就是双模式：

- **本地模式**：不登录，自己配置 API，数据和任务都在本机，适合自己动手能力强的用户。
- **联网模式**：登录元空间账号，连接官方服务，使用采集/抓取等联网能力。

## 状态

2.0 开发中。本仓库先行占位，代码随 2.0 节奏陆续进入；当前请勿据此评估可用性。

---

# yuanspace

The open-source executor of **Yuan Space**, an AI creation workspace. Version 2.0 is under development; no usable release yet.

This repository holds the executor package (the task format, the CLI and the local studio), the desktop app, every client page, the plugin mechanism, examples and skills, and **what the clients share with the Yuan Space service**: the interface contract, the data definitions, the client half of sign-in, and the capability catalog format. All of it is released under the **Apache License 2.0**.

- **Local mode**: no account needed, bring your own API keys, everything runs on your machine.
- **Online mode**: sign in with a Yuan Space account to use official services such as capture/fetch.

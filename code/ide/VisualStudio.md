---
title: Msvc
description: A quick summary of Msvc
published: true
date: 2026-12-16T08:48:48.371Z
tags: 
editor: markdown
dateCreated: 2024-02-08T11:02:04.064Z
---

# VS 相关
## 插件推荐
双击或使用vs bin目录下的 VSIXInstaller.exe 安装下载好的插件文件

## MCP 给智能体的接口
[VsDebugMcp](https://marketplace.visualstudio.com/items?itemName=wuxinmao.DebugMcp) 或者 [2019](https://marketplace.visualstudio.com/items?itemName=wuxinmao.VsDebugMcp-2019) 版

claude cmd 添加方法
```
claude mcp add --transport http --scope user vs-debug-mcp http://127.0.0.1:43260
claude mcp list
```

## 使用 **Microsoft Visual Studio 2017 Installer Projects** 打包时卡在正在准备安装这一步

环境Win10 vs2017 vs2013

通过事件日志可以看出缺少 ```C:\Windows\Microsoft.NET\Framework\URTInstallPath_GAC``` 目录，创建该目录即可

## 远程调试win7程序时报错：“远程操作花费的时间比预期要长”
参考：https://stackoverflow.com/questions/12252969/visual-studio-2012-a-remote-operation-is-taking-longer-than-expected
管理员运行cmd
```
netsh winsock reset catalog
netsh int ip reset reset.log hit
```

## 创建CLR项目
https://www.red-gate.com/simple-talk/dotnet/net-development/creating-ccli-wrapper/

## 调试内存泄漏工具
appverif
win7、2008 版下载：https://www.microsoft.com/en-us/download/details.aspx?id=8442

## F11 无法进入函数
- 查看调试模块pdb是否加载成功
- 使用dia2dump(源码编译)查看pdb文件格式是否正确包含代码路径
```
Dia2Dump.exe -l "你的路径\project.pdb"
```
可能原因
-   **C/C++ → 常规 → 调试信息格式**：选 **程序数据库 (/Zi)** （不要选 `/Z7` 或 `/Zd`）。
-   **链接器 → 调试 → 生成调试信息**：必须为 **是 (/DEBUG)**。

# 版本对应关系
![img](https://i.imgur.com/00GKVuO.png)

# 常见问题
1. ```ctrl + 鼠标左键```无法直接跳转到函数定义
>IntelliSense 用于提供代码导航功能。如果其缓存损坏，可能会影响跳转，删除```.vs```目录即可

2. string 从进程传到库里发现多了一些乱码
> - vs版本不一致 
> - 一个是debug一个是release
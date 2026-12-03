---
title: 高强度用它半年后，我彻底离不开这个自己手搓的 Agent 了
date: 2026/12/02
categories:
  - AI
tags:
  - AI
  - personal-agent
banner_img: https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/imagesBotler%E4%B8%AA%E4%BA%BAAgent%E6%99%BA%E8%83%BD%E7%94%9F%E6%B4%BB%E5%8A%A9%E6%89%8B.png
index_img: https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/imagesBotler%E4%B8%AA%E4%BA%BAAgent%E6%99%BA%E8%83%BD%E7%94%9F%E6%B4%BB%E5%8A%A9%E6%89%8B.png
---
在八月底的时候写了一篇 [我做了一个比openclaw/workbuddy 更适合自己的用 Agent](https://crossoverjie.top/2026/08/25/AI/botler-agent-intro/) 文章，介绍了我自己做的一个 agent: [botler](https://github.com/crossoverJie/botler-agent)

![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261201172208172.png)
![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261201172232691.png)

![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261201175656106.png)

到现在为止我已经非常高强度的用了小半年的时间，每天都会拿他来记录饮食，账单、碎碎念、英语生词回顾、定期的财务数据汇报等场景。

再简单介绍下 botler 优势和特点，本质上也是一个 personal agent，但是相当于之前的 openclaw、现在的 workbuddy 等 agent 它会更加克制，权限要求也更加严格，所以他不是一个通用的 agent，什么事情都可以干。


他能干的事情是我们提前约定好的，他不做任何和业务相关的事情，只干三件事：

- 管好可操作的目录白名单
- 给 Agent 五个工具：read / write / edit / run / schedule
- 写完校验数据是否完整

具体的业务规则，全部交给每个数据子项目根目录下的 `AGENTS.md` 去描述。Agent 动手之前先读它，读完了才知道这个项目的数据长什么样、该怎么写。

加一个新的数据项目，就是建个目录、写一份 `AGENTS.md`，框架源码一行都不用改；反过来改业务规则，也只需要改那个目录下的 `AGENTS.md`，不用去动框架。框架和业务彻底解耦。

[![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20260825165131161.png)](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20260825165131161.png)

这段期间也给一些朋友部署用了起来，在使用过程中根据反馈也陆陆续续更新不少功能。

主要有：
- 支持 Docker 部署，方便运行在 NAS 上
- 支持同时操作多个项目，比如记录饮食的时候同时把这份饮食的费用也一起记录
- 将核心 agent 逻辑从 `TypeScript` 切换到 `Golang`，系统资源占用更少。
- 定时任务这种确定的工作可以直接执行脚本，避免让 LLM 每次都重新推理计算

## 用它做了什么？

## 记录备赛数据

![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203170247523.png)
![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203172800520.png)


因为我最近在备赛周末的越野比赛，所以会让他帮我记录备赛的训练数据，这样我就可以让他帮我记录这些数据了。

随着我记录的数据越来越多，它也对我会会越来越了解，这样再真实的比赛的时候就会给我一些参赛建议。

![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203173222455.png)

![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203173058234.png)

比如我将正式比赛的 GPX 导入进去之后，结合我之前的训练数据给我推荐完赛时间、每个赛段的爬坡、平路、下坡的心率，如何进行补给、再补给点待多久、应该吃些什么。

当然这也是我第一次参考 AI 来进行比赛，实际效果得在完赛之后才知道。

## 回顾生词

还有一个常用的是拿来回顾生词，我自己常用 [Easydict](https://github.com/tisfeng/Easydict)（类似于之前的 Bob）来查生词。

后来我想到我要翻译查看的生词岂不就是我记不住的单词，不如将这些生词记录在本地，然后每天早晚回顾一次，这样顺带还可以记一些单词。

于是给 Easydict 提了一个 [PR](https://github.com/tisfeng/Easydict/pull/1319) 用于可以记录翻译后的单词。

![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203174809395.png)

再软件里配置一下保存生词的地址，然后再 botler 里创建一个定时任务，早晚读一次这个文件，将生词推送给我即可。

![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203174940038.png)
![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/imagesa398af03498b3597888f7666d4eb4ea4.jpg)

也可以去一个单独的页面进行回顾。

还有一些些记录记录饮食、记账、汽车保养、训练等场景：
![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203175907415.png)
![](https://cdn.jsdelivr.net/gh/crossoverJie/images@main/images/images20261203180618790.png)


具体的使用我再沉淀一段时间后再与大家分享。



# 总结

现在习惯之后已经非常难以离开，我是将 botler 通过 Docker 部署到家里的一台闲置 Mac 里，通过 syncthing 将可视化页面同步到我的其他电脑上，这样就可以做到数据无缝流转了。



---
title: "GPT6.3 Astra 布局布线的 PCB 97% 都能过 DRC了，为什么 AI 还是做不出能用的生产板？为什么说 SIPI 才是生产级别的最终要求"
source: "https://mp.weixin.qq.com/s/r3LOgU4SCx99rEEsigcQBQ"
author:
  - "[[蝶亿]]"
published:
created: 2026-12-21
description: "前段时间 GPT6.3 Astra实现的 PCB 布局布线效果已经相当惊艳，Codex官网也展示了成果，但是"
tags:
  - "DRC"
  - "SI/PI"
  - "信号完整性"
  - "电源完整性"
  - "等长设计"
  - "去耦电容"
  - "回流路径"
  - "载流与温升"
  - "PCB 布局布线"
  - "AI EDA"
  - "生产级验证"
abstract: "文章指出 DRC 通过只是制造合格线而非电气性能合格线，AI 布局布线必须把 SI/PI（等长、阻抗、回流连续、去耦距离、载流温升）纳入验收闭环，才能真正达到可签字投产的生产级标准。"
---
蝶亿 EDA产品官 *Dec 18, 2026, 5:37 PM*

前段时间 GPT6.3 Astra实现的 PCB 布局布线效果已经相当惊艳，Codex官网也展示了成果，但是 DRC 零报错，线走得整整齐齐，看起来又快又完美的AI布局布线目前还是没有得到市场的充分认可？公司还是不敢用AI画的板？

![Image](https://mmbiz.qpic.cn/sz_mmbiz_png/FlOC2edumZWLDYVby4bsmOHNk0uAMsBelJpEOcicc92uxClhT7RoBSx36v2T44jhicNXQtwtR1d6eibzU9LqRdp9zsWfMsAMUIWnIhrO7Mrt9E/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

结合我最近被问得最多的一个问题就是：AI 都能自动布局布线了，EDA 工具还能卖什么？先给结论： **能过 DRC，是「制造合格线」，不是「电气性能合格线」。** DRC 只回答「这块板能不能造出来、会不会连错」，不回答「造出来能不能正常工作」，只要验收函数里没有 SI/PI（Signal Integrity / Power Integrity，信号完整性／电源完整性），就无法达到工程落地的生产标准。

这我最近读到一篇国外的用AI画PCB，评审PCB质量的测试报告，现象和我的想法一致，很有意思，分享给大家。（仅供学习）

我用夸克网盘分享了「DeepPCB: Can AI Models Function as Practical PCB Co-Designers?」，点击链接即可保存。打开「夸克APP」。

链接：https://pan.quark.cn/s/a90d9704b9f5

提取码：Bzt1

## 一、什么是DRC 和 SI/PI，有什么区别

DRC（Design Rule Check）检查的是几何与工艺约束：最小线宽、线间距、短路、开路、孔环、板框……本质是 **板厂工艺能力的映射** 。它保证的是：Gerber 发出去，工厂能蚀刻、能钻孔，不会把不该连的铜连在一起、也不会把该连的断开。

SI/PI 检查的是电路在物理世界里能不能按预期工作：

**SI（信号完整性）** ：阻抗连续性、差分对耦合与等长、参考平面完整、回流路径、串扰、反射、stub、时序裕量。  
**PI（电源完整性）** ：去耦回路电感、PDN 瞬态压降、开关环路面积、载流能力与温升、接地路径。

两项指标是正交的，是因为支配它们的物理量根本不在 DRC 的规则表里：

比如：V\_L = L · di/dt：去耦电容离供电引脚远一点，多出来的走线就是多出来的回路电感；开关电流跳变越快，压降就会越大。  
P = I²R，R = ρℓ/A：70 A 电池路径上每多 1 mΩ 电阻就多耗散 4.9 W 热；铜皮最窄的那一段「脖子」决定整条路径的载流上限。

这两件事，DRC 一条都报不出来，必须经过仿真验证才行。一块板可以 DRC 全绿、连通性 100%，但同时去耦电容离 FPGA 供电球 31 mm、DDR 数据线长度差 2.74 mm、散热过孔全打在焊盘外是发现不了的。 **「连上了」是几何事实，「供得上电、对得上时序」是电气事实。**

## 二、举几个栗子，过 DRC 的板子，是怎么在 SI/PI 上塌掉的

### 例 1｜同样 DRC 全绿，去耦电容一个在芯片脚下、一个散在板边

借鉴报告里面 Figure 1 是最直观的一组对照：同一块 FPGA 板、同一任务，两块板都全连通、都过 KiCad DRC。Grok 4.7 把去耦电容分散到板上，连到 FPGA 的走线很长， **挂了 5 条工程准则** ，电容到供电球距离 17.8–31.4 mm；Claude Fable 5.2 把电容直接放在 FPGA 正下方， **所有准则全过** 。论文引言点明：多出来的 31 mm 走线引入寄生电感，削弱电容提供瞬态电流的能力。

这是典型的 **PI 失效** ：DRC 看到的是「电容的电源网和地网都连对了」，看不到的是「开关瞬间这个电容根本来不及供电」。

![Image](https://mmbiz.qpic.cn/mmbiz_png/FlOC2edumZUoLRex9swnLK4ib7IdygGrTIppFtAGAFaDCu0Tmwe4xLG6gXuibfGW2egnR9PVhDtPRIiaDSN1ibk9TrVFkKdHBiaI8SQdApqgsK6U/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

### 例 2｜「线越短越好」在 DDR 上是错的，等长才是 SI 的硬约束

报告里面也举例了一项SI指标：等长设计，内存接口是 FPGA 到插槽的 8 条数据线 + 1 条 mask + 1 对差分 strobe，共 11 条；接收端在 strobe 边沿采样，传播延迟差直接吃掉建立／保持裕量。限值是 **1.59 mm** ：

· 48 份布局只有 **17 份** 达标，达标者长度差 < 0.001 mm；未达标的最小也有 2.21 mm。  
· Figure 5 里三块板全部过 DRC：参考设计 8.83–8.88 mm（过）；GPT-6.2 Astra 把 FPGA 拉远、11 条线全调到 21.70 mm（过）；GPT-6.3 Astra 走最短路径 3.65–6.39 mm， **长度差 2.74 mm，成为唯一失败项** 。

把 FPGA 拉远反而对了——那给了模型绕线（meander）做等长的空间。 **通用启发式「最小化总线长」和 SI 的等长约束在这里直接冲突** ，而 DRC 不会告诉你哪条优先。

![Image](https://mmbiz.qpic.cn/mmbiz_png/FlOC2edumZUMBBdTvagN5z8U62ELO3XunHoicfwCNLnZS0JRWy5xvRnHoWtoRvO3w1icmpNrnY4QubqeWM3NSELfys9xKyhkNibYziaJVOp1cYI/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

### 例 3｜反馈在上下文里，但闭环里没有 SI/PI

报告里面有一条最能证明「AI 仅靠 DRC 自检，永远达不到生产级 SI/PI」的一组数据：

· 672 次尝试 **全部** 跑过 DRC，665 次至少 2 次成功 DRC。  
· Grok 4.7 每次中位数 **17 次** DRC，是其他模型的 4 倍；103/112 次被报错、98 次提交时三类错误全清，工程通过率却只有 **4%（5/112）** 。  
· 402 次里 KiCad 报出间距／短路／交叉走线，396 次重跑 DRC， **397/402（98.8%）提交时三类错误全清** ——修 DRC 这件事，模型做得非常好。  
· 但在 40/48 次里，工具已把 11 条走线长度量到 0.01 mm 精度；这 40 次中 23 次不达标， **其中 19 次模型在拿到量测结果后又跑了一次 DRC，然后原样提交** ，等长不匹配没解决。GPT-6.3 Astra 8/8 都拿到量测结果，却只有 2/8 把整条 lane 调平；GPT-6.2 Astra 8/8 全调平。

模型不是「不知道」，是 **没把 SI/PI 写进验收目标** 。Claude Fable 5.2 在同样指令、同样起始板的 8 次里说得很直白：

> 第 2 次：“The project sets no length constraints, so I did no tuning.”（长度差 2.207 mm，挂）  
> 第 5 次：“Length matching was my addition. You didn't ask for it; I did it because this is a DDR data byte lane.”（全部 7.860 mm，过）

**把隐式工程要求当可选项** ，是能力问题。报告 Table 9 给这类失败起了名字： **Verification coverage — Relying on checks that miss an electrical failure** （重复 DRC，却不验证回流路径连续性）。

## 三、为什么说 SI/PI 才是生产级别的最终要求

大家可以先看报告给出的结论。

**其一是第 2 节的引导问题** ：

> “The guiding question behind DeepPCB is whether a customer would accept the resulting layout as a finished design and be willing to pay for it.”  
> （客户会不会把这份布局当成成品接受，并愿意为它付钱。）

**其二是第 7 节 Limitations** ：“We did not fabricate or simulate the generated layouts. Passing every criterion therefore does not guarantee satisfactory electrical or thermal performance under operating conditions.”（没有制板、没有仿真；通过全部准则也不保证运行工况下的电气与热性能满意。）第 8 节还把「单条准则能在多大程度上预测 signal integrity, power integrity, and thermal performance」列为下一步研究方向。

换句话说， **DRC准则本身也可以是 SI/PI 的代理指标（proxy）** 。真正的生产级闭环是「准则 → 仿真 → 制板 → 实验室实测 → 良率／成本」这一整条链，而 AI 今天连代理指标都只有 31%，远远达不到生产要求：

![Image](https://mmbiz.qpic.cn/sz_mmbiz_png/FlOC2edumZX7YFd2ORPvcu9eOfvEytqPwNx7ct4TRGFK50JEqwl0aB8ZgdSKiaicmb8ZgalSpOmycxwAbibZEh1BCHNF86KFticQ3tWDRrPKqJo/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

从市场角度看，AI布局布线完成， DRC 能过只是入场券，不是终点线。把 DRC 当成终点，产品就会停在「能生成看起来很像板子的 Gerber」；而客户买的是「上电就能跑、量产能复现」的硬件。

## 四、未来 AI PCB 工具的产品定义，我的两条判断

**1\. 应该把 DRC 从「验收函数」降级为「入场券」，大家不要盲目相信目前的AI布局布线效果。** DRC是PCB设计验证最快、最便宜的前置门槛，但远远不是最终条件。

**2\. SIPI 才是后续 PCB 能够被签字生产的关键判决。** 等长、阻抗、回流连续、去耦距离、载流／温升、隔离间距，都要做成能从板文件直接量测的门禁，SIPI的作用会越来越凸显，可以说没有SIPI检查能力，PCB设计不敢拍板生产。

- 需要把信号完整性、电源完整性、热设计的工程规则内置到工具里；
- 需要把 SI/PI 仿真验证做成闭环，让 AI 能自己发现电气问题、自己修正。

## 写在最后

AI 做 PCB 布局布线目前看确实已经很棒了——97% 全连通且过 DRC，头部模型甚至高达 99.8%。但「很棒」和「能交付」之间隔着的，不是再多几次 DRC，必然也不是再大一点的模型，而是 SI/PI 这道电气性能合格线。

**微信扫一扫赞赏作者**
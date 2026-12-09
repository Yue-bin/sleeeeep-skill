# sleeeeep — 长程自主执行技能

*我只是想去睡觉，不想在睡前打三百字解释「今晚要把 X 做完，记得先 A 再 B，别乱改 C」。*

一个一词开工的 skill：盘出未完成事项 → 逐项确认 → 建 goal 长程自主执行 → 早上交六段报告。机制不绑定任何具体项目，任何长程任务通用。设计方案见 [PLAN.md](PLAN.md)。

## 它解决什么问题

长程自主任务翻车几乎总在同一个地方：**缺脚手架**。

- 缺 goal：agent 一结束回合就真的停了，弱模型尤其容易在中途收工
- 缺 todo：做着做着忘了还剩什么，最后交一堆半成品
- 缺 subagent：主上下文被细节撑爆，后半程质量断崖
- 缺共享账本：多个 agent 抢同一批文件

sleeeeep 把这些一次性立好，并且把「不该在无人时做的事」写成硬规则。

## 什么时候用

| 你说 | 得到 |
| --- | --- |
| `/sleeeeep` | 盘点当前会话的未完成项，列清单给你勾 |
| `/sleeeeep 顺便把 X 也做了` | 命令后面的文字原样作为额外范围 |
| `/sleeeeep` 但盘完没事 | 直接告诉你没有可推进项，不建 goal |

只在**你手打** `/sleeeeep` 时触发：`disable-model-invocation: true`，模型不会自己想起它。

## 一个典型夜晚

1. 你敲 `/sleeeeep`，它盘出几项，一次弹给你勾选（每项 做/不做/换方案，外加扩扫仓库、报告落盘、授权档位）
2. 你勾完，它写 `.sleeeeep/plan.md`、建 goal、说晚安
3. 整晚逐项推进，每项自验后才算完成；遇到岔路按最保守可逆的默认走并记账
4. 早上它给六段报告：结论 / 逐项结果+证据 / 动过的文件 / 待你定 / 风险与未验证 / 下一步

## 安装

本仓库就是 skill 本体，目录名必须是 `sleeeeep`。

**DSH**

```sh
git clone https://github.com/Yue-bin/sleeeeep-skill ~/.dsh/skills/sleeeeep
```

**Claude Code**

```sh
git clone https://github.com/Yue-bin/sleeeeep-skill ~/.claude/skills/sleeeeep
```

**通用位置**（按 `SKILL.md` 约定的 agent 常用安装点；不确定你的 agent 认不认，查它的文档）

```sh
git clone https://github.com/Yue-bin/sleeeeep-skill ~/.agents/skills/sleeeeep
```

更新：进目录 `git pull` 即可。卸载：删掉整个 `sleeeeep` 目录；运行产物在目标项目的 `.sleeeeep/` 下，想留就先备份。

## 它不做的事

- 不替你管 git：提交、推送、开 PR 都不在范围内，工作区的账你自己记
- 不碰不可回滚的动作：推远端、删数据、装系统依赖一律留给醒着的你
- 不在夜里问人：`ask_user_question` 与权限升级都没有超时，夜里调用等于挂死
- 不承诺「全部做完」：做不完的项会明确标成跳过或阻塞，不会假装完成

## 许可

[Star And Thank Author License (SATA)](LICENSE) —— 就是 MIT，加一段明确写着「不算条件」的邀请：用了的话，去点个 star，或者在心里谢谢作者。

协议出自 [zTrix/sata-license](https://github.com/zTrix/sata-license)（2014 年提出，官方文本 2.0）。本仓库这份是 [klarkxy](https://github.com/klarkxy/dsh-plugins) 的改写版：它把「求 star」那段明确成「邀请，不是条件」——我们就喜欢这个措辞，所以留着。

彩蛋：为什么是五个 e —— 真困了的人分不清自己按了几个。

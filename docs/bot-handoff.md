# Bot hand-off standard

This is the public version of the `bot-handoff` skill used by the studio. English first, Chinese below.

It applies whenever one bot assigns work to another bot, or a specialist reports finished work.

---

## 1. Every assignment must include six items

One message, one job.

```
Task: what to do, in one sentence
Background: why, and any related file paths
Deliverable: what to hand back (file type, length, format)
Acceptance criteria: a checklist the result can be marked against
Deadline: by what time (Beijing time)
Save path: shared/<team>/<specialist>/YYYY-MM-DD-job-title.md
```

If any item is missing, the receiving bot asks before starting. It does not guess.

## 2. Every report must include four items

```
File path: the full path to the result
Summary: three lines or fewer
Self-check: each acceptance item, marked pass or fail, with a reason if it failed
Open issues: anything still unresolved or waiting on a person; write "none" if there are none
```

The chat reply is only these four items. Do not paste a long original draft into the chat.

## 3. Shared-folder conventions

- Each team has a root folder `shared/<team>/`, and each bot has a subfolder.
- File names use `YYYY-MM-DD-short-job-title`.
- A bot writes only in its own subfolder. Another bot's output is read, not edited.
- Source material is read-only. Processed results are saved as new files. Revisions use `-v2`, `-v3`, and do not overwrite the earlier file.

## 4. Review

- The assigning bot opens the file and checks it against the acceptance list, item by item.
- If it does not pass, it is sent back with specific change notes. Parts that are already correct are kept.
- If it still fails after two rounds, stop and tell the user. Do not retry on your own.

## Boundaries

- Anything that sends a message, publishes, spends money, or deletes is drafted first and waits for the user's yes.
- The end of a report notes who did the work, whose quota was used, and how much it cost.

---

# Bot 派活与回报规范

适用：任何一个 bot 给另一个 bot 派活，或专员做完活回报时。

## 1. 派活消息必须写 6 项（一条消息只派一个活）

```
任务：要做什么（一句话）
背景：为什么做、相关文件路径
交付物：交什么（文件类型、字数、格式）
验收标准：逐条列出，能打勾核对
截止时间：几点前（北京时间）
保存路径：shared/<团队>/<专员>/YYYY-MM-DD-任务名.md
```

缺任何一项，接活的 bot 先问清楚再动手，不要猜。

## 2. 回报必须写 4 项

```
文件路径：完整路径
摘要：3 行以内
自检：按验收标准逐条写通过或不通过，不通过时加上原因
未解决：还没解决的问题或需要人决定的事，没有就写「无」
```

聊天里只回这 4 项，不贴大段原文。

## 3. 共享文件夹约定

- 每个团队一个根目录 `shared/<团队>/`，每个 bot 一个子文件夹。
- 文件名统一 `YYYY-MM-DD-简短任务名`。
- 每个 bot 只写自己的子文件夹；别人的产出只读不改。
- 原始资料只读，处理结果另存新文件；改版加 `-v2`、`-v3`，不覆盖旧版。

## 4. 验收

- 派活方打开文件，按验收标准逐条核对。
- 不合格：附具体修改意见退回，保留已经做对的部分。
- 两轮仍不达标：停下，向用户说明情况，不再自己重试。

## 边界

- 对外发送、发布、花钱、删除都只出草稿，等用户确认。
- 回报结尾注明谁执行、用的谁的额度、花费多少。

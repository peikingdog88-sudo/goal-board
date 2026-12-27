# 目标进度看板（GoalBoard）

**给手机看的“目标完成情况”页面，不是会话同步。**

- 手机打开：**https://peikingdog88-sudo.github.io/goal-board/**
- 数据源：[progress.json](progress.json)（公开、脱敏）
- 页面每 20 秒自动刷新，也可以点“刷新”；手机不用登录、不用装 App、不用和 Mac 在同一网络。
- **看页面不需要 Mac 开机**；只有“更新进度”的瞬间需要 Mac 上的 agent 在跑并 push。

## 为什么用这个

需求是：在电脑上设一个工作目标，人出门不带电脑，偶尔手机打开/刷新就能看到目标完成到哪、卡在哪、下一步是什么。

这不要求“会话同步”。真正难的是把 DSH 会话/工作区实时搬到手机；而目标进度只需要一个**云端可读的状态文件**。所以：

```
Mac 上的 agent 干活
  → 更新 progress.json
  → git push（GitHub）
  → GitHub Pages 构建（约 20–60 秒）
  → 手机打开页面/刷新（或 20 秒自动刷新）
```

没有云主机、没有服务器、没有配对码、没有 OAuth、没有 Tailscale/Cloudflare。GitHub Pages 免费托管。

## 怎么用

### 你（用户）

在电脑上对 agent 说：

```text
设一个目标：<目标描述>。
请登记到目标进度看板，并每完成一步更新 progress.json、push；
手机看 https://peikingdog88-sudo.github.io/goal-board/。
```

以后想看进度：手机打开上面 URL，或刷新；页面会自动更新。

### agent / 维护者

1. 编辑 `progress.json`：
   - `updated_at`：当前时间（带时区，如 `2026-12-28T04:40:00+08:00`）
   - `goals[]`：一个或多个目标；字段见下
   - 完成任务就把 `tasks[].status` 改成 `done`、`percent` 上调，并在 `events` 追加一条
   - 有阻塞就写 `blockers`；不要为了好看把 blocked 写成 doing
2. 检查 JSON：`python3 -m json.tool progress.json >/dev/null`
3. 提交并推送：
   ```bash
   git add progress.json
   git commit -m "progress: <一句话>"
   git push
   ```
   （本机如直连 GitHub 不通，走代理：`git -c http.version=HTTP/1.1 -c http.proxy=http://127.0.0.1:7897 -c https.proxy=http://127.0.0.1:7897 push`）
4. 等 Pages 构建（约 20–60 秒），手机上刷新即可；页面自动读 `progress.json?ts=...`，不读 HTML 里的静态数据。

## progress.json 字段

```json
{
  "updated_at": "ISO 时间",
  "summary": "一句话说明",
  "goals": [
    {
      "id": "唯一 id",
      "title": "目标标题",
      "subtitle": "副标题",
      "status": "in_progress | blocked | done",
      "percent": 0,
      "current": "现在在做什么",
      "next": "下一步",
      "blockers": ["阻塞 1", "阻塞 2"],
      "tasks": [
        { "id": "t1", "title": "任务", "status": "done | doing | blocked | todo | cancelled", "note": "说明" }
      ],
      "links": [ { "label": "项目页", "url": "https://..." } ],
      "events": [ { "time": "ISO 时间", "text": "进展" } ]
    }
  ]
}
```

页面会按 `status` 显示颜色、进度条、任务清单、阻塞与最近进展；`events` 只显示最近 8 条。

## 边界与注意

- **这不是 DSH 会话/聊天记录同步**。手机上看到的是目标、任务、进度、阻塞、下一步；不能从手机继续这个 DSH 会话，也不能操作 Mac 上的工具。若需要“手机继续聊同一 DSH 会话”，那只能远程控制 Mac（dsh-carry / dsh-zen-remote 等，需要 Mac 常开 + 配对/通道）或把 DSH 放到云主机——两者都不是这个看板。
- **公开页面**：仓库是 public，别放密钥、账号、内网 IP、客户隐私；需要私密细节就写“见私有仓库”。
- 更新有延迟：push 后 GitHub Pages 通常 20–60 秒；打开页面时自动刷新 20 秒。不是逐 token 实时流。
- Mac 关机/休眠时仍能**看**页面；只是看不到新进展，直到下次 agent 更新并 push。
- 如果以后想自动化定时更新，可再加定时任务/脚本；目前由 agent 在里程碑处更新即可。

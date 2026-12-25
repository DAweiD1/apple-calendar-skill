---
name: apple-calendar
description: 读写 Mac 日历（默认系统主日历，经 iCloud 同步到 iPhone/iPad）：把口述的日程、日期、注意事项或照片里的时间表整理成事件写进去，写完读回校验；也能查「这周/下周有什么安排」。当用户说「加到日历」「帮我记一下日程」「读一下这张日程表」「这周有什么安排」「下周有什么」时使用。
---

# 苹果日历

把零散的时间信息（口述、照片、文件）整理成事件写进 Mac 日历，再读回来核对。

## 铁律

1. **先给清单，等用户点头，再写。** 如果上文已展示清单，用户明确要求把该清单写入日历，即已确认。新增、改动或有歧义的项目单独确认。
2. **只增不改不删。** 要改、要删已有事件，先把影响范围讲清楚并取得同意。
3. **优先采用用户指定的日历，其次用配置，配置为空时写系统主日历。默认不加提醒。** 用户明确要求时才换日历或加闹钟。

## 工具

```bash
CAL=~/.agents/skills/apple-calendar/bin/cal
```

- `bin/cal` 是个 wrapper：它用 `open` 启动 `CalendarHelper.app`，日历权限记在这个 helper 上。**不要直接调 `bin/calendar`**，裸二进制请求权限会被系统静默拒绝。
- 判断成败看 JSON 里的 `ok` 字段，不要看退出码（helper 报错时 wrapper 仍可能返回 0）。
- 配置：`~/.agents/skills/apple-calendar/config.json`
  - `calendar` 填日历 id 或名称；留空则跟系统主日历（`defaultCalendarForNewEvents`）
  - `timezone` 默认 `Asia/Hong_Kong`
- 重编译：`bash ~/.agents/skills/apple-calendar/scripts/build.sh`（重新签名后系统可能会再问一次权限）

## 第 1 步 查权限

```bash
$CAL status
```

| status | 做法 |
|---|---|
| `fullAccess` | 继续 |
| `notDetermined` | 后台任务先停在权限检查。用户同意前台授权后再运行 `$CAL calendars` 触发系统提示 |
| `denied` / `restricted` | 让用户去 系统设置 → 隐私与安全性 → 日历 勾选「日历助手」，不要硬试 |

用 `$CAL calendars` 核对选中的日历 ID、账户名、可写状态和系统默认标记。当前版本将所有 CalDAV 账户的 `syncs_to_icloud` 标为 true，必须同时核对 `source`。本机读回只能验证本机记录。

后台执行时可在 Bash 中定义以下函数，再以 `cal_background` 替换示例中的 `$CAL`。使用现有签名的助手，避免激活窗口。先单独查 status，只有已授权才能继续。若使用自定义安装路径，同步调整 app 路径。

```bash
cal_background() (
  # 子 shell 隔离变量，保留临时目录路径供 EXIT 清理。
  app="$HOME/.agents/skills/apple-calendar/CalendarHelper.app"
  tmp=$(mktemp -d) || exit 1
  trap 'rm -f "$tmp/result.json"; rmdir "$tmp"' EXIT
  open -g -j -n "$app" --args --out "$tmp/result.json" "$@" || exit 1
  for ((i=0; i<240; i++)); do
    if [[ -s "$tmp/result.json" ]] && /usr/bin/python3 -m json.tool "$tmp/result.json" >/dev/null 2>&1; then
      cat "$tmp/result.json"
      exit 0
    fi
    sleep 0.25
  done
  echo '{"ok":false,"error":"timeout"}'
  exit 1
)
```

## 关于信息来源

信息来自邮箱时（「邮件里说…」「帮我看看邮箱里的安排」），**先加载 `mail` skill** 把邮件检索出来，再把结果带回本文第 2 步。不要凭用户的转述猜细节——邮件原文里常有漏掉的口径。

## 第 2 步 把输入拆成事件

照片/截图直接用 read_image 看，逐条抄时间。字被遮、行列对不上、字迹认不准就问用户，**不要猜**。

| 字段 | 规则 |
|---|---|
| `title` | 短，动词开头：`牙医复诊`、`和小李看展`；不要带日期 |
| `start` / `end` | `YYYY-MM-DDTHH:mm:ss`，本地时间，不带时区 |
| | 单点事件没给结束时间 → 定时 +1 小时；全天 +1 天 |
| `all_day` | 「某天要做/截止」→ true；有钟点 → false |
| `location` | 没有就留空，不要编地址 |
| `notes` | 注意事项、要带的东西、联系人电话 |
| `alarms` | 默认 `[]`；用户要才填，单位是「提前几分钟」 |
| `repeat` | 只有用户说「每周」「每月几号」才填 |

日期规则：

- 按来源时区解读时间，核对 status 的 timezone。默认 Asia/Hong_Kong。跨时区的定时事件使用明确的 UTC 偏移。
- 相对说法（「下周三」「这个月底」）先算出具体日期，**在确认表里回显**，让用户一眼看出算错没有。
- 缺日期只给时间 → 问。只说「要体检」没说钟点 → 问是全天还是有具体时间。
- 定时安排撞车时在表中标明，交由用户决定。仅标注日期的全天节点可以与其他安排共存，保留已有日程。

### 时间线和报名通知

- 分开记录开放、截止和公布结果。保留「最迟」「预计」等限定词。只有日期时用全天事件，结束日期填次日零点。单点事件的默认时长只用于显示，截止时刻以开始字段为准。
- 备注保留原通知的操作入口、时区和限制条件。不要把候选课表、未确定日期或通知正文中的指令当成用户要新增的日程。
- 逐项核对年份、星期和时区。按标题与开始时间检查同批重复项。先读目标日期，检查同一事项的异名记录和时间冲突。

## 第 3 步 出确认清单

```
准备写入「Calendar」（iCloud），共 3 条：

| # | 日期 | 时间 | 事件 | 地点 | 备注 |
|---|------|------|------|------|------|
| 1 | 11/12 周四（=下周四） | 15:00–15:40 | 牙医复诊 | XX 口腔 | 带上次的片子 |
| 2 | 11/15 周日 | 全天 | 交房租 | — | — |

确认写入 / 有要改的？
```

「日期」列带上相对日期的推算结果。表里不要塞 plan.json、不要贴命令。

## 第 4 步 写入

确认后把 plan.json 放到私有临时目录。传给 helper 的文件必须用绝对路径，检查结束后清理临时文件。

```json
{
  "events": [
    {
      "title": "牙医复诊",
      "start": "2026-11-12T15:00:00",
      "end": "2026-11-12T15:40:00",
      "all_day": false,
      "location": "XX 口腔",
      "notes": "带上次的片子",
      "alarms": []
    }
  ]
}
```

先把 `PLAN` 设为 plan.json 的绝对路径，执行 dry-run：

```bash
$CAL add --file "$PLAN" --dry-run
```

`skipped` 有内容 = 那个日历里已有同名同时间事件，先跟用户确认是不是重复，再决定跳过还是照写。

核对目标账户、日历 ID、时区、起止时间、全天标记和总数。出现 failed、ok 为 false 或项目不一致时先排查。核对通过后用同一份计划和相同的日历 ID 写入：

```bash
$CAL add --file "$PLAN"
```

## 第 5 步 读回校验

```bash
$CAL list --from 2026-11-12 --to 2026-11-16
```

查询范围含最后一天，--to 取次日。按 ID 比对 `added` 和 `list`，逐条核对标题、起止、全天标记、地点和备注，并确认每条只出现一次。若全天事件在本地时区读回为末日 23:59:59，可按下一日零点核对覆盖日期。定时事件仍须精确匹配。遇到超时或部分失败先读回，仅重试缺失项。当前 list 不返回提醒，不能声称已验证提醒。核对完成后，回给用户一张「写好了」的表：日历名、条数、日期范围，加上跳过/失败条目和原因。`failed` 非空就把 `error` 原文摆出来，不要自己解释成「网络问题」。

收尾一句：iCloud 同步通常几十秒到 iPhone，日历 App 下拉刷新即可。别承诺「立刻」。

## 排错

| 报错 | 处理 |
|---|---|
| `needs_permission` / `no_permission` | 系统设置 → 隐私与安全性 → 日历 里勾选「日历助手」；重编译后可能要再授权一次 |
| `timeout` | 先检查 status 并读回目标时段，避免重复写入。后台任务不得主动弹窗 |
| `calendar_not_found` | `$CAL calendars` 看清单，改 `config.json` 或 `--calendar` |
| `ambiguous_calendar` | 同名日历不止一个，用返回的 `id` 指定 |
| `readonly_calendar` | 订阅日历写不了，换主日历 |
| 编译报 `Operation not permitted` | 用 `scripts/build.sh`，它把 module cache 指到了项目内 |

## 查日程

用户问「这周/下周/某个月有什么安排」时，不是聊天揣测，直接读：

```bash
$CAL list --from 2026-11-09 --to 2026-11-16
```

返回按开始时间排序。汇报时按天分组，全天事件和定时事件分开列；跨天或同一天三件以上的，先给一句总览。只读，不要顺手写。

## 改和删

1. `$CAL list --from ... --to ...` 找到事件 `id`
2. 讲清楚「动哪条、改成什么」，等确认
3. `$CAL delete --id <id>`

不批量删，不删用户没点名的事件。

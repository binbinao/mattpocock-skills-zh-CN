# Triage Labels

Skills 使用五个 canonical triage roles。这个文件把它们映射到本仓库 issue tracker 实际使用的 label 字符串。

| mattpocock/skills 中的 label | 我们 tracker 中的 label | 含义                                     |
| ---------------------------- | ----------------------- | ---------------------------------------- |
| `needs-triage`               | `needs-triage`          | 维护者需要评估这个 issue                 |
| `needs-info`                 | `needs-info`            | 等待报告者提供更多信息                   |
| `ready-for-agent`            | `ready-for-agent`       | 已充分描述，可供 AFK agent 认领          |
| `ready-for-human`            | `ready-for-human`       | 需要人类实现                             |
| `wontfix`                    | `wontfix`               | 不会处理                                 |

当 skill 提到某个 role（例如 "apply the AFK-ready triage label"）时，使用表中对应的 label 字符串。

选择状态前，对照 [`SCOPE.md`](../../SCOPE.md) 判断每个 issue。拒绝的 issue 以 "not planned" 关闭。

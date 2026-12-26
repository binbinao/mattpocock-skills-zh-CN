# 文档相对代码何时落地

这些 skills 不决定 `GLOSSARY.md` 的修改或 ADR 何时相对它所描述的代码提交。以下请求不在范围内：把计划中的决策推迟到代码落地后再提交；给 ADR 增加 proposed/accepted 状态和晋升步骤；在工作交付前把计划文档留在别处。

## 为什么这不在范围内

这是留给用户自己管理的工作流，各个团队处理方式差异很大。有些人希望在代码之前就把 ADR 放到 main 上，让决策在工作构建期间就已达成并可见。有些人把它和构建它的 branch 一起提交，还有一些人完全不把规划文档放进 repo。术语表也有同样的问题。如果 skills 里写死一条规则，会适合其中一种流程而破坏其余流程。

Skills 负责写文档。在哪里提交、何时提交，由你决定：你的 branching 策略、review 流程，或者你自己的 `CLAUDE.md` / `AGENTS.md` 都可以为 repo 设定规则。

## 既往请求

- #299: "grill-with-docs can write ADRs for unimplemented work, poisoning docs/adr/ as in-force context"

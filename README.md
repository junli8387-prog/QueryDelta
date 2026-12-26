# QueryDelta for MyBatis

**Catch SQL regressions before merging.** Compare two runs of the same request locally, see which query shapes changed, and share a report without raw SQL or parameter values.

[Download 0.6.0 Beta](https://github.com/junli8387-prog/QueryDelta/releases/download/v0.6.0-beta/QueryDelta-0.6.0-Beta.zip) · [Report an issue](https://github.com/junli8387-prog/QueryDelta/issues) · [中文说明](#中文说明)

![Desktop demo with synthetic query counts and timings](preview.png)

## Try it without a database

1. Extract the full beta ZIP. Run `java -jar QueryDelta-Desktop.jar` with Java 21 or newer. On Windows you can also use `Launch.cmd`.
2. Click **Example**. The synthetic workload drops from 9 queries to 2, but one query jumps from 35 to 285 ms. Enable **Fail at rise** with a 100 ms limit to catch it.
3. Double-click a row to locate the query. Export a Markdown report or save up to 12 comparisons in the current window.

**IntelliJ IDEA 2026.1** users can install the inner `QueryDelta-0.6.0.zip` from Settings → Plugins → ⚙ → Install Plugin from Disk. Open Tools → QueryDelta: Compare MyBatis Logs. The plugin was checked with JetBrains Plugin Verifier on IDEA 2026.1.3. This is a binary beta, distributed here independently of JetBrains Marketplace.

## Use it in CI

From the extracted directory, run the following example. It deliberately returns exit code 1 because the peak increased by 250 ms.

```sh
java -jar QueryDelta-Desktop.jar examples/timing-A.log examples/timing-B.log --increase-ms 100 --json
```

| Exit | Meaning |
| --- | --- |
| 0 | All enabled checks passed |
| 1 | A count or timing limit was breached |
| 2 | Invalid input or missing timing data for a required check |

Use single-line MyBatis Preparing logs for counts or P6Spy SingleLineFormat statement records for timings. Use one format per comparison. Match the workload on both sides. Repeated queries alone do not prove an N+1 problem. A peak is a single observation, so confirm unexpected results across multiple runs.

## 中文说明

**对比同一接口改动前后的 SQL，找出多查了什么、哪条查询变慢了。** 本地运行，无需注册或上传日志。当前测试版免费，仓库提供编译包和反馈入口。

[下载试用包](https://github.com/junli8387-prog/QueryDelta/releases/download/v0.6.0-beta/QueryDelta-0.6.0-Beta.zip) · [提交反馈](https://github.com/junli8387-prog/QueryDelta/issues/new)

![中文深色桌面版，使用模拟数据](preview-zh.png)

解压后，Windows 用户可双击 `Launch-ZH-Dark.cmd`。其他系统使用 Java 21 或更新版本运行以下命令。

```sh
java -Dquerydelta.lang=zh -Dquerydelta.dark=true -jar QueryDelta-Desktop.jar
```

- **先试示例**。模拟日志的 SQL 从 9 条减到 2 条，但有一个模板的峰值从 35 ms 增至 285 ms。勾选增幅告警，保留 100 ms，双击异常行即可定位。
- **再试自己的日志**。普通 MyBatis 日志只统计条数。耗时检查需要带预编译模板的 P6Spy 单行 statement 日志。可按请求 ID 分别选择两次调用，命令行则比较整个文件。
- **查看真实测试报告**。包内两份 integration 报告来自 H2 内存库实验。取相同的 8 条结果，先查 ID 再逐条查明细执行了 9 条 SQL，改为批量查明细后执行 2 条。这个结果只说明该样例的查询次数变化。

## Beta feedback · 试用反馈

We are looking for five Java developers to try the beta. Please [open an issue](https://github.com/junli8387-prog/QueryDelta/issues/new) with your environment, expected result and what happened. Use synthetic examples only.

首轮想邀请 5 位 Java 开发者试用。欢迎在 Issues 留下所用版本、能否独立定位异常、哪一步最费时间。**请勿发布业务日志、原始 SQL、凭证、私人联系方式或含敏感信息的截图。**

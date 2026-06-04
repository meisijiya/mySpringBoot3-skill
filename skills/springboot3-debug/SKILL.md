---
name: springboot3-debug
description: Use when a Spring Boot 3.5+ Java 21 project fails to start, returns 500, throws NPE, or shows NoSuchBeanDefinitionException / ClassNotFoundException / Invalid bound statement / port already in use / BeanCreationException. Triggers on user pasting an exception stack trace, reporting 启动失败/报错/500/注入失败/接口报错, or describing broken behavior after a code change. Do NOT use for design questions, performance optimization requests, or new feature work (use springboot3-crud-gen).
---

# Spring Boot 3.5+ Java 21 调试器

## Overview

为 vibecoding 用户/初级开发者提供**纪律化**的 Spring Boot 调试流程。
**核心原则**："**先看堆栈 → 3 个假设 → 验证 → 最小修复**"。**禁止猜测后改代码**。

> 🔑 **防错点 8**：99% 的"AI 修 bug 翻车"都是因为没读堆栈就改代码。

---

## When to Use / When NOT to Use

### ✅ When to Use

- 用户**贴了异常堆栈**（带 `at com.xxx.yyy.zzz(File.java:123)` 那种）
- 用户说"启动不起来"、"跑不起来"、"接口 500"
- 用户说"改了 X 之后崩了"
- 用户说"找不到 Bean"、"NPE"、"循环依赖"

### ❌ When NOT to Use

- 用户要"加个新功能" → 调 `springboot3-crud-gen`
- 用户要"优化性能" → 不在本 Skill，调通用性能分析
- 用户要"重构代码" → 单独讨论
- **本 Skill 不解决"为什么我的代码慢"**（性能问题）——只解决"为什么报错"

---

## 🚦 Workflow（**纪律化 6 步**）

> ⚠️ **防错点 8**：步骤 1-2 必做且**顺序不可颠倒**。先看堆栈，再列假设。

### 步骤 1：收集信息（**5 个必问**）

如果用户**没贴堆栈**，先问这 5 个问题（不要超过 5 个）：

| # | 必问问题 | 为什么要问 |
|---|---------|----------|
| 1 | **完整的异常堆栈**（`Caused by` 链要全） | 80% 的根因在 `Caused by` 最后一层 |
| 2 | **触发操作**（启动？调哪个接口？执行什么命令？） | 区分启动期错误 / 运行期错误 |
| 3 | **最近改了什么**（pom 加依赖？改 yml？加 @Service？） | 缩小嫌疑范围 |
| 4 | **Java 版本和 Spring Boot 版本**（`mvn -v` 输出） | 排除版本不兼容 |
| 5 | **profile 是哪个**（dev / prod） | 排除环境差异 |

> 💡 用户答"我不知道" / "贴的报错就这么点" → **停止**，告诉用户"必须先有完整堆栈才能诊断"，然后**直接给这条命令**让用户重跑：
>
> ```bash
> # 启动并把全部输出（含堆栈）重定向到 run.log
> mvn spring-boot:run > run.log 2>&1
> # 复制最后 50 行给 AI
> tail -n 50 run.log
> ```
>
> ⚠️ **不要凭一行 `Exception 类型: 消息` 就开始诊断**——RED baseline 翻车高发点。

### 步骤 2：读堆栈（**纪律核心**）

按这个顺序读，**不要跳步**：

```text
1. 最顶部 Exception 类型 → 这是表象（如 NullPointerException）
2. 顶部 message → 描述（如 "Cannot invoke ...")
3. 顶部几行 at com.your.code.(File.java:行号) → 这是**第一现场**（不一定是最深层）
4. Caused by: xxxException → 找**最后一个** Caused by（最深层根因）
5. 最后 Caused by 的 at 行号 → 真正的代码位置
6. 看这个 at 行的代码 → 这是**修复点**
```

**输出格式**（必须输出给用户）：

```text
📋 堆栈分析：
- 表象: [Exception 类型] [message]
- 第一现场: [类名].[方法] ([文件]:[行号])
- 根因（最深层 Caused by）: [Exception 类型] [message]
- 真正代码位置: [类名].[方法] ([文件]:[行号])
- 这一行做了什么: [用一句话解释代码意图]
```

### 步骤 3：3 个假设（**防错点 8 核心**）

读完堆栈后，**必须**列 3 个候选假设，**不要只列 1 个**：

```text
🔍 3 个候选假设（按可能性排序）：
1. [假设 A]（高可能，理由：堆栈提到 X）
2. [假设 B]（中可能，理由：用户最近改了 Y）
3. [假设 C]（低可能，理由：但不能完全排除 Z）
```

> ❌ **禁止**直接说"应该是 X 问题，我直接改"。必须**先列 3 个再验证**。

### 步骤 4：设计验证

对每个假设，写出**怎么验证它是/不是根因**：

```text
🧪 验证方案：
- 验证假设 1: [操作] → 期望看到 [现象]
- 验证假设 2: [操作] → 期望看到 [现象]
- 验证假设 3: [操作] → 期望看到 [现象]

最先做哪个验证？通常是 1（成本最低/信息最直接的）。
```

### 步骤 5：最小修复

修复时**只动 1 处**——不要顺手"重构"或"顺便优化"。

```text
🔧 最小修复：
- 改动文件: [文件路径]
- 改动行号: [行号]
- 改动前: [原代码]
- 改动后: [新代码]
- 为什么这样改: [1-2 句解释]
```

### 步骤 6：回归验证

- 重启 / 重跑 → 异常消失？
- **加一个回归测试**（防退化）—— 如果是 `RuntimeException` 类，加 `@Test(expected=...)` 或 `assertThrows`

---

## MUST DO

| # | 规则 | 对应防错点 |
|---|------|-----------|
| 1 | **没贴堆栈不要开始诊断** | 防错点 8 |
| 2 | **必须读到最后一级 Caused by** | 防错点 8 |
| 3 | **必须列 3 个假设**（不只 1 个） | 防错点 8 |
| 4 | **DB 相关错误先在 H2 复现** | 降低复现成本 |
| 5 | **修复只动 1 处**（不顺便重构） | 防止引入新 bug |
| 6 | **修复后必须给回归测试或验证清单** | 防止"修完又坏" |
| 7 | **Java 17 写的代码迁移到 21 后报错的场景**，先看 `pom.xml` 的 `<java.version>` | 版本不兼容 |
| 8 | **Stack Overflow / 循环依赖**，画依赖图给用户 | 防止"我猜" |
| 9 | **不修用户没问的地方** | 职责边界 |
| 10 | **输出最终诊断报告**（根因 / 修复 / 防退化） | 文档化 |

---

## MUST NOT DO

| # | 禁止行为 | 为什么 |
|---|---------|--------|
| 1 | ❌ **没看堆栈就猜原因** | 防错点 8：100% 会猜错 |
| 2 | ❌ **只列 1 个假设就开始改** | 容易"修 A 坏 B" |
| 3 | ❌ **让用户"试试看重启一下"**（堆栈没看之前） | 浪费用户时间 |
| 4 | ❌ **一次性建议改 3+ 个文件** | 违反"最小修复" |
| 5 | ❌ **建议加 try-catch 吞掉异常** | 隐藏问题不解决 |
| 6 | ❌ **建议"先注释掉这段代码"** | 治标不治本 |
| 7 | ❌ **诊断前先反问用户 10 个问题** | 最多 5 个 |
| 8 | ❌ **凭印象下结论**（"应该是 X"） | 永远要求"先验证" |
| 9 | ❌ **用 MySQL 报错信息直接推断** | MySQL 错误码和 H2 不同，先 H2 复现 |
| 10 | ❌ **改完不验证** | "我改完了应该可以了" = 翻车 |

---

## Quick Reference：常见错误 → 诊断 → 修复速查表

| 异常类型 | 常见根因 | 1 步定位 | 修复 |
|---------|---------|---------|------|
| `NoSuchBeanDefinitionException: No qualifying bean of type 'XxxService'` | ① Service 没加 `@Service`；② 包不在 `@SpringBootApplication` 扫描范围；③ 同名接口/实现没匹配 | 看堆栈提到的类名是否在 `@SpringBootApplication` 同包/子包 | 补 `@Service` / 改包结构 / 补 `@ComponentScan` |
| `ClassNotFoundException: org.springframework.web.servlet.DispatcherServlet` | pom 漏 `spring-boot-starter-web` | 看 pom 是否有 `web` starter | 补依赖 |
| `Invalid bound statement (not found): com.xxx.mapper.XxxMapper.method` | ① Mapper XML 没在 `resources/mapper/` 目录；② `application.yml` 没配 `mybatis-plus.mapper-locations`；③ 方法名拼错 | 看堆栈中的 mapper namespace 和 method 名 | 检查 yml 配置或加 `@MapperScan` |
| `Port 8080 was already in use` | 上一进程没杀干净 | `lsof -i:8080` / `netstat -tlnp` | `kill <PID>` 或改 `server.port` |
| `java: 错误: 无效的源发行版 17` | pom 写 17 但用 21 编译（或反过来） | `mvn -v` 看 Java 版本 | 统一 Java 21：`<java.version>21</java.version>` |
| `Field XxxMapper required a bean of type 'XxxMapper' that could not be found` | 漏 `@Mapper` 注解或 `@MapperScan` 没扫到 | 看 mapper 类注解 | 加 `@Mapper` 或在 Application 加 `@MapperScan` |
| `BeanCreationException: Error creating bean 'xxx': Requested bean is currently in creation` | 循环依赖（A→B→A） | 画依赖图 | ① `@Lazy` 注入；② 提取第三方类；③ 重构 |
| `NullPointerException at xxxService.xxx()` | Service 注入为 null（多半是直接 `new` 出来的） | 看 Service 是否用 `@Autowired` 或构造器注入 | 改用构造器注入 |
| `org.h2.jdbc.JdbcSQLSyntaxErrorException: Table "CUSTOMER" not found` | H2 没建表 / `schema.sql` 没加载 | 看 H2 Console 是否能连 | `application-dev.yml` 加 `spring.sql.init.mode: always` + 检查 schema.sql 路径 |
| `@Transactional 不生效` | ① 事务方法不是 public；② 自调用（A 调 A 的 B）；③ 异常被 try-catch 吞了 | 看方法签名 / 调用路径 | ① 改 public；② 拆 Service；③ 抛出去 |
| `Caused by: java.sql.SQLException: Access denied for user 'sa'` | yml 的 username/password 错 | 看 yml | 改对数据库密码 |
| `Whitelabel Error Page` | 漏 `@RestControllerAdvice` 或 Controller 路径错 | 看 URL 是否对 | 补 GlobalExceptionHandler |
| `java.lang.UnsupportedClassVersionError: ... has been compiled by a more recent version of the Java Runtime` | Java 17 编译的项目用 Java 11 跑 | `java -version` | 统一到 Java 21 |

---

## 实战：H2 复现流程（**DB 错误必走**）

如果错误涉及数据库（MySQL 报错、连接超时、表不存在等）：

```text
🔁 H2 复现流程：

1. 临时切换 profile：
   mvn spring-boot:run -Dspring-boot.run.profiles=dev

2. 用 dev 的 H2 重现报错：
   - 如果 dev 跑通 → 原 MySQL 配置问题（账号/密码/防火墙/字符集）
   - 如果 dev 同样报 → 代码问题，继续步骤 3

3. 在 H2 Console（http://localhost:8080/h2-console）查：
   - 表是否存在？
   - 数据是否符合预期？
   - SQL 执行计划？

4. 修复后，先在 H2 跑通，再切回 MySQL 验证
```

> 💡 **为什么优先 H2**？H2 零配置 + 内嵌 + 报错信息更清晰。MySQL 报错经常被驱动层吞掉关键信息。

---

## 实战：循环依赖（画依赖图）

**症状**：启动报 `BeanCreationException: ... currently in creation`

**步骤**：

```text
1. 找堆栈中所有的 bean 名（一般 2-3 个循环）
2. 画依赖图：
   ┌──────┐
   │ A ───┼──→ B
   │      │     │
   │      │     ↓
   │      │     C
   │      │     │
   │      │←────┘
   └──────┘
3. 找环路：A→B→C→A
4. 三选一：
   - 构造器注入加 @Lazy
   - 提取第三方类 X，让 A→X、B→X、A、B 互不依赖
   - 重构：A 不需要 B 完整功能，只用 B 的某个方法 → 拆接口
```

---

## 实战：迁移到 Java 21 的常见坑

| 报错 | 根因 | 修复 |
|------|------|------|
| `error: invalid target release: 17` | pom 写 17 但用 21 编译 | 改 `<java.version>21</java.version>` |
| `var` 关键字报"cannot infer type" | 初始化值为 lambda / null | 显式声明类型 |
| `Record` 字段无法 set | Record 不可变 | 用 class / 加 @Data Lombok |
| `sealed interface` 子类不在同 module | Java 21 收紧 sealed 限制 | 同 module / 同 package |
| 虚拟线程 `Thread.ofVirtual()` 报 `UnsupportedOperationException` | 没用 Java 21 跑 | `java -version` 必须 21.x |

---

## 实战：诊断报告模板（输出给用户）

```text
📋 诊断报告
━━━━━━━━━━━━━━━━━━━━━━━━━━
1. 现象：[用户原话描述]
2. 根因：[1-2 句解释]
3. 触发条件：[什么操作/配置会触发]
4. 修复：[改了哪个文件/行]
5. 回归测试：[怎么验证不再发生]
6. 类似陷阱：[用户应该知道的 1 个相关坑]
━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Common Mistakes

| # | 症状 | 修复 |
|---|------|------|
| 1 | 用户贴了堆栈但 AI 跳过直接说"可能是 X" | **强制先列 3 个假设**，不能跳步 |
| 2 | 用户问"我重启了还报错" | 重启不解决配置错误；让用户把启动日志也贴出来 |
| 3 | AI 建议加 try-catch 吞异常 | **禁止**——异常必须显式处理或抛给 GlobalExceptionHandler |
| 4 | AI 一次性建议改 5 个文件 | **最小修复**：只动 1 处，其他单独讨论 |
| 5 | AI 反复反问用户 5+ 轮才动手 | 5 个必问问题一次性问完 |
| 6 | 用户说"我加了 @Service 还是报错" | 99% 是包不在 `@SpringBootApplication` 扫描范围——画包结构图给用户看 |
| 7 | 用户在 prod 报错但 dev 跑通 | 这是 MySQL 配置问题（账号/密码/字符集）；切回 dev debug 后再处理 prod |
| 8 | 用户问"为什么我的 @Transactional 没生效" | 三选一：方法非 public / 自调用 / 异常被吞；让用户贴方法签名 |
| 9 | 用户问"为什么 dev 跑得好好的 jar 包跑不起来" | 99% 是 prod profile 没切换；启动时加 `--spring.profiles.active=prod` |
| 10 | AI 让用户"再加个 log 看看" | 不解决问题；直接看堆栈最深层 Caused by |

---

## 🔗 与其他子 skill 的衔接

| 完成后下一步 | 调谁 |
|------------|------|
| 修完要加新功能 | `springboot3-crud-gen` |
| 修完想部署 | `springboot3-deploy` |
| 发现是项目骨架问题（如缺 `GlobalExceptionHandler`） | 调 `springboot3-quickstart` 补 |

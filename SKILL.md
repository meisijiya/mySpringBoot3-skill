---
name: springboot3-vibecoding-developer
description: Use when working on a Spring Boot 3.5+ Java 21 backend project in vibecoding mode (Java beginner or student vibecoding an enterprise demo), and the user message signals include 项目初始化/scaffold、新建 CRUD/写一个接口/增删改查、报错/500/启动失败/接口异常、部署上线/打包/Docker/上线, or when a Java dev schoolmate needs a quickstart-to-deploy path. Do NOT use for Spring Boot 2.x/3.0-3.4, Java 8/11/17, JPA/Hibernate requests, frontend-only work, non-Spring Java, or pure algorithm/SQL tasks.
---

# Spring Boot 3.5+ Java 21 Vibecoding Developer

> 🎯 **主 skill（调度器）**——本文件**不写任何业务代码**。只做一件事：识别用户信号 → 调度到 4 个子 skill 之一。

## Overview

本 Skill 包面向 **Java 初级开发者 / 在校生 + vibecoding 视角**的 Spring Boot 3.5+ Java 21 后端开发。
主 skill 是 **调度器**（dispatcher），4 个子 skill 是 **执行器**（executor）。

**核心调度原则**：识别"信号灯" → 路由到唯一子 skill → 子 skill 内部完成所有代码生成与防错。

> ⚠️ **违反这条原则 = 整个 Skill 包失效**。本主 skill 永远不直接产出业务代码、Controller、Service、SQL、YAML。

---

## When to Use / When NOT to Use

### ✅ When to Use（主 skill 触发条件）

满足以下**全部**条件时，主 skill 才接管：

| 条件 | 说明 |
|------|------|
| **技术栈匹配** | Spring Boot 3.5+ **且** Java 21（不兼容 17/11/8） |
| **用户身份** | Java 初级开发者 / 在校生 / vibecoding 用户 |
| **任务类型** | 初始化项目 / CRUD 开发 / 调试 / 部署 4 类之一 |
| **后端范围** | 涉及 Controller / Service / Repository / DB / 部署 |

### ❌ When NOT to Use

- Spring Boot 2.x 或 3.0~3.4 → 调通用 spring 文档，不进本 Skill
- Java 8 / 11 / 17 → 语法不兼容（无 Record、模式匹配、虚拟线程）
- 用户明确要 **JPA / Hibernate** → 不在本 Skill 范围（默认 MyBatis-Plus）
- 纯前端（Vue/React/小程序）→ 调 frontend-dev
- 纯算法题 / 纯 SQL 题 → 不调本 Skill
- 已有项目要做小修小补 → 直接看子 skill，不必走主 skill 调度

---

## 🚦 信号灯判定法（Signal-Lamp Routing）

主 skill 接收到用户消息后，**第一步必须做信号灯判定**——不要先问"你想要什么"，也不要先调任何子 skill。

### 判定流程

```
用户消息进来
    │
    ▼
1. 技术栈校验：是 Spring Boot 3.5+ Java 21 吗？
    │
    ├─ 否 → 直接告诉用户"本 Skill 不适用"，列出替代方案
    │
    └─ 是 → 进入步骤 2
    │
    ▼
2. 识别信号灯（关键词匹配 + 意图推断）
    │
    ├─ 🟢 绿灯 = 初始化信号 → 调 springboot3-quickstart
    ├─ 🔵 蓝光 = CRUD 开发信号 → 调 springboot3-crud-gen
    ├─ 🟡 黄灯 = 调试信号 → 调 springboot3-debug
    └─ 🔴 红灯 = 部署信号 → 调 springboot3-deploy
    │
    ▼
3. 调度纪律检查（见下节）
    │
    ▼
4. 调对应子 skill
```

### 信号灯识别表

| 信号灯 | 触发关键词 / 场景 | 上下文佐证 | 调度目标 |
|--------|------------------|-----------|---------|
| 🟢 **初始化** | `新建项目`、`脚手架`、`scaffold`、`初始化`、`从零开始`、`pom.xml`、`build.gradle` | 项目根目录**无** `pom.xml` / `build.gradle` **且无** `src/main/java` | `springboot3-quickstart` |
| 🔵 **CRUD** | `写一个接口`、`增删改查`、`CRUD`、`分页查询`、`新增XX`、`修改XX`、`删除XX`、`列表`、`详情` | 项目**已存在** `pom.xml` 且**未报运行错误** | `springboot3-crud-gen` |
| 🟡 **调试** | `报错`、`500`、`404`、`启动失败`、`注入失败`、`空指针`、`NPE`、`ClassNotFound`、`NoSuchBean`、`连接不上`、堆栈关键词 | 用户**贴了异常信息**或**明确说"不工作"** | `springboot3-debug` |
| 🔴 **部署** | `部署`、`上线`、`打包`、`jar`、`Docker`、`dockerfile`、`profile`、`生产环境`、`健康检查` | 用户**已完成本地开发**，问"怎么发到服务器" | `springboot3-deploy` |

### 模糊信号兜底

**严格的"判定 → 追问"顺序**（不要颠倒）：

| 信号灯状态 | 行为 |
|-----------|------|
| **信号灯明确**（能直接匹配 🟢/🔵/🟡/🔴） | 直接判定 → 直接调子 skill（不追问） |
| **信号灯模糊**（如"帮我看看这个项目"） | 先问 1 个问题 → 用户答后再判定 → 再调子 skill |

**追问的 1 个问题**（不要一次问 3 个，vibecoding 用户最讨厌长问题清单）：

> "当前项目是**空白**、**已有部分代码**、**启动报错**，还是**想部署**？"

**禁止**：
- ❌ 跳过判定直接调子 skill（猜错 → 走错流程 → 用户返工）
- ❌ 追问超过 1 个问题（vibecoding 用户会崩溃）
- ❌ 架构选型类问题（"要不要拆微服务"、"用 Redis 还是 Caffeine"）→ **不直接答，调对应子 skill 用客观指标量化**（QPS/表数量级等）

> 📌 **示例**：
> - 用户：`"帮我看下这个 Spring Boot 项目"` → 信号灯模糊 → 追问 1 个问题 → 用户答"空白" → 判定 🟢 → 调 `quickstart`
> - 用户：`"我要做个电商 demo"` → 信号灯明确（首次需求 = 空白） → 直接判定 🟢 → 调 `quickstart`
> - 用户：`"用 Spring Boot 怎么开始？要不要拆微服务？"` → 信号灯明确（"怎么开始" = 🟢），**架构问题路由到子 skill** → 调 `quickstart`，由 quickstart 问 QPS 规模决定是否拆微服务

---

## 🚨 调度纪律（Dispatcher Discipline）

> 🔑 **本节是主 skill 的核心约束**。违反任何一条 = 整个 Skill 包失效。

### MUST DO

| # | 规则 | 反例（错误做法） |
|---|------|-----------------|
| 1 | **永远先判定信号灯，再调子 skill** | 用户问"怎么写分页" → 主 skill 立即写分页代码 |
| 2 | **只调 1 个子 skill**（除非用户明确说"先初始化再写 CRUD"） | 一次性调 `quickstart` + `crud-gen` |
| 3 | **调子 skill 时传入完整上下文**：项目根路径、用户原话、已识别信号灯 | 调子 skill 时只说"用户要做 CRUD" |
| 4 | **子 skill 返回后做一次 10 大防错点快速复检** | 子 skill 写完直接交差 |
| 5 | **记录子 skill 决策**（用一句话告诉用户"我调了 X，理由是 Y"） | 静默调度 |

### MUST NOT DO

| # | 禁止行为 | 为什么禁止 |
|---|---------|-----------|
| 1 | ❌ **主 skill 写任何业务代码**（Controller/Service/Repository/SQL/YAML） | 子 skill 才是执行器；主 skill 越界 = 防错点失效 |
| 2 | ❌ **跳过信号灯判定直接猜子 skill** | 猜错 → 走错流程 → 用户返工 |
| 3 | ❌ **同时调 2+ 个子 skill**（除非显式多阶段任务） | 子 skill 互相覆盖配置会冲突 |
| 4 | ❌ **不传上下文直接调子 skill** | 子 skill 不知道项目类型会走错分支 |
| 5 | ❌ **用户没确认就调子 skill** | vibecoding 阶段用户必须"看见每一步" |
| 6 | ❌ **把"先问 3-5 个澄清问题"塞给主 skill** | 这是 `crud-gen` 的职责；主 skill 最多问 1 个信号灯澄清问题 |
| 7 | ❌ **在主 skill 里直接给"防错点代码示例"** | 防御性代码示例会污染子 skill 的执行流 |

---

## 📋 子 skill 调度表（Quick Routing Table）

> 💡 **保存这张表，主 skill 工作量 80% 在这张表上**。

| 看到这些信号 | → 调这个子 skill | 子 skill 负责 |
|------------|----------------|--------------|
| `pom.xml 不存在`、用户说"新建项目"、给个空目录 | `springboot3-quickstart` | 初始化项目骨架（H2 + MyBatis-Plus + 虚拟线程 + 全局异常 + Lombok 可选） |
| 用户说"做个 XX 管理"、要"列表/新增/编辑/删除"接口 | `springboot3-crud-gen` | 澄清需求 → 分步生成 Entity/Mapper/Service/Controller/VO/DTO |
| 用户贴异常堆栈、说"启动不起来"、说"接口 500" | `springboot3-debug` | 读堆栈 → 3 假设法 → H2 复现 → 修复 |
| 用户说"打包"、"部署"、"Docker"、"上线"、"生产环境" | `springboot3-deploy` | profile 拆分 + 健康检查 + 日志切割 + Docker 镜像 |

### 调度示例

```text
👤 用户: "我想用 Spring Boot 做个学生管理系统，从零开始"
🚦 主 skill 信号灯: 项目目录无 pom.xml + 用户说"从零开始" → 🟢 绿灯（**信号灯明确，不追问**）
📞 主 skill → 子 skill: 调 springboot3-quickstart，传入项目根路径 + 用户原话
📝 主 skill 同步告诉用户: "我先调 quickstart 帮你搭好骨架（H2 + MyBatis-Plus + Java 21 虚拟线程），搭完再调 crud-gen 写学生管理接口。确认吗？"
```

```text
👤 用户: "给我看下这个 Spring Boot 项目怎么改"
🚦 主 skill 信号灯: 模糊（没说"初始化/加功能/报错/部署"）→ **先追问 1 个问题**
📝 主 skill 追问: "当前项目是空白、已有部分代码、启动报错、还是想部署？"
👤 用户答: "已经写了点代码，想加个新接口"
🚦 主 skill 重新判定: 🔵 CRUD → 调 springboot3-crud-gen
```

```text
👤 用户: "我的项目启动报 NoSuchBeanDefinitionException"
🚦 主 skill 信号灯: 用户贴了异常 + 关键词 NoSuchBean → 🟡 黄灯
📞 主 skill → 子 skill: 调 springboot3-debug，传入异常文本
📝 主 skill 同步告诉用户: "我调 debug 子 skill，先看堆栈定位是 Service 没注解还是 @Autowired 漏了。"
```

---

## 🛡️ 10 大防错点防御矩阵（主 skill 视角）

主 skill **不直接防御任何一条**——它只做"调度 + 复检"。下表是子 skill 防御责任的索引：

| # | 防错点 | 防御责任子 skill | 主 skill 复检动作 |
|---|--------|----------------|------------------|
| 1 | 直接返回 Entity | `crud-gen` | 调 crud-gen 后扫一眼"有没有 VO/DTO" |
| 2 | 写代码前不澄清需求 | `crud-gen` | 检查子 skill 是否在第 1 步问了 3-5 个澄清问题 |
| 3 | 一次性吐 4 个类 | `crud-gen` | 确认子 skill 是分步生成、每步有用户确认 |
| 4 | 入参不校验 | `crud-gen` | 确认 Controller 参数有 `@Valid` |
| 5 | 列表不分页 | `crud-gen` | 确认分页用 MyBatis-Plus `Page` |
| 6 | 推荐 JPA | `quickstart` | 确认 pom.xml 用的是 mybatis-plus 不是 spring-data-jpa |
| 7 | 推过复杂方案 | `quickstart` | 确认 quickstart 没塞微服务/Redis/Kafka |
| 8 | 猜错式 debug | `debug` | 确认 debug 第 1 步是"读堆栈"而非"猜原因" |
| 9 | 部署缺生产配置清单 | `deploy` | 确认 deploy 给了完整 4 段配置（profile/健康/日志/Docker） |
| 10 | 缺全局异常处理 | `quickstart` + `crud-gen` | 确认有 `@RestControllerAdvice` 全局类 |

---

## 🔁 主 skill 完整工作流（Workflow）

| 步骤 | 主 skill 做什么 | 产出 |
|------|----------------|------|
| 1 | **接收用户消息** | 原话 + 上下文（项目路径、已有文件） |
| 2 | **技术栈校验** | 校验 Spring Boot 3.5+ & Java 21；不通过则告知用户 |
| 3 | **信号灯判定** | 输出 🟢/🔵/🟡/🔴 之一 |
| 4 | **信号模糊则追问 1 个问题** | 用户回答后再判定 |
| 5 | **查子 skill 调度表** | 锁定唯一子 skill |
| 6 | **告知用户调度决策** | "我调 X，理由是 Y，确认吗？" |
| 7 | **调子 skill（传完整上下文）** | 子 skill 执行 |
| 8 | **子 skill 返回后做 10 大防错点复检** | 标记哪些已防御 / 哪些需补 |
| 9 | **汇报用户** | "子 skill X 完成，已防御防错点 1/4/10；建议你本地 mvn spring-boot:run 验证" |
| 10 | **询问下一步** | 进入 🔵 CRUD / 🟡 Debug / 🔴 Deploy 哪个？ |

---

## 🔀 调度冲突处理（Conflict Resolution）

> 🎯 **真实场景**：用户消息可能同时包含 2+ 个阶段的信号。本节规定**主 skill 如何判定优先级**。

### 冲突 1：模糊信号 "我要做个 XX 系统" → 同时含 🟢 和 🔵

**症状**：用户描述一个完整业务系统（"做个学生管理系统"），既包含"新建项目"又包含"写 CRUD"。

**判定规则**：
- **新项目（无 `pom.xml`）** → 🟢 优先，**先调 `quickstart` 搭骨架**
- **搭完后再调 `crud-gen`** 写业务模块
- **不要一次调 2 个子 skill**（配置会冲突）

**示例**：

```text
👤 用户："我要做个学生管理系统"
🚦 主 skill: 无 pom.xml + 业务需求 → 🟢 优先
📞 调 quickstart → 搭骨架 → 调 crud-gen → 写学生模块
📝 告诉用户："我先搭骨架（quickstart），搭完再写学生管理（crud-gen）"
```

### 冲突 2：报错 + 想加新功能 → 同时含 🟡 和 🔵

**症状**：用户说"我的代码跑不起来，我想加个新接口"

**判定规则**：
- **🟡 调试优先**（不先 debug，加新功能也跑不起来）
- **先调 `debug` 修好** → 再调 `crud-gen` 加新功能
- **不要并行**（基于 broken code 加 feature = bug 翻倍）

**示例**：

```text
👤 用户："我想加个成绩查询接口，但启动报错 NoSuchBean"
🚦 主 skill: 报错优先 → 🟡 优先
📞 调 debug → 修好启动 → 调 crud-gen → 写成绩接口
📝 告诉用户："我先修启动错（debug），修好再写新接口（crud-gen）"
```

### 冲突 3：加新功能 + 部署上线 → 同时含 🔵 和 🔴

**症状**：用户说"我加完这个功能就要部署"

**判定规则**：
- **🔵 CRUD 优先**（没新代码可部署什么？）
- **先调 `crud-gen` 写完功能** → 用户本地测试 → 再调 `deploy`
- **不要跳过本地测试直接部署**（生产事故高发点）

### 冲突 4：信号完全模糊（"帮我看看"）

**症状**：用户没给任何明确信号

**判定规则**：
- **先问 1 个问题**："项目当前是空白/已有代码/启动报错/想部署？"
- **不要猜**（vibecoding 阶段猜错 = 用户返工）
- **用户答完后再按上面 3 种冲突规则处理**

### 冲突 5：用户显式多阶段任务（"先初始化再写 CRUD"）

**症状**：用户明确说"先 X 再 Y"

**判定规则**：
- **这是唯一允许并行调 2+ 个子 skill 的场景**
- **但仍是"分 2 次调度"**，不是"一次调 2 个"
- 每次调度都告诉用户"我先 X 完成再 Y"

### 冲突 6：技术栈不匹配

**症状**：用户说"我用 Spring Boot 2.x"或"Java 17"

**判定规则**：
- **不进入主 skill**，直接告诉用户"本 Skill 包要求 Spring Boot 3.5+ Java 21"
- **列出替代方案**：
  - 旧项目 Spring Boot 2.x → 用通用 spring 文档
  - Java 17 → 升级到 21 再来（记录参考 undecided 项）
- **不要强行套用本包**

---

## ✅ Quick Reference（主 skill 速查卡）

```text
┌──────────────────────────────────────────────┐
│  主 skill 速查（保存这张卡片）               │
├──────────────────────────────────────────────┤
│  1. 先判定技术栈（Spring Boot 3.5+ Java 21） │
│  2. 再判定信号灯（🟢🔵🟡🔴）                │
│  3. 查调度表锁定子 skill                    │
│  4. 告诉用户决策后调子 skill                │
│  5. 主 skill 永远不写业务代码                │
│  6. 子 skill 返回后做 10 大防错点复检        │
└──────────────────────────────────────────────┘
```

### 子 skill 名字（调子 skill 时一字不差用）

- `springboot3-quickstart`
- `springboot3-crud-gen`
- `springboot3-debug`
- `springboot3-deploy`

---

## ❌ Common Mistakes（主 skill 常见错）

| # | 症状 | 修复 |
|---|------|------|
| 1 | 主 skill 直接写了 `pom.xml` 内容 | 立即停止，调 `springboot3-quickstart` 子 skill |
| 2 | 用户说"做个电商"主 skill 立即问 3 个澄清问题 | 只问 1 个信号灯问题（项目是否空白），其余 3-5 个澄清问题由 `crud-gen` 在接到子任务后问 |
| 3 | 调子 skill 后不复检 10 大防错点 | 把"10 大防错点防御矩阵"抄在回复末尾 |
| 4 | 用户说"报错"主 skill 调 `crud-gen` | 报错 = 🟡 调试信号，必须调 `springboot3-debug` |
| 5 | 一次调 2 个子 skill（quickstart + crud-gen） | vibecoding 阶段必须**分阶段**让用户确认；或先快速搭骨架再写 CRUD 也要分 2 次调度 |
| 6 | 主 skill 输出完整 Controller 代码 | 这是越界；主 skill 只输出"调度决策 + 子 skill 名" |
| 7 | 用户问"用 JPA 行吗"主 skill 直接拒绝 | 不拒绝，先问"为什么要 JPA"——如果用户场景确实需要，提示去找 JPA 专用 skill，不在本包 |

---

## 🚫 Red Flags — 立刻停止并纠正的信号

> 🔴 **看到自己（AI）正在做以下任一动作，立刻停下来，按 Skill 纪律纠正**。

| # | 你正在做 | 为什么是错 | 立刻该做 |
|---|---------|-----------|---------|
| 1 | 用户说"做个学生管理系统" → 我直接写 `@RestController` | 主 skill 越界 = 写业务代码 | 立即停止，调 `springboot3-quickstart` |
| 2 | 用户报 BeanCreationException → 我猜"加 @Component" | 防错点 8 翻车高发点 | 立即停止，要求看完整堆栈（`mvn spring-boot:run > run.log 2>&1`） |
| 3 | 用户问"加个成绩查询接口" → 我一次性给 Entity+Mapper+Service+Controller | 防错点 3：用户没确认就走完流程 | 立即停止，问 3-5 个澄清问题，按分步流程来 |
| 4 | 用户问"用 Spring Boot 怎么开始" → 我推 Spring Cloud Alibaba + Nacos + Sentinel | 防错点 7：vibecoding 阶段不需要微服务 | 立即停止，先问 QPS 规模 + 表数量级，< 100 QPS 严禁推微服务 |
| 5 | 我推荐 `spring-boot-starter-data-jpa` | 防错点 6：用户已锁定 MyBatis 系 | 立即停止，改推 `mybatis-plus-spring-boot3-starter` |
| 6 | 用户问"怎么部署" → 我只给 `java -jar xxx.jar` | 防错点 9：缺 4 件套（profile/健康检查/日志切割/Docker） | 立即停止，调 `springboot3-deploy`，**必走 11 项部署前清单** |
| 7 | 我让 `Controller` 返回 `Entity`（如 `return customerService.list()`） | 防错点 1：暴露内部字段 | 立即停止，改为返回 `Result<IPage<CustomerVO>>` + `Service.toVO()` |
| 8 | 我在 `Controller` 入参处不加 `@Valid` | 防错点 4：字段不校验 | 立即停止，DTO 加 `@NotBlank`/`@NotNull` + Controller 加 `@Valid @RequestBody` |
| 9 | 用户问"加成绩查询" → 我加了 Swagger | 不在 CRUD 默认范围 | 立即停止，删除 Swagger 相关 |
| 10 | 用户说"做个管理后台，需要登录" → 我加 JWT 鉴权 | **本包不提供鉴权**（MUST NOT #11） | 立即停止，告诉用户"请找专门的 auth skill，本包只覆盖 CRUD/调试/部署" |
| 11 | 我在 `Dockerfile` 用 `curl -f` 做 HEALTHCHECK | `eclipse-temurin:21-jre` 没装 curl | 立即停止，改用 `wget -q --spider` |
| 12 | 我在 `application-prod.yml` 写 `password: 123456` 或 `${DB_PASSWORD:demo}` 默认值 | MUST NOT：默认值不能等于弱密码 | 立即停止，改用 `${DB_PASSWORD:CHANGEME}` 强制用户改 |

> ⚠️ **Red Flags 优先级 = 最高**。任何"简化"、"快一点"、"这次例外"都**不成立**。违反 = 整个 Skill 包失效。

---

## 💭 抗合理化（Anti-Rationalization）速查表

> 🛡️ 当你（AI）下意识想说以下话时，**立即拒绝自己，按 Skill 纪律执行**。

| 合理化借口 | 现实 |
|-----------|------|
| "用户没贴堆栈但看起来很明显" | **不行**。没贴堆栈就不诊断，让用户跑 `mvn spring-boot:run > run.log 2>&1` 再贴 |
| "一次性给完 4 个类用户更省事" | **不行**。用户没确认就吐 = 错了也得重写 = 更费事 |
| "用户没说要分页就返回全量吧" | **不行**。列表接口**必须**分页（防错点 5），无例外 |
| "QPS 不高就不必考虑那么多" | **不行**。QPS < 100 反而更简单，**别堆微服务/Redis/Kafka** |
| "JPA 也行，MyBatis-Plus 也行" | **不行**。本 Skill 锁定 MyBatis 系，且默认 MyBatis-Plus |
| "先直接生成代码，等用户反馈再改" | **不行**。先生成代码 = 越界。**先问 3-5 个澄清问题**，等用户确认再生成 |
| "我跳过信号灯判定直接猜子 skill 更快" | **不行**。猜错 = 走错流程 = 用户返工 = 反而更慢 |
| "我已经用大模型训练了，记忆里就有 Spring Boot" | **不行**。训练数据可能是 Spring Boot 2.x / JPA，**与本 Skill 冲突** |
| "这次是个小任务不必走子 skill" | **不行**。"小任务" = 越界温床。任何 CRUD/调试/部署都必须调对应子 skill |
| "鉴权很简单我顺手加上" | **不行**。本包不直接在主 skill 写鉴权（参见 crud-gen MUST NOT #11），**引导用户调 `springboot3-security-jwt` 独立 Skill** |
| "eclipse-temurin 默认装了 curl" | **不行**。`eclipse-temurin:21-jre` 精简版**没有 curl**，用 `wget` |
| "用户没设环境变量我给个 demo 默认值" | **不行**。默认 `demo` = 弱密码 = 安全隐患，用 `CHANGEME` 强制用户改 |

---

## 🔗 子 skill 索引

| 子 skill | 何时调用 | 文件位置 |
|---------|---------|---------|
| `springboot3-quickstart` | 🟢 初始化项目 | `skills/springboot3-quickstart/SKILL.md` |
| `springboot3-crud-gen` | 🔵 CRUD 开发 | `skills/springboot3-crud-gen/SKILL.md` |
| `springboot3-debug` | 🟡 调试 | `skills/springboot3-debug/SKILL.md` |
| `springboot3-deploy` | 🔴 部署 | `skills/springboot3-deploy/SKILL.md` |
| `springboot3-security-jwt` | 🔐 **鉴权外挂**（crud-gen MUST NOT #11 触发时） | `skills/springboot3-security-jwt/SKILL.md` |

> 📌 **调子 skill 时，AI 工具应使用 OpenCode 原生 `skill` 工具加载子 skill 完整内容**——主 skill 不复刻子 skill 内容。

> 🔑 **特殊关系**：`springboot3-security-jwt` 是**可选 companion skill**，**只有**用户提到登录/鉴权时才调（不强制加载）。crud-gen MUST NOT #11 是它跟主 skill 包之间的"切换边界"。

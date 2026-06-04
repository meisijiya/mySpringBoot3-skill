# 🌱 Spring Boot 3.5+ Java 21 Vibecoding Skill

> **面向 Java 初级开发者 / 在校生 + vibecoding 视角** 的 Spring Boot 3.5+ Java 21 后端开发 Skill 包。
> 主 skill 做调度（信号灯 + 路由），4 个子 skill 各负责一阶段，可选鉴权外挂覆盖登录场景。

[![Status](https://img.shields.io/badge/status-experimental-orange)]()
[![Java](https://img.shields.io/badge/Java-21-blue)]()
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.12-green)]()
[![License](https://img.shields.io/badge/license-待定-lightgrey)]()

---

## ⚠️ 实验阶段声明

> 🚧 **本项目目前处于实验阶段，尚未得到落地验证**。所有内容（包括代码模板、决策表、MUST DO 纪律）均来自调研与设计，**未在生产环境中真实跑通**。  
> 我们**非常欢迎贡献**！请直接提 PR 或 Issue，或在 Discussions 讨论。详见末尾 [🤝 贡献指南](#-贡献指南)。

---

## 📖 项目介绍

这是一个 **OpenCode Skill 包**，给 AI 编程助手（如 OpenCode、Claude Code、Cline）提供 Spring Boot 3.5+ Java 21 后端开发的专业知识。**不是可直接运行的项目**，而是一组**结构化文档**：

- AI 工具按需加载 SKILL.md → 获得该领域的纪律、模板、避坑指南
- 用户用自然语言描述需求 → AI 按 Skill 流程生成代码、调试、部署

### 🎯 解决什么问题

| 痛点 | 本 Skill 的解法 |
|------|---------------|
| 初级 Java 开发者不知从哪开始 | 一句话需求 → 主 skill 信号灯判定 → 调度到对应子 skill |
| AI 生成的代码"能跑就行"，质量差 | 10 大防错点 + 12 条 Red Flags + 12 条抗合理化表 |
| 老教程用 `javax.*`、过时的 JPA | 锁定 Spring Boot 3.5+ Java 21 + MyBatis 系 |
| 一次性吐 4 个类，用户根本 review 不了 | 强制分步生成 + 每步用户确认 |
| AI 推过复杂方案（微服务/Redis/Kafka） | QPS + 表数量级双问决策，从简原则 |
| 部署缺生产配置清单 | 4 件套（profile/健康检查/日志切割/Docker）+ 11 项清单 |

### 🌟 核心特性

- **1 主 + 4 主子 + 1 鉴权外挂 = 5 个子 skill 协同**
- **10 大防错点 100% 防御**（已通过 5 个压力场景验证）
- **3 个 ORM 模板**（MyBatis-Plus 默认 / 手写 MyBatis / MyBatis-Flex）
- **Spring Security 6 + JJWT 0.12+** 鉴权外挂（毕设/课设友好）
- **中文为主 + 函数级注释**（AGENTS.md 要求）

---

## 👥 适用人群

### ✅ 强烈推荐

| 你是谁 | 你的痛点 | 本 Skill 如何帮 |
|--------|---------|---------------|
| **Java 初级开发者** | 不知项目从哪开始、怕写错 | 分阶段引导 + 强制澄清需求 + 防御反模式 |
| **在校大学生（毕设/课设）** | 要在 1-2 周内做出可演示系统 | 一键生成脚手架 + CRUD + 鉴权 |
| **vibecoding 用户** | 想"用自然语言驱动 AI 开发" | 阶段式 AI 协作 + 每步确认 |
| **培训机构讲师** | 想给学生统一项目规范 | 5 个 SKILL.md 即"项目开发手册" |

### ⚠️ 谨慎使用

| 你是谁 | 替代方案 |
|--------|---------|
| 资深 Java 工程师 | 觉得"约束太多"——本 Skill 偏向"防错"而非"性能优化" |
| 找"生产级架构" | 本项目**未落地验证**，生产请参考 mall-swarm / SpringBlade 等成熟项目 |
| 想学 Spring Boot 2.x | 本 Skill 锁定 3.5+ / Java 21，不兼容旧版 |

### ❌ 不适用

- Spring Boot 2.x / 3.0-3.4 项目
- Java 8 / 11 / 17
- 纯算法题 / 纯 SQL 题
- 前端项目（Vue/React/小程序）
- 非 Spring Boot Java 项目

---

## 🚀 用户如何快速上手

### 步骤 1：环境准备

```bash
# 1. 安装 JDK 21
java -version  # 看到 21.x 即可

# 2. 安装 Maven 3.9+
mvn -version

# 3. 准备 OpenCode / Claude Code / Cline 等支持 Skill 的 AI 工具
```

### 步骤 2：加载 Skill

将本项目克隆到你的 AI 工具能识别的 Skill 目录：

```bash
# OpenCode 默认 skills 目录
git clone https://github.com/<your-fork>/springboot3-skill ~/.config/opencode/skills/springboot3-skill

# Claude Code
git clone https://github.com/<your-fork>/springboot3-skill ~/.claude/skills/springboot3-skill

# 自定义目录（参考你的 AI 工具文档）
```

### 步骤 3：开始 vibecoding

打开 AI 工具，输入：

```text
我想用 Spring Boot 做个学生管理系统
```

主 skill 会自动：
1. ✅ 校验技术栈（Spring Boot 3.5+ Java 21）
2. 🚦 判定信号灯 = 🟢 初始化
3. 📞 调度 `springboot3-quickstart` 子 skill
4. 📝 输出目录结构 + 问你 2 个澄清问题（QPS 规模、表数量级）
5. ⚙️ 生成可运行骨架（`mvn spring-boot:run` 即可启动）

然后你可以继续说：

```text
加个学生管理模块
```
→ 🔵 调度 `springboot3-crud-gen`

```text
我的代码启动报错 BeanCreationException
```
→ 🟡 调度 `springboot3-debug`

```text
怎么部署到服务器
```
→ 🔴 调度 `springboot3-deploy`

```text
加个登录功能
```
→ 🔐 推荐调 `springboot3-security-jwt`（独立 Skill）

---

## 🏗️ 包结构

```
springboot3-skill/
├── SKILL.md                                # 🎯 主 skill（vibecoding 调度器）
├── README.md                               # 本文件
├── .gitignore
├── docs/                                   # 额外文档
│   └── integration-with-mylangchain4j-skills.md   # 与 mylangchain4j-skills 协同指南
└── skills/                                 # 4 主子 + 1 鉴权外挂
    ├── springboot3-quickstart/             # 🟢 ① 初始化项目
    │   └── SKILL.md
    ├── springboot3-crud-gen/               # 🔵 ② CRUD 开发
    │   ├── SKILL.md                        # 含第 0.5 步 ORM 选择
    │   └── templates/                      # 3 个 ORM 模板
    │       ├── mybatis-template.md         # 手写 MyBatis (XML)
    │       ├── mybatis-flex-template.md    # MyBatis-Flex 链式
    │       └── orm-compare-table.md        # 3 框架对比速查
    ├── springboot3-debug/                  # 🟡 ③ 调试
    │   └── SKILL.md
    ├── springboot3-deploy/                 # 🔴 ④ 部署
    │   └── SKILL.md
    └── springboot3-security-jwt/           # 🔐 ⑤ 鉴权外挂
        └── SKILL.md
```

---

## 🛠️ 关键技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Spring Boot | **3.5.12** | 统一版本（dev/prod 避免漂移） |
| Java | **21** | 虚拟线程 + Record Patterns |
| MyBatis-Plus | 3.5.15 | 默认 ORM（90% 场景） |
| MyBatis | 3.0.4 | 手写 XML 模式（复杂报表） |
| MyBatis-Flex | 1.11.7 | 链式 API 模式（备选） |
| Spring Security | 6.x | 鉴权 |
| JJWT | 0.12.6 | JWT 签发/解析 |
| dev DB | H2 | 零配置 |
| prod DB | MySQL | 生产标准 |

---

## 🎓 设计哲学

1. **最小可运行** — 80% 场景够用就好，**不堆微服务/Redis/Kafka**（vibecoding 阶段）
2. **分步生成** — 一次只生成一个类，**每步用户确认**（避免一次性吐 4 个类）
3. **ORM 默认 MyBatis-Plus** — 90% 场景够用，**不推荐 JPA**（学习曲线 + 国内生态）
4. **按领域分包** — `customer/order/...` 而非 `controller/service/...`
5. **防错优先于性能** — 10 大防错点 + 抗合理化表 = 防止初级开发者"能跑就行"烂代码
6. **生产级细节** — 密码 BCrypt、Token 轮换、虚拟线程、日志切割、HEALTHCHECK（wget 而非 curl）

---

## 🤝 协同 Skill（与 mylangchain4j-skills 完美互补）

### 📦 独立使用 vs 协同使用

> **重要**：两个 skill **既可独立使用，也可协同使用**——完全由你决定。

| 模式 | 用法 | 适用场景 |
|------|------|---------|
| **🟢 独立使用 springboot3-skill** | 只加载本 skill，做传统业务后台（学生/订单/图书/CRM） | 不需要 AI 能力的项目 |
| **🟢 独立使用 mylangchain4j-skills** | 只加载 LangChain4j skill，做纯 AI 应用 | 已有其他业务框架的项目 |
| **🟡🟢 协同使用（推荐）** | 两个 skill 同时加载，做"AI 增强业务应用" | AI 客服 / 智能 CRM / RAG 知识库 |

**好消息**：本 Skill 包可与你的另一个 LangChain4j Skill 套件 **mylangchain4j-skills**（[GitHub](https://github.com/meisijiya/mylangchain4j-skills)）**完美协同**！

### 7.5.1 关注点分工

| 关注点 | springboot3-skill（业务骨） | mylangchain4j-skills（AI 魂） |
|--------|---------------------------|------------------------------|
| **项目骨架 + CRUD** | ✅ | ❌ |
| **鉴权 + 部署 + 调试** | ✅ | ❌ |
| **LLM 调用（@AiService）** | ❌ | ✅ |
| **RAG / Tools / Memory / Agent** | ❌ | ✅ |
| **高并发（虚拟线程）** | ⚠️ 基础 | ✅ 专章 |

| 维度 | 对齐 |
|------|------|
| Java | 21+ ✅ |
| Spring Boot | 3.5+ ✅ |
| Maven | 3.9+ ✅ |
| 目标用户 | Java 初级 / 在校生 ✅ |
| TDD 流程 | RED-GREEN-REFACTOR ✅ |
| AI 工具 | OpenCode / Claude Code ✅ |

### 7.5.2 典型协同场景

AI 客服机器人、企业知识库 RAG、AI 增强 CRM、AI Agent 自动化、AI 实时聊天（高并发）。

📖 详细协同指南（统一 pom.xml 模板、生命周期分析、潜在冲突点）见 [`docs/integration-with-mylangchain4j-skills.md`](docs/integration-with-mylangchain4j-skills.md)。

---

## 📝 TDD 验证记录

| 阶段 | 产出 | 结果 |
|------|------|------|
| RED baseline | 5 个压力场景 | 发现 19 类错误 / 10 大防错点 |
| GREEN | 5 个 SKILL.md（~2000 行） | 防御 10/10 |
| GREEN 验证 | 5 个相同场景 + Skill | **100% 防御成功率** |
| REFACTOR | 9 处 surgical edits + Red Flags + 抗合理化 | 漏洞全收口 |

详见各 SKILL.md 的 "防御矩阵" 和 "抗合理化表" 章节。

---

## 🤝 贡献指南

**本项目非常欢迎贡献！** 当前处于实验阶段，任何形式的反馈都有价值：

### 🐛 报告问题

- 提 Issue 描述使用场景 + 期望行为 + 实际行为
- 如果是 baseline 翻车，请贴完整堆栈（`mvn spring-boot:run > run.log 2>&1`）

### 💡 提改进建议

- 在 Discussions 发起话题
- 标注类型：[模板] / [防错点] / [文档] / [争议]

### 🔧 提 PR

1. Fork 本仓库
2. 创建特性分支：`git checkout -b feat/my-improvement`
3. 遵循 **atomic commit 原则**（不同子 skill 单独 commit，不要 1 commit 兜底）
4. commit message 推荐格式：`feat(<子 skill 名>): <一句话描述>`
5. 提 PR，标题简洁，描述里关联相关 Issue

### 📚 贡献方向

| 优先级 | 方向 | 说明 |
|--------|------|------|
| ⭐⭐⭐ | **真实项目验证反馈** | 跑通 1-2 个项目后反馈哪些防错点缺失、哪些过度 |
| ⭐⭐⭐ | **更多 ORM 模板** | 如 Spring Data JPA、Hibernate 原生、jOOQ |
| ⭐⭐ | **国际化** | 英文版 SKILL.md（毕设英文答辩友好） |
| ⭐⭐ | **真实端到端测试** | 用 Testcontainers + mvn 跑通 quickstart → deploy 全链路 |
| ⭐ | **Springdoc 集成** | 调 crud-gen 时自动生成 Swagger 文档 |
| ⭐ | **K8s 部署模板** | 扩展 deploy 子 skill（当前仅支持 docker-compose） |
| ⭐ | **Sa-Token 替代** | 给"只想 10 行代码搞定登录"的用户 |

### 🚫 暂不接受

- 引入 Java 17 / Spring Boot 2.x 兼容（破坏设计）
- 微服务全套集成（违反"最小可运行"原则）
- 大型 ORM（如 Hibernate 全套）性能优化（超出 Skill 范围）

### 🌟 协同贡献（与 [mylangchain4j-skills](https://github.com/meisijiya/mylangchain4j-skills)）

| 优先级 | 方向 | 说明 |
|--------|------|------|
| ⭐⭐⭐ | **AI 增强端到端示例** | 跑通"AI 增强 CRM"，验证两 skill 协同 |
| ⭐⭐⭐ | **统一 pom.xml 模板** | Spring Boot BOM + langchain4j BOM + MyBatis-Plus 合并 |
| ⭐⭐ | **协同 README 章节** | 互相在 README 加"与 XX skill 协同使用"小节 |

---

## 📄 许可证

待定（建议 Apache-2.0，与 Spring Boot/MyBatis 生态一致）。

---

## 🙏 致谢

- 调研参考：[a-pavithraa/springboot-skills-marketplace](https://github.com/a-pavithraa/springboot-skills-marketplace)（Skill 设计范式）
- 实战参考：[macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm)、[chillzhuang/SpringBlade](https://github.com/chillzhuang/SpringBlade)（生产架构）
- 入门参考：[IAMLZY2018/XianYuAssistant](https://github.com/IAMLZY2018/XianYuAssistant)（零配置项目骨架）
- 官方文档：[Spring Boot 3.5.12 中文文档](https://www.spring-doc.cn/spring-boot/3.5.12/index.html)
- 鉴权参考：[Spring Security 6 官方](https://docs.spring.io/spring-security/reference/)、[JJWT 0.12+](https://github.com/jwtk/jjwt)

---

## 📬 联系方式

- 提 Issue / PR：GitHub Issues & Pull Requests
- 讨论：GitHub Discussions
- 邮件：见 GitHub Profile

---

> 🌱 **Spring Boot 3.5+ Java 21 Vibecoding Skill** — 让初级开发者也能站在全局视角做项目。

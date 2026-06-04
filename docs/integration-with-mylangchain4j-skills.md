# 🤝 与 mylangchain4j-skills 协同开发指南

> **背景**：本 Skill 包（springboot3-skill）专注于"传统业务后端"（CRUD/ORM/Auth/Deploy），你的另一个 Skill 包（mylangchain4j-skills）专注于"AI 能力"（LLM/RAG/Tools/Memory/Agent）。两者技术栈**100% 对齐**（Java 21+ / Spring Boot 3.5+ / Maven 3.9+），可**完美协同**。

---

## ✅ 兼容性矩阵

| 维度 | springboot3-skill | mylangchain4j-skills | 对齐？ |
|------|-------------------|----------------------|-------|
| Java | 21 | 21+ | ✅ |
| Spring Boot | 3.5.12 | 3.5+ | ✅ |
| Maven | 3.9+ | 3.9+ | ✅ |
| TDD 流程 | RED-GREEN-REFACTOR | RED-GREEN-REFACTOR | ✅ |
| 目标用户 | Java 初级 / 在校生 | Java 初级 / 在校生 | ✅ |
| AI 工具 | OpenCode / Claude Code | OpenCode / Claude Code / Cursor | ✅ |

---

## 🤝 互补关系

| 关注点 | springboot3-skill | mylangchain4j-skills |
|--------|-------------------|----------------------|
| **项目骨架** | ✅ 1 主 + 4 主子 + 1 鉴权外挂 | ❌ |
| **CRUD 模块**（MyBatis-Plus）| ✅ crud-gen | ❌ |
| **鉴权**（Spring Security + JWT）| ✅ security-jwt | ❌ |
| **部署**（Docker/profile/日志）| ✅ deploy | ❌ |
| **调试**（堆栈分析）| ✅ debug | ❌ |
| **LLM 调用**（@AiService）| ❌ | ✅ ai-services |
| **RAG**（向量检索）| ❌ | ✅ rag |
| **工具调用**（@Tool/MCP）| ❌ | ✅ tools-and-mcp |
| **多轮记忆**（@MemoryId/Redis）| ❌ | ✅ memory-patterns |
| **流式输出**（SSE）| ❌ | ✅ streaming-sse |
| **Agent 编排** | ❌ | ✅ agents-advanced |
| **高并发**（虚拟线程）| ⚠️ 提了虚拟线程 | ✅ concurrency-safety |
| **反模式防御** | 10 大防错点 | 18 条反模式 |

**一个完美项目 = springboot3-skill 做"骨"（业务+架构）+ mylangchain4j-skills 做"魂"（AI 能力）**。

---

## 🏗️ 完美项目架构示例：AI 增强型 CRM

```
ai-crm/  ← 你的项目
├── pom.xml                          # 统一 Spring Boot 3.5.12 BOM + langchain4j 1.15.1 BOM
├── src/main/java/com/example/aicrm/
│   ├── AicrmApplication.java
│   ├── common/                      # ✨ springboot3-skill 生成
│   │   ├── api/Result.java
│   │   ├── exception/GlobalExceptionHandler.java
│   │   └── security/JwtFilter.java  # ✨ security-jwt
│   │
│   ├── customer/                    # ✨ springboot3-crud-gen 生成
│   │   ├── Customer.java            # MyBatis-Plus
│   │   ├── CustomerMapper.java
│   │   ├── CustomerService.java
│   │   ├── CustomerController.java
│   │   └── dto/vo/...
│   │
│   ├── order/                       # ✨ springboot3-crud-gen 生成
│   │   └── ...
│   │
│   ├── ai/                          # ✨ mylangchain4j-skills 生成
│   │   ├── CustomerAssistant.java   # @AiService
│   │   ├── tools/
│   │   │   ├── CustomerQueryTool.java   # @Tool（调 customerService）
│   │   │   └── OrderQueryTool.java
│   │   ├── memory/
│   │   │   └── RedisChatMemoryProvider.java
│   │   └── rag/
│   │       └── ProductManualRetriever.java
│   │
│   └── config/
│       ├── SecurityConfig.java      # ✨ security-jwt
│       └── AiConfig.java            # ✨ mylangchain4j
│
└── src/main/resources/
    ├── application.yml              # ✨ springboot3-deploy
    └── prompts/
        └── customer-assistant.txt   # ✨ mylangchain4j 推荐外置
```

---

## 🔄 一个跨业务+AI 请求的生命周期

**场景**：用户问 AI 客服"帮我查客户张三最近 3 个月的订单"。

```text
👤 用户："帮我查一下客户张三最近 3 个月的订单"
   ↓
🔐 JwtFilter 验证 Token（springboot3-security-jwt）✅
   ↓
🎯 @AiService CustomerAssistant.chat(memoryId, userMsg)
   ↓
🧠 RedisChatMemoryProvider 加载历史（mylangchain4j-memory-patterns）✅
   ↓
🤖 LLM 推理：决定调用 @Tool CustomerQueryTool("张三")
   ↓
🛠️ CustomerQueryTool → customerService.getByName("张三")
   ↓
💾 MyBatis-Plus 查 MySQL（springboot3-crud-gen）✅
   ↓
🤖 LLM 拿到客户 ID → 调用 @Tool OrderQueryTool(customerId, 3months)
   ↓
📊 MyBatis-Plus 分页查询（springboot3-crud-gen）✅
   ↓
📝 LLM 总结 → SSE 流式返回（mylangchain4j-streaming-sse）✅
```

**完美协同**：5 个子 skill 共同完成一个跨"业务+AI"边界的请求！

---

## 📦 部署 Skill 的最佳实践

```bash
# 推荐：合并到同一个 ~/.agents/skills/ 目录
mkdir -p ~/.agents/skills/

# 1. 复制 springboot3-skill（注意：是按 skill 目录复制，不是整个 repo）
cp -r springboot3-skill/SKILL.md ~/.agents/skills/springboot3-vibecoding-developer/SKILL.md
mkdir -p ~/.agents/skills/springboot3-vibecoding-developer/skills
cp -r springboot3-skill/skills/* ~/.agents/skills/springboot3-vibecoding-developer/skills/

# 2. 复制 mylangchain4j-skills（已经是平铺结构）
cp -r mylangchain4j-skills/.agents/skills/* ~/.agents/skills/

# 3. 验证（看 AI 是否自动加载）
# 在 AI 工具中输入："列出你加载的 springboot3 相关 skill"
# 期望：返回 springboot3-vibecoding-developer + 5 个子 skill
```

---

## 🎯 常见"AI 增强场景"的 Skill 协同用法

| 场景 | 流程 |
|------|------|
| **AI 客服机器人** | quickstart → security-jwt（加登录）→ crud-gen（用户/会话表）→ mylangchain4j（@AiService + @MemoryId）→ deploy |
| **企业知识库 RAG** | quickstart → crud-gen（文档管理）→ mylangchain4j rag（向量检索）→ deploy |
| **AI 辅助 CRM** | quickstart → security-jwt（RBAC）→ crud-gen（客户/订单/产品）→ mylangchain4j tools（让 AI 查业务数据）→ deploy |
| **AI Agent 自动化** | quickstart → security-jwt → crud-gen（任务/调度表）→ mylangchain4j agents-advanced（多 Agent 编排） |
| **AI 实时聊天（高并发）** | quickstart → security-jwt（JWT）→ mylangchain4j streaming-sse（SSE） + concurrency-safety（虚拟线程 + Per-Session 锁） |

---

## ⚠️ 潜在冲突点

1. **Skill 目录约定不同**：
   - springboot3-skill：单包多子 skill（一个 `SKILL.md` + `skills/` 子目录）
   - mylangchain4j-skills：9 个独立 skill 平铺
   - **解决**：统一放 `~/.agents/skills/`（AI 工具都识别平铺结构）

2. **Maven 依赖 BOM**：
   - springboot3-skill 用 `spring-boot-starter-parent 3.5.12`
   - mylangchain4j-skills 用 `langchain4j-bom 1.15.1`
   - **解决**：用 `dependencyManagement` 统一管两个 BOM（详见下方"统一 pom.xml 模板"）

3. **Spring Boot 版本精度**：
   - springboot3-skill 锁 `3.5.12`
   - mylangchain4j-skills 写 `3.5+`
   - **解决**：以 springboot3-skill 的 3.5.12 为准（向下兼容 3.5+）

4. **ai/code 包路径**：
   - springboot3-skill 按领域分包：`customer/` / `order/`
   - mylangchain4j-skills AI 部分建议单独包：`ai/`
   - **解决**：业务用 `customer/` 等领域包，AI 工具类放 `ai/tools/`（避免污染业务包）

---

## 📋 统一 pom.xml 模板（待 subagent 调研后细化）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 1. Spring Boot 父 POM（springboot3-skill 锁定 3.5.12） -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.12</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>ai-crm</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>21</java.version>
        <mybatis-plus.version>3.5.15</mybatis-plus.version>
        <langchain4j.version>1.15.1</langchain4j.version>
        <jjwt.version>0.12.6</jjwt.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- 2. LangChain4j BOM（mylangchain4j-skills 推荐） -->
            <dependency>
                <groupId>dev.langchain4j</groupId>
                <artifactId>langchain4j-bom</artifactId>
                <version>${langchain4j.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- 3. 业务栈（springboot3-skill） -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
            <version>${mybatis-plus.version}</version>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- 4. 鉴权栈（springboot3-security-jwt） -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>${jjwt.version}</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>${jjwt.version}</version>
            <scope>runtime</scope>
        </dependency>

        <!-- 5. AI 栈（mylangchain4j-skills） -->
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-reactor</artifactId>  <!-- SSE 流式 -->
        </dependency>
    </dependencies>
</project>
```

> ⚠️ 实际依赖版本号待 LangChain4j 深度调研 subagent 回来后精确化（`bg_4ca36a9e` 在跑）。

---

## 🧪 TDD 协同验证（待 subagent 调研后细化）

设计"AI 增强型 CRM"的 3 个端到端测试场景：

1. **业务优先场景**：用户登录 → CRUD 客户 → 触发 AI 智能分类
2. **AI 优先场景**：用户对话 → AI 调用 @Tool 查业务数据 → 返回智能回答
3. **高并发场景**：1000 个用户同时调用 AI 客服 → 虚拟线程 + Per-Session 锁

每个场景都验证 springboot3-skill 的 10 大防错点 + mylangchain4j-skills 的 18 条反模式。

---

## 📌 给两个 Skill 维护者的建议

| 维度 | 建议 |
|------|------|
| **目录布局** | 都用 `~/.agents/skills/` 平铺结构 |
| **版本对齐** | springboot3-skill 写 `3.5.12`，mylangchain4j-skills 写 `>=3.5.0`（向下兼容） |
| **协同 README** | 互相在 README 加"与 XX skill 协同使用"小节 |
| **示例项目** | 一起维护一个"AI 增强 CRM"参考项目，跨两个 skill 的 TDD 验证 |

---

> **本节为协同初稿**，等 LangChain4j 版本对齐 subagent 回来后**精确化依赖版本号和潜在风险**。详见末尾 TODO。

---

## 🚀 5 步快速上手（30 分钟跑通 AI 增强 CRM Demo）

### Step 1：准备 Skill 目录（2 分钟）

```bash
# 1. 克隆两个 skill 仓库
git clone https://github.com/meisijiya/springboot3-skill.git
git clone https://github.com/meisijiya/mylangchain4j-skills.git

# 2. 合并到 ~/.agents/skills/（推荐路径）
mkdir -p ~/.agents/skills/

# springboot3-skill：把整个包作为 1 个主 skill 部署
mkdir -p ~/.agents/skills/springboot3-vibecoding-developer
cp springboot3-skill/SKILL.md ~/.agents/skills/springboot3-vibecoding-developer/
cp -r springboot3-skill/skills ~/.agents/skills/springboot3-vibecoding-developer/

# mylangchain4j-skills：9 个独立 skill 平铺
cp -r mylangchain4j-skills/.agents/skills/* ~/.agents/skills/

# 3. 验证
ls ~/.agents/skills/
# 期望看到：springboot3-vibecoding-developer/ + 9 个 langchain4j-* 子目录
```

### Step 2：在 AI 工具中触发协同加载（1 分钟）

打开 AI 工具（OpenCode/Claude Code），输入：

```text
我要做一个 AI 增强的 CRM 系统
```

主 skill 会自动：
1. 🚦 判定 🟢 初始化（无 pom.xml）
2. 📞 调 `springboot3-quickstart` → 生成项目骨架
3. 👤 "接下来加个客户管理模块" → 🔵 调 `springboot3-crud-gen`
4. 👤 "加个登录" → 🔐 调 `springboot3-security-jwt`
5. 👤 "让 AI 能查客户数据" → 触发 mylangchain4j-skills 加载
   - AI 自动加载 `langchain4j-ai-services`（地基）
   - AI 自动加载 `langchain4j-tools-and-mcp`（@Tool 调 customerService）
   - AI 自动加载 `langchain4j-memory-patterns`（@MemoryId 多轮记忆）
   - AI 自动加载 `langchain4j-concurrency-safety`（虚拟线程）
6. 👤 "部署到服务器" → 🔴 调 `springboot3-deploy`

### Step 3：填 1 个 API Key（1 分钟）

```bash
# 编辑 application.yml
vim src/main/resources/application.yml
```

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: "${OPENAI_API_KEY:sk-your-key-here}"   # ⚠️ 改这里
      model-name: gpt-4o-mini
      base-url: https://api.openai.com/v1
```

或者用国内模型（OpenAI 兼容模式）：

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: "${DASHSCOPE_API_KEY:sk-your-key-here}"
      model-name: qwen-turbo
      base-url: https://dashscope.aliyuncs.com/compatible-mode/v1
```

### Step 4：mvn 启动 + Postman 验证（5 分钟）

```bash
mvn spring-boot:run

# 浏览器访问：
# http://localhost:8080/actuator/health  → 看到 {"status":"UP"}
# http://localhost:8080/api/customers      → 看到 CRUD 接口
# http://localhost:8080/api/auth/login     → 登录拿 JWT
# http://localhost:8080/api/ai/chat        → AI 客服接口
```

### Step 5：跟 AI 协作调试 + 部署（20 分钟）

```text
"启动报 BeanCreationException"  → 🟡 springboot3-debug
"我的 AI 客服返回乱码"          → 🟡 切换到 mylangchain4j-debug 思维
"怎么打包 Docker"               → 🔴 springboot3-deploy
```

---

## ⚠️ 协同使用的 5 大常见坑

| # | 坑 | 现象 | 解决 |
|---|----|------|------|
| 1 | **AI 默认用 `ChatModel.chat(String)`** | mylangchain4j 18 条反模式第 1 条 | 主动要求："请用 `@AiService` 接口模式" |
| 2 | **AI 默认在 Controller 直接 `@Autowired ChatModel`** | 架构层级反模式 | 让 AI 走 AiService → Service → Controller 标准分层 |
| 3 | **AI 默认推 Redis 做缓存** | springboot3 防错点 7（vibecoding 阶段不需要） | 说"我项目 QPS < 100，不需要 Redis" |
| 4 | **AI 默认用 `synchronized` 锁** | 虚拟线程 Pin 风险 | 强调"用 ReentrantLock 或 Per-Session 锁" |
| 5 | **两个 skill 路径冲突** | springboot3 默认放 `~/.config/opencode/`，mylangchain4j 放 `~/.agents/` | 统一放 `~/.agents/skills/`（见 Step 1） |

---

## 🆚 与"只用 springboot3-skill"对比

| 维度 | 单独用 springboot3-skill | 协同用两 skill |
|------|------------------------|----------------|
| 业务功能 | ✅ CRUD/Auth/Deploy | ✅ CRUD/Auth/Deploy |
| AI 能力 | ❌ 完全没有 | ✅ LLM/RAG/Tools/Memory/Agent |
| 反模式防御 | 10 大防错点 | 10 大防错点 + 18 条反模式 |
| 适合项目 | 传统管理后台 | AI 增强型应用 |
| 典型场景 | 学生管理、图书管理 | AI 客服、智能 CRM、知识库 |

---

## 📚 进一步阅读

- mylangchain4j-skills 仓库：https://github.com/meisijiya/mylangchain4j-skills
- springboot3-skill 仓库：https://github.com/meisijiya/mySpringBoot3-skill
- LangChain4j 官方文档：https://docs.langchain4j.dev/
- Spring Boot 3.5.12 官方文档：https://www.spring-doc.cn/spring-boot/3.5.12/index.html

---

> **TODO**（等 2 个调研 subagent 回来后精确化）：
> 1. LangChain4j 1.15.1 vs Spring Boot 3.5.12 精确兼容矩阵
> 2. 2-3 个真实"AI 增强 Spring Boot"项目案例（mall-swarm 等是否用了 langchain4j？）
> 3. 3 个潜在风险点（vector store 协同、虚拟线程 Pin、Token 计费）
> 4. 完整 `pom.xml` 模板（带精确版本号和 import 顺序）

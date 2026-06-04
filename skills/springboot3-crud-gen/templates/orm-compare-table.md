---
name: orm-compare-table
description: Use when a vibecoding user is confused about which MyBatis-family ORM to choose (MyBatis / MyBatis-Plus / MyBatis-Flex) for springboot3-crud-gen. Provides a 1-page decision table covering 8 selection criteria, 5 common scenarios, and 3 anti-patterns. Triggers on "选哪个 ORM", "MyBatis 还是 MyBatis-Plus", "MyBatis-Flex 怎么样", or when the user asks to compare these three frameworks. Do NOT use for non-MyBatis ORMs (JPA, Hibernate) — springboot3-skill defaults to MyBatis family.
---

# MyBatis 系 3 框架对比速查表

> **本表用于**：`springboot3-crud-gen` 第 0.5 步 ORM 选择时的 1 页决策表。
> **结论先行**：80% 场景用 **MyBatis-Plus**（默认），复杂报表用手写 **MyBatis**，尝鲜可以用 **MyBatis-Flex**。

---

## 1️⃣ 8 维度对比表

| 维度 | MyBatis（手写） | MyBatis-Plus | MyBatis-Flex |
|------|----------------|--------------|--------------|
| **定位** | 原生框架，最灵活 | MP 增强版，开箱即用 | 新派链式 API，APT 增强 |
| **代码量** | 多 60% | 少 60% | 少 70% |
| **单表 CRUD** | 需手写每个 SQL | `BaseMapper` 一行调用 | `MybatisFlexMapper` 一行调用 |
| **复杂查询** | ✅ XML 表达力最强 | ⚠️ Wrapper 表达力有限（3 表 JOIN 很难写） | ✅ 链式 API + Relation 注解 |
| **动态 SQL** | `<if>/<where>/<foreach>`（学） | `LambdaQueryWrapper`（链式） | `QueryChain`（链式） |
| **分页** | `LIMIT offset, size` 或 PageHelper | `Page<T> + selectPage()` | `FlexPage` |
| **逻辑删除** | 每个 SQL 手动加 `AND deleted=0` | `@TableLogic` 一键 | `@Column(isLogicDelete = true)` 一键 |
| **代码生成** | ❌ 需手写 | ✅ AutoGenerator | ✅ APT 编译期生成 |
| **学习曲线** | 中（要学 XML 动态 SQL） | 低（链式 API 一致） | 低-中（链式 API，但资料少） |
| **社区资料** | 🟢🟢🟢🟢🟢 最多 | 🟢🟢🟢🟢🟢 最多 | 🟢🟢 较少 |
| **DBA 友好度** | ✅ XML 集中管理 | ❌ SQL 散落（Wrapper 自动生成） | ⚠️ 链式生成可读性中等 |
| **Spring Boot 3 适配** | `mybatis-spring-boot-starter 3.0.4` | `mybatis-plus-spring-boot3-starter 3.5.15` | `mybatis-flex-spring-boot-starter 1.x` |
| **Java 21 兼容** | ✅ | ✅ | ✅ |
| **License** | Apache-2.0 | Apache-2.0 | Apache-2.0 |

---

## 2️⃣ 5 场景决策树

```
你的模块 SQL 复杂吗？
├─ ❌ 简单（单表 CRUD + 1-2 条件过滤）
│   └─ ✅ 用 MyBatis-Plus（默认）
│        理由：代码量最少，BaseMapper 一行搞定
│
├─ 🟡 中等（多条件 + 1-2 个子查询 + 排序）
│   ├─ 团队熟 MP？  → MyBatis-Plus
│   └─ 团队想尝鲜？ → MyBatis-Flex
│
└─ 🔴 复杂（3+ 表 JOIN / 报表 / 强制 SQL 优化）
    ├─ DBA 要 review SQL？  → 手写 MyBatis（XML 集中）
    ├─ 性能极致优化？       → 手写 MyBatis（控制 SQL）
    └─ 想少写代码？         → MyBatis-Flex（链式 JOIN 略胜 MP）
```

### 具体场景举例

| 场景 | 选型 | 理由 |
|------|------|------|
| 毕设/课设（学生/图书/订单管理） | **MyBatis-Plus** | 90% 单表 CRUD，社区资料最多 |
| 后台管理（CRUD 为主） | **MyBatis-Plus** | 同上，配合代码生成器 5 分钟建模块 |
| 报表系统（多维聚合） | **手写 MyBatis** | DBA 需要 review XML，Druid 监控可视化 |
| 电商核心（订单 + 库存 + 支付 JOIN） | **手写 MyBatis** | 性能关键，SQL 优化空间大 |
| 数据中台（ODS/DWD 同步） | **手写 MyBatis** | 大批量 + 复杂 SQL，XML 易维护 |
| 内部工具（小团队快速迭代） | **MyBatis-Flex** | 链式 API 写起来爽，少量代码 |
| 想要"现代化链式风格" | **MyBatis-Flex** | 比 MP 更现代，但接受社区资料少 |

---

## 3️⃣ API 速查：MP → MyBatis → MyBatis-Flex 对照

> 当用户从一种 ORM 切换到另一种时，对照这张表即可。

| 操作 | MyBatis-Plus | 手写 MyBatis | MyBatis-Flex |
|------|-------------|-------------|--------------|
| **插入** | `mapper.insert(customer)` | `<insert id="insert">` + 写 SQL | `mapper.insert(customer)` |
| **按 ID 查** | `mapper.selectById(id)` | `<select id="selectById">` | `mapper.selectOneById(id)` |
| **按 ID 更新** | `mapper.updateById(c)` | `<update id="updateById">` | `mapper.update(c)` |
| **按 ID 删** | `mapper.deleteById(id)` | `<update id="logicDeleteById">` | `mapper.deleteById(id)` |
| **条件查（Lambda）** | `q.eq(Customer::getName, "张三").list()` | `<select>` + `<if>` | `QueryChain.of(mapper, Customer.class).where(Customer::getName).eq("张三").list()` |
| **模糊查** | `q.like(Customer::getName, keyword)` | `LIKE CONCAT('%', #{keyword}, '%')` | `.like(Customer::getName, keyword)` |
| **分页** | `Page<C> p = new Page<>(1,10); mapper.selectPage(p, q)` | `LIMIT size OFFSET offset` + count | `FlexPage.of(1, 10); mapper.paginate(page, q)` |
| **IN 查询** | `q.in(Customer::getId, ids)` | `<foreach collection="ids" ...>` | `.in(Customer::getId, ids)` |
| **逻辑删除** | `@TableLogic` + 全局配置 | 每个 SQL 加 `AND deleted=0` | `@Column(isLogicDelete=true)` + 配置 |
| **JOIN** | ❌ 需手写 SQL | ✅ XML JOIN | ⚠️ Relation 注解（不如 XML 灵活） |
| **子查询** | ❌ 需手写 SQL | ✅ `<select>` 嵌套 | ⚠️ 链式 subQuery 不直观 |

---

## 4️⃣ Starter 依赖坐标（Spring Boot 3.5 + Java 21）

```xml
<!-- MyBatis-Plus（默认） -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.15</version>
</dependency>
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-jsqlparser</artifactId>
    <version>3.5.15</version>  <!-- 分页插件需要 -->
</dependency>

<!-- 手写 MyBatis -->
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>3.0.4</version>
</dependency>
<!-- 可选：PageHelper -->
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
    <version>2.1.0</version>
</dependency>

<!-- MyBatis-Flex -->
<dependency>
    <groupId>com.mybatis-flex</groupId>
    <artifactId>mybatis-flex-spring-boot-starter</artifactId>
    <version>1.10.0</version>  <!-- 请用最新稳定版 -->
</dependency>
```

---

## 5️⃣ 3 个反模式警告

### ❌ 反模式 1：MP 项目里用 `@Select` 注解写所有 SQL

```java
// ❌ 错误：绕过了 MP 的设计初衷
@Mapper
public interface CustomerMapper extends BaseMapper<Customer> {
    @Select("SELECT * FROM customer WHERE name = #{name}")
    List<Customer> findByName(String name);
}
```

```java
// ✅ 正确：简单用 Wrapper
lambdaQuery().eq(Customer::getName, name).list();
```

### ❌ 反模式 2：手写 MyBatis 项目里 SELECT * + 写全字段

```xml
<!-- ❌ 错误：把每个简单查询都搬进 XML -->
<select id="selectById" resultType="Customer">
    SELECT id, name, phone, email, created_at, updated_at
    FROM customer WHERE id = #{id}
</select>
```

> ✅ 简单单表查询应该用 `JdbcTemplate` 或 MP 替代，XML 只写真正复杂的 SQL。

### ❌ 反模式 3：MyBatis-Flex 用链式写 5 表 JOIN

```java
// ❌ 错误：链式 API 写复杂 JOIN 难调试
QueryChain.of(mapper, Order.class)
    .leftJoin(User.class).on(...)
    .leftJoin(Address.class).on(...)
    .leftJoin(Product.class).on(...)
    .leftJoin(Inventory.class).on(...)
    .list();
```

> ✅ 5 表 JOIN 切到 XML 或手写 MyBatis，链式 API 适合"主表 + 1-2 个关联"。

---

## 6️⃣ 与 `springboot3-crud-gen` 衔接

**第 0.5 步（ORM 选择）标准话术**：

```text
🤖 在写代码前先确认 ORM 偏好：
"本模块用 MyBatis-Plus（默认，零 SQL）还是手写 MyBatis（XML 管理 SQL）或 MyBatis-Flex（链式 API）？"

- 选 MyBatis-Plus（80% 场景）→ 加载 crud-gen 主模板
- 选手写 MyBatis → 加载 templates/mybatis-template.md
- 选 MyBatis-Flex → 加载 templates/mybatis-flex-template.md（待补）

不确定？默认 MyBatis-Plus。
```

---

> **资料可信度**：
> - ✅ MyBatis-Plus v3.5.15 / `mybatis-plus-spring-boot3-starter` 坐标 → [baomidou.com](https://baomidou.com) 官方
> - ✅ MyBatis 3.0.4 坐标 → [mybatis.org](https://mybatis.org) 官方
> - ✅ MyBatis-Flex 1.x 坐标 → [mybatis-flex.com](https://mybatis-flex.com) 官方
> - 💡 决策评价、社区资料评分、反模式警告 → 基于 2024-2026 社区共识

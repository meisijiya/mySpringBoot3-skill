---
name: springboot3-crud-gen
description: Use when a vibecoding user wants to add a CRUD module to an existing Spring Boot 3.5+ Java 21 project, or when the message contains signals like 写一个接口/增删改查/新增XX/列表/分页查询/详情/修改/删除. Requires the project to already have a working pom.xml/build.gradle and a global @RestControllerAdvice. Do NOT use for scaffolding a new project (use springboot3-quickstart), fixing startup errors (use springboot3-debug), or generating non-CRUD modules like login/auth/upload (handle ad-hoc).
---

# Spring Boot 3.5+ Java 21 CRUD 生成器

## Overview

为已有 Spring Boot 3.5+ Java 21 项目**分步生成 CRUD 模块**。
**强制分层**：Entity ↔ Mapper ↔ Service ↔ Controller，每层只暴露"必须暴露"的字段给上层。

> 🔑 **核心原则**："**3-5 个澄清问题 → 分步生成 → 每步用户确认**"。绝不一次性吐 4 个类。

---

## When to Use / When NOT to Use

### ✅ When to Use

- 项目已存在 `pom.xml` 且有 `GlobalExceptionHandler`
- 用户要新增业务模块（"学生管理"、"订单管理"、"商品管理"）
- 用户要新增具体接口（"做个新增客户接口"、"做个客户列表分页"）
- 用户在已有 Entity 上要加 Controller / Service

### ❌ When NOT to Use

- 项目还是空白 → 调 `springboot3-quickstart`
- 用户报启动失败 / 注入失败 → 调 `springboot3-debug`
- 用户要部署 → 调 `springboot3-deploy`
- 用户要"加登录"、"加权限"、"文件上传"等非 CRUD 模块 → 单独问，按需生成（**不**走本 Skill 的 4 类模板）

---

## 🚦 Workflow（**核心：分步生成**）

> ⚠️ **防错点 3**：本 Workflow 严格禁止"一次性吐 4 个类"。每步用户必须确认或要求修改。

### 第 0 步：信号灯自检（**必做**）

- 项目根有 `pom.xml`？ ✅ / ❌
- 有 `com.example.demo.common.exception.GlobalExceptionHandler`？ ✅ / ❌
- 用户说要做 CRUD？ ✅ / ❌

任一 ❌ → **停止**，告诉用户先调 `springboot3-quickstart` 补齐骨架。

### 第 0.5 步：ORM 选择（**必做**）

> 🔑 **绝不替用户选 ORM**。在写代码前必须问清。

| 问题 | 用途 |
|------|------|
| **本模块用哪个 ORM 框架？** | 决定走哪个模板 |

**3 选 1**（参考 `templates/orm-compare-table.md`）：

| 选项 | 适用场景 | 加载模板 |
|------|---------|---------|
| **MyBatis-Plus**（默认 80%） | 单表 CRUD 为主，零 SQL | 走本 SKILL.md 主模板 |
| **手写 MyBatis（XML）** | 复杂报表 / 跨表 JOIN / DBA 要 review | 加载 `templates/mybatis-template.md` |
| **MyBatis-Flex** | 想要链式 API 风格 | 加载 `templates/mybatis-flex-template.md`（待补） |

**标准话术**：

```text
🤖 在写代码前先确认 ORM 偏好：
"本模块用 MyBatis-Plus（默认，零 SQL）还是手写 MyBatis（XML 管理 SQL）或 MyBatis-Flex（链式 API）？"
- 选 MyBatis-Plus（80% 场景）→ 走主模板
- 选手写 MyBatis → 加载 templates/mybatis-template.md
- 选 MyBatis-Flex → 加载 templates/mybatis-flex-template.md

不确定？默认 MyBatis-Plus。
```

**禁止**：
- ❌ 不问就默认用 MyBatis-Plus（剥夺用户选择权）
- ❌ 推荐 JPA/Hibernate（本 Skill 不覆盖）
- ❌ 同一模块混用 2 个 ORM（同 Entity 不能既 extends BaseMapper 又写 XML 覆盖）

### 第 1 步：澄清需求（**防错点 2**）

问用户 **3-5 个澄清问题**（**不要一次问 10 个**）。建议模板：

| # | 必问问题 | 用途 |
|---|---------|------|
| 0 | **是"只做查询"，还是"完整 CRUD（增删改查+列表+详情）"？** | 决定生成模板范围（查询接口 ≠ CRUD 模块，结构差很多） |
| 1 | **这个模块叫什么名字**？（英文小写，如 `customer`） | 决定包名 `com.example.demo.<模块>` |
| 2 | **要哪几个字段**？每个字段类型 + 是否必填 + 是否唯一 | 决定 Entity 字段 |
| 3 | **列表需要哪些字段**？（一般不展示 `password` / `deleted`） | 决定 VO 字段 |
| 4 | **列表要不要分页**？默认页大小？ | 决定 Controller 是否带分页 |
| 5 | **要不要支持搜索/筛选**？按哪个字段？ | 决定 Service 是否带 Wrapper |

**用户答完后，输出一张"字段表"让用户最终确认**——示例：

```text
模块名: customer
┌──────────┬──────────┬────────┬────────┬──────────┐
│ 字段      │ 类型      │ 必填    │ 唯一   │ 备注      │
├──────────┼──────────┼────────┼────────┼──────────┤
│ id        │ Long     │ 自增    │ 是     │ 主键      │
│ name      │ String   │ ✅     │ ❌     │ 客户名    │
│ phone     │ String   │ ❌     │ ❌     │ 手机号    │
│ email     │ String   │ ❌     │ ✅     │ 邮箱      │
│ createdAt │ LocalDT  │ 系统填  │ ❌     │ 创建时间  │
│ deleted   │ Integer  │ 系统填  │ ❌     │ 逻辑删除  │
└──────────┴──────────┴────────┴────────┴──────────┘
是否正确？(y/改哪里)
```

### 第 2 步：生成 Entity（**仅 Entity，先停下**）

```text
"先生成 Entity，确认后再继续。"
```

用户回 "OK" / "继续" → 第 3 步；用户要改字段 → 改 Entity。

### 第 3 步：生成 Mapper

**Mapper 是接口，不需要实现类**。MyBatis-Plus 用 `BaseMapper` 即可，**禁止写 XML**（除非复杂 SQL）。

### 第 4 步：生成 Service 接口 + 实现

**Service 必须抛 `BizException`，不抛 `RuntimeException`**（防错点 10 配合）。

### 第 5 步：生成 Controller + DTO + VO

- **DTO** = 入参（带 `@Valid` 校验）
- **VO** = 出参（不带敏感字段）
- **Controller 永远返回 `Result<T>`，绝不返回 `Entity` 或 `List<Entity>`**（防错点 1）

### 第 6 步：输出 SQL（schema + 测试数据）

H2 用 `schema.sql` / `data.sql`，MySQL 用单独 `db/customer.sql` 提示用户去执行。

### 第 7 步：输出"如何测试"清单

```text
✅ 测试清单（按顺序执行）

1. mvn spring-boot:run
2. curl -X POST http://localhost:8080/api/customers -H "Content-Type: application/json" -d '{"name":"张三","phone":"13800000000"}'
3. curl http://localhost:8080/api/customers?page=1&size=10
4. 期望列表里有刚才新增的客户
```

### 第 8 步：询问下一步

"还要加 [修改/详情/删除] 吗？或者调 `springboot3-debug` 修 bug？或者调 `springboot3-deploy` 部署？"

---

## MUST DO（**防错点强化**）

| # | 规则 | 对应防错点 |
|---|------|-----------|
| 1 | **Controller 出参必须是 VO，不允许是 Entity** | 防错点 1 |
| 2 | **写代码前必须问 3-5 个澄清问题** | 防错点 2 |
| 3 | **分步生成（Entity → Mapper → Service → Controller）**，每步用户确认 | 防错点 3 |
| 4 | **所有 DTO 入参必须加 `@Valid`**，字段加 `@NotBlank` / `@NotNull` | 防错点 4 |
| 5 | **列表接口必须分页**，用 MyBatis-Plus `Page<T>` | 防错点 5 |
| 6 | **逻辑删除字段统一叫 `deleted`**（Integer 0/1），配合 `application.yml` 的 `logic-delete-field` | 防错点 1 关联 |
| 7 | **Service 抛 `BizException`，不抛 `RuntimeException`** | 防错点 10 配合 |
| 8 | **VO 用 Record 实现**，字段白名单（不暴露 `password` / `deleted`） | 防错点 1 |
| 9 | **按领域分包**：`com.example.demo.customer.*`，**不按层分包** | 项目规范 |
| 10 | **每步生成后给用户"测试 curl 命令"** | vibecoding 友好 |

---

## MUST NOT DO

| # | 禁止行为 | 为什么 |
|---|---------|--------|
| 1 | ❌ **不要在第 1 步就吐 Entity+Mapper+Service+Controller 4 个类** | 防错点 3：用户没确认就走完流程 = 错也得重写 |
| 2 | ❌ **不要让 Controller 直接 `return customerService.list()`** | 防错点 1：必须转 VO |
| 3 | ❌ **不要省略 `@Valid`** | 防错点 4：没 `@Valid` = 字段不校验 |
| 4 | ❌ **不要用 `List<Entity>` 当列表返回值** | 防错点 1 + 5：必须分页 + 转 VO |
| 5 | ❌ **不要在 Service 里直接 try-catch 后吞掉异常** | 防错点 10 配合：异常必须抛出去让 GlobalExceptionHandler 处理 |
| 6 | ❌ **不要写复杂 SQL XML** | vibecoding 阶段用 MyBatis-Plus Wrapper 即可 |
| 7 | ❌ **不要给 Entity 加 Lombok 注解**（除非用户明确要） | 推荐用 Java 21 Record 替代（**Mapper 不能用 Record，因为要继承 BaseMapper**） |
| 8 | ❌ **不要省略时间字段自动填充**（`createdAt` / `updatedAt`） | 防错点 1 关联：时间统一由 Service `now()` 或 MetaObjectHandler 填充 |
| 9 | ❌ **不要建议加 Swagger / OpenAPI 注解**（除非用户明确要） | 防错点 7：不在 CRUD 默认范围内 |
| 11 | ❌ **不要在 CRUD 中加鉴权/JWT/Security**（**重要！**） | 本 Skill 不覆盖鉴权；如用户明确要"加登录/加权限"→ 停下，告诉用户"本包不提供鉴权，请找专门的 auth skill（如 `springboot3-security-jwt`），或暂用 Nginx 反代做 IP 白名单" |
| 10 | ❌ **不要问 10+ 个澄清问题** | vibecoding 用户会崩溃；最多 5 个 |

---

## Quick Reference

### 包结构（领域分包）

```
com.example.demo.customer/
├── Customer.java                  ← Entity
├── CustomerMapper.java            ← Mapper 接口
├── CustomerService.java           ← Service 接口
├── CustomerServiceImpl.java       ← Service 实现
├── CustomerController.java        ← Controller
├── dto/
│   └── CustomerCreateDTO.java     ← 入参
└── vo/
    └── CustomerVO.java            ← 出参
```

### Entity 模板（**Mapper 不能用 Record，必须 class**）

```java
package com.example.demo.customer;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableLogic;
import com.baomidou.mybatisplus.annotation.TableName;
import com.baomidou.mybatisplus.annotation.FieldFill;
import com.baomidou.mybatisplus.annotation.TableField;

import java.time.LocalDateTime;

/**
 * 客户实体。Mapper 不能用 Record，因为 MyBatis-Plus 需要 setter 注入。
 */
@TableName("customer")
public class Customer {

    @TableId(type = IdType.AUTO)
    private Long id;

    private String name;

    private String phone;

    private String email;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updatedAt;

    @TableLogic
    private Integer deleted;

    /** getters & setters（可用 IDE 模板生成，或加 Lombok @Data） */
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getPhone() { return phone; }
    public void setPhone(String phone) { this.phone = phone; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDateTime createdAt) { this.createdAt = createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }
    public void setUpdatedAt(LocalDateTime updatedAt) { this.updatedAt = updatedAt; }
    public Integer getDeleted() { return deleted; }
    public void setDeleted(Integer deleted) { this.deleted = deleted; }
}
```

### Mapper 模板（**防错点：接口，不是 class**）

```java
package com.example.demo.customer;

import com.baomidou.mybatisplus.core.mapper.BaseMapper;
import org.apache.ibatis.annotations.Mapper;

/**
 * 客户 Mapper。继承 BaseMapper 后已有 90% CRUD 方法。
 */
@Mapper
public interface CustomerMapper extends BaseMapper<Customer> {
    // 复杂查询才在这里加方法
}
```

### Service 接口

```java
package com.example.demo.customer;

import com.baomidou.mybatisplus.core.metadata.IPage;
import com.example.demo.customer.dto.CustomerCreateDTO;
import com.example.demo.customer.vo.CustomerVO;

/**
 * 客户业务接口。
 */
public interface CustomerService {

    /** 新增 */
    Long create(CustomerCreateDTO dto);

    /** 分页列表 */
    IPage<CustomerVO> page(int pageNo, int pageSize, String keyword);

    /** 详情 */
    CustomerVO getById(Long id);

    /** 更新 */
    void update(Long id, CustomerCreateDTO dto);

    /** 逻辑删除 */
    void delete(Long id);
}
```

### Service 实现（**防错点 4 + 10**）

```java
package com.example.demo.customer;

import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.baomidou.mybatisplus.core.metadata.IPage;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import com.example.demo.common.exception.BizException;
import com.example.demo.customer.dto.CustomerCreateDTO;
import com.example.demo.customer.vo.CustomerVO;
import org.springframework.beans.BeanUtils;
import org.springframework.stereotype.Service;

@Service
public class CustomerServiceImpl implements CustomerService {

    private final CustomerMapper mapper;

    public CustomerServiceImpl(CustomerMapper mapper) {
        this.mapper = mapper;
    }

    @Override
    public Long create(CustomerCreateDTO dto) {
        Customer c = new Customer();
        BeanUtils.copyProperties(dto, c);
        mapper.insert(c);
        return c.getId();
    }

    @Override
    public IPage<CustomerVO> page(int pageNo, int pageSize, String keyword) {
        // ✅ 防错点 5：用 MyBatis-Plus Page，强制分页
        Page<Customer> page = new Page<>(pageNo, pageSize);
        LambdaQueryWrapper<Customer> q = new LambdaQueryWrapper<>();
        if (keyword != null && !keyword.isBlank()) {
            q.like(Customer::getName, keyword);
        }
        q.orderByDesc(Customer::getCreatedAt);

        IPage<Customer> result = mapper.selectPage(page, q);
        return result.convert(this::toVO);
    }

    @Override
    public CustomerVO getById(Long id) {
        Customer c = mapper.selectById(id);
        // ✅ 防错点 10：业务异常由 GlobalExceptionHandler 统一处理
        if (c == null) throw new BizException(4041, "客户不存在");
        return toVO(c);
    }

    @Override
    public void update(Long id, CustomerCreateDTO dto) {
        Customer exist = mapper.selectById(id);
        if (exist == null) throw new BizException(4041, "客户不存在");
        BeanUtils.copyProperties(dto, exist);
        mapper.updateById(exist);
    }

    @Override
    public void delete(Long id) {
        int rows = mapper.deleteById(id);
        if (rows == 0) throw new BizException(4041, "客户不存在");
    }

    /** Entity → VO：白名单字段，避免暴露 deleted/createdAt 等 */
    private CustomerVO toVO(Customer c) {
        return new CustomerVO(c.getId(), c.getName(), c.getPhone(), c.getEmail(), c.getCreatedAt());
    }
}
```

### DTO 模板（**防错点 4：@Valid**）

```java
package com.example.demo.customer.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

/**
 * 客户创建入参。Controller 用 @Valid 触发校验。
 */
public record CustomerCreateDTO(

    @NotBlank(message = "姓名不能为空")
    @Size(max = 64, message = "姓名最长 64 字符")
    String name,

    @Size(max = 32, message = "手机号最长 32 字符")
    String phone,

    @Email(message = "邮箱格式不正确")
    String email
) {}
```

### VO 模板（**防错点 1：白名单**）

```java
package com.example.demo.customer.vo;

import java.time.LocalDateTime;

/**
 * 客户视图对象。**不暴露** deleted / updatedAt 等内部字段。
 */
public record CustomerVO(
    Long id,
    String name,
    String phone,
    String email,
    LocalDateTime createdAt
) {}
```

### Controller 模板（**防错点 1 + 4 + 5**）

```java
package com.example.demo.customer;

import com.baomidou.mybatisplus.core.metadata.IPage;
import com.example.demo.common.result.Result;
import com.example.demo.customer.dto.CustomerCreateDTO;
import com.example.demo.customer.vo.CustomerVO;
import jakarta.validation.Valid;
import org.springframework.web.bind.annotation.*;

/**
 * 客户接口。返回值统一是 Result&lt;T&gt;，绝不直接返回 Entity / List。
 */
@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    private final CustomerService service;

    public CustomerController(CustomerService service) {
        this.service = service;
    }

    /** 新增客户 */
    @PostMapping
    public Result<Long> create(@Valid @RequestBody CustomerCreateDTO dto) {
        return Result.ok(service.create(dto));
    }

    /** 分页列表 */
    @GetMapping
    public Result<IPage<CustomerVO>> page(
            @RequestParam(defaultValue = "1") int page,
            @RequestParam(defaultValue = "10") int size,
            @RequestParam(required = false) String keyword) {
        return Result.ok(service.page(page, size, keyword));
    }

    /** 详情 */
    @GetMapping("/{id}")
    public Result<CustomerVO> get(@PathVariable Long id) {
        return Result.ok(service.getById(id));
    }

    /** 更新 */
    @PutMapping("/{id}")
    public Result<Void> update(@PathVariable Long id, @Valid @RequestBody CustomerCreateDTO dto) {
        service.update(id, dto);
        return Result.ok();
    }

    /** 逻辑删除 */
    @DeleteMapping("/{id}")
    public Result<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return Result.ok();
    }
}
```

---

## ✅ 分步生成示例对话流

```text
👤 用户: 帮我做一个"学生管理"模块
🤖 AI: 好的，问几个澄清问题：
   1. 模块名（英文小写）？→ student
   2. 字段有哪些？→ id/name/age/gender/enrolledAt
   3. 列表展示哪些字段？→ id/name/age/enrolledAt（不展示 gender）
   4. 列表分页吗？→ 是，默认 10 条
   5. 要支持按姓名搜索吗？→ 是
👤 用户: 就按这个来
🤖 AI: 先生成 Student.java（Entity），确认后继续：
   [贴 Entity 代码]
👤 用户: OK 继续
🤖 AI: 生成 StudentMapper.java：
   [贴 Mapper]
👤 用户: OK 继续
🤖 AI: 生成 StudentService.java + StudentServiceImpl.java：
   [贴 Service]
👤 用户: OK 继续
🤖 AI: 生成 StudentController.java + StudentCreateDTO.java + StudentVO.java：
   [贴 Controller + DTO + VO]
👤 用户: 全部完成
🤖 AI: ✅ 完整测试清单（curl 命令 4 条）
   下一步要做什么？加 [修改/详情/删除]？调 `springboot3-debug` 修 bug？调 `springboot3-deploy` 部署？
```

---

## Common Mistakes

| # | 症状 | 修复 |
|---|------|------|
| 1 | 用户跑起来后 `customer` 字段直接返回数据库所有列（含 `deleted=0`） | 检查 Controller 没把 Entity 直接 `return`，必须用 VO |
| 2 | 用户加完 Controller 但传 `name=""` 也能通过 | 检查 DTO 有 `@NotBlank` + Controller 有 `@Valid` |
| 3 | 用户列表返回几万条数据把页面卡死 | 检查 Service 用了 `Page<T>` 而非 `list()` |
| 4 | 用户报"分页参数 page 报错" | `pageNo` 从 1 开始（MyBatis-Plus 默认 1），传给 `Page<>(pageNo, pageSize)` |
| 5 | 用户问"字段改了页面没刷新" | 提醒 `mvn spring-boot:run` 自动 reload 仅限 devtools；普通重启即可 |
| 6 | 用户问"能加个导出 Excel 吗" | 不在本 Skill 范围；建议加 `easyexcel` 依赖 + 单独 Service |
| 7 | 用户一次性让我生成 3 个模块 | 拒绝，告知"每次 1 个模块，分步确认" |
| 8 | 用户跑测试时 `BeanUtils.copyProperties` 漏字段 | DTO 和 Entity 字段名不一致导致；统一命名 |
| 9 | 用户新增后立刻查列表发现没数据 | 确认 schema.sql 在 H2 启动时被加载（`spring.sql.init.mode: always`） |
| 10 | 用户加 Entity 后报"找不到表 customer" | 提示用户执行 schema.sql，或在 dev profile 加 `spring.sql.init.schema-locations` |

---

## 🔗 与其他子 skill 的衔接

| 完成后下一步 | 调谁 |
|------------|------|
| 启动报错 / 注入失败 | `springboot3-debug` |
| 想部署到服务器 | `springboot3-deploy` |
| 要加新模块 | 重新调 `springboot3-crud-gen`（每个模块走一遍 Workflow） |

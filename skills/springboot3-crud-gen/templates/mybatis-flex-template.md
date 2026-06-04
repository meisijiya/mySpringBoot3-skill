# 🔄 MyBatis-Plus → MyBatis-Flex 切换指南

> **用途**：为 `springboot3-crud-gen` 子 skill 的 ORM 选型决策提供完整切换模板。
> 默认 ORM = MyBatis-Plus；本指南供用户在决策阶段参考，决定是否切到 MyBatis-Flex。

---

## 1️⃣ MyBatis-Flex vs MyBatis-Plus 选型表

| 对比维度 | MyBatis-Plus (默认) | MyBatis-Flex (可选) | 选型建议 |
|---------|-------------------|--------------------|---------|
| **第三方依赖** | 依赖多个第三方库 | **零第三方依赖**（仅 MyBatis） | 🏆 追求极简依赖选 Flex |
| **SQL 执行机制** | 拦截器 + SQL 解析（有性能损耗） | **无拦截器、无 SQL Parse** | 🏆 高并发场景选 Flex |
| **多主键/复合主键** | ❌ 不支持 | ✅ 原生支持 | 🏆 需复合主键选 Flex |
| **数据脱敏/字段加密** | ⚠️ 部分需付费 | ✅ **全部免费** | 🏆 付费敏感开源项目选 Flex |
| **多表查询** | ❌ `from 多张表` 不支持 | ✅ `from(...)` 支持多表 + 各种 join | 🏆 复杂多表查询选 Flex |
| **QueryWrapper 链式** | 字符串硬编码或 Lambda | APT 编译期生成类型安全查询 → **IDE 自动提示** | 🏆 追求开发体验选 Flex |
| **社区生态 / 找资料** | ⭐⭐⭐⭐⭐ 非常成熟 | ⭐⭐⭐ 成长中但文档完整 | 初级开发者优先 MP（资料多） |
| **部分字段更新** | `UpdateWrapper` 需手动构造 | `UpdateEntity.of()` 一行搞定 | Flex 更优雅 |
| **Db + Row 模式** | ❌ 无 | ✅ 不写 Entity 也能 CRUD | 原型开发 Flex 更方便 |
| **分页方言** | 内置分页插件 | **自动识别数据库方言**，不同 DB 生成不同 SQL | Flex 更智能 |
| **MyBatis XML 兼容** | ✅ 完整支持 | ✅ 完整支持 | 持平 |
| **Spring Boot 3.5 适配** | ✅ `mybatis-plus-spring-boot3-starter` | ✅ `mybatis-flex-spring-boot3-starter` | 均支持 |

### 一句话决策

> 🔹 **选 MyBatis-Plus**：团队熟悉 MP、要快速找中文资料、需要成熟的生态
> 🔹 **选 MyBatis-Flex**：新项目无历史包袱、需要多主键/多表查询/全免费高级功能、追求极致性能

---

## 2️⃣ Spring Boot 3.5 关键依赖配置

### Maven POM

```xml
<!-- ============ MyBatis-Plus 版（默认） ============ -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.9</version>
</dependency>

<!-- ============ MyBatis-Flex 版（可选） ============ -->
<dependency>
    <groupId>com.mybatis-flex</groupId>
    <artifactId>mybatis-flex-spring-boot3-starter</artifactId>
    <version>1.11.7</version>
</dependency>
<!-- APT 处理器（编译期生成 TableDef 辅助类） -->
<dependency>
    <groupId>com.mybatis-flex</groupId>
    <artifactId>mybatis-flex-processor</artifactId>
    <version>1.11.7</version>
    <scope>provided</scope>
</dependency>
```

> 💡 **版本说明**：
> - Spring Boot 2.x → 用 `mybatis-flex-spring-boot-starter`
> - Spring Boot 3.x → 用 `mybatis-flex-spring-boot3-starter`
> - Spring Boot 4.x → 用 `mybatis-flex-spring-boot4-starter`（需额外加 `spring-boot-starter-jdbc`）

### application.yml

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/flex_test
    username: root
    password: ${DB_PASSWORD:CHANGEME}

# MyBatis-Flex 全局配置（可选）
mybatis-flex:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl  # 开发环境打印 SQL
  global-config:
    print-banner: true      # 启动打印 Flex 横幅
```

### 启动类

```java
@SpringBootApplication
@MapperScan("com.example.demo.**.mapper")  // 扫描 Mapper 接口
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

> ⚠️ MyBatis-Flex 同样需要 `@MapperScan`。如果项目配置了 `mybatis-flex.config` 文件或 APT 自动生成 Mapper 实现，也可以省略。

---

## 3️⃣ 5 个最常用的链式 API 模式

### 模式 1：基础 WHERE 查询（Flex 的 QueryWrapper）

```java
import static com.example.demo.entity.table.AccountTableDef.ACCOUNT;

// 类型安全：ACCOUNT 是 APT 编译期生成的，IDE 有自动提示
QueryWrapper query = QueryWrapper.create()
    .select()
    .from(ACCOUNT)
    .where(ACCOUNT.ID.ge(100))
    .and(ACCOUNT.USER_NAME.like("michael"));

// 执行查询
List<Account> accounts = accountMapper.selectListByQuery(query);
```

### 模式 2：链式 QueryChain（Service 层最常用）

```java
// 方式 A：通过 IService 的 queryChain()
List<Article> articles = articleService.queryChain()
    .select(ARTICLE.ALL_COLUMNS)
    .from(ARTICLE)
    .where(ARTICLE.ID.ge(100))
    .orderBy(ARTICLE.ID.desc())
    .list();

// 方式 B：直接用 QueryChain.of(mapper)
List<Article> articles2 = QueryChain.of(articleMapper)
    .select(ARTICLE.ALL_COLUMNS)
    .from(ARTICLE)
    .where(ARTICLE.ID.ge(100))
    .list();
```

### 模式 3：分页查询

```java
// Flex 的 Page 分页
QueryWrapper query = QueryWrapper.create()
    .select()
    .from(ACCOUNT)
    .where(ACCOUNT.ID.ge(100))
    .orderBy(ACCOUNT.ID.desc());

Page<Account> page = accountMapper.paginate(1, 10, query);
// page.getTotal() → 总条数
// page.getRecords() → 当前页数据
// page.getPageNumber() → 当前页码
// page.getPageSize() → 页大小
```

### 模式 4：部分字段更新 UpdateEntity

```java
// MyBatis-Flex 最有特色的功能之一
// 只更新调用了 setter 的字段，其他字段不变
Account account = UpdateEntity.of(Account.class, 100L);
account.setUserName(null);      // 显式置 null
account.setAge(10);             // 更新为 10

// 执行的 SQL: UPDATE tb_account SET user_name = null, age = ? WHERE id = ?
accountMapper.update(account);
```

### 模式 5：JOIN 多表查询

```java
QueryWrapper query = QueryWrapper.create()
    .select(
        ACCOUNT.ID,
        ACCOUNT.USER_NAME,
        ARTICLE.ID.as("articleId"),
        ARTICLE.TITLE
    )
    .from(ACCOUNT)
    .leftJoin(ARTICLE).on(ACCOUNT.ID.eq(ARTICLE.ACCOUNT_ID))
    .where(ACCOUNT.ID.ge(10));

// 返回 Account 实体 List（需要 Entity 有对应字段）
// 或使用 Db + Row 模式（无需 Entity）
List<Row> rows = Db.selectListByQuery(query);
```

---

## 4️⃣ API 映射表（MP → Flex 对照）

> 🔑 **ORM 切换时查这张表**，可以快速找到对应 API。

| 功能 | MyBatis-Plus 写法 | MyBatis-Flex 写法 |
|------|------------------|------------------|
| **Mapper 继承** | `extends BaseMapper<Account>` | `extends BaseMapper<Account>`（同名，包不同） |
| **所有查询** | `mapper.selectList(queryWrapper)` | `mapper.selectListByQuery(queryWrapper)` |
| **单条查询** | `mapper.selectOne(queryWrapper)` | `mapper.selectOneByQuery(queryWrapper)` |
| **根据 ID 查** | `mapper.selectById(id)` | `mapper.selectOneById(id)` |
| **新增** | `mapper.insert(entity)` | `mapper.insert(entity)` ✅ 相同 |
| **新增（忽略 null）** | `mapper.insert(entity)` 默认忽略 | `mapper.insertSelective(entity)` |
| **更新（根据 ID）** | `mapper.updateById(entity)` | `mapper.update(entity)` |
| **删除（根据 ID）** | `mapper.deleteById(id)` | `mapper.deleteById(id)` ✅ 相同 |
| **批量删除** | `mapper.deleteBatchIds(ids)` | `mapper.deleteBatchByIds(ids)` |
| **条件删除** | `mapper.delete(queryWrapper)` | `mapper.deleteByQuery(queryWrapper)` |
| **分页查询** | `mapper.selectPage(page, wrapper)` | `mapper.paginate(pageNo, pageSize, query)` |
| **链式查询** | 无原生链式 | `QueryChain.of(mapper).select()...list()` |
| **链式更新** | 无原生链式 | `UpdateChain.of(Account.class).set(...).update()` |
| **部分字段更新** | `UpdateWrapper<Account>` 手动构造 | `UpdateEntity.of(Account.class)` 自动追踪 |
| **Lambda 条件** | `LambdaQueryWrapper<T>` | `QueryWrapper` + APT 生成的 TableDef（如 `ACCOUNT.ID`） |
| **逻辑删除** | `@TableLogic` | `@Column(isLogicDelete = true)` |
| **乐观锁** | `@Version` | `@Version` ✅ 相同 |
| **数据填充** | `MetaObjectHandler` | `@Column(onInsertValue = "now()")` |
| **枚举处理器** | `@EnumValue` / `IEnum` | `@Column()` + 自定义 TypeHandler |
| **多表 JOIN** | ❌ 不原生支持，需写 XML | ✅ `QueryWrapper.leftJoin(...).on(...)` |
| **纯 SQL 操作** | 写 XML 或 `@Select` | ✅ **Db + Row 模式**：`Db.selectList(sql)` |
| **ActiveRecord** | ❌ 需手动实现 | ✅ 实体继承 `BaseMapperModel` |

### 关键差异速记

```
MP:  mapper.selectPage(page, wrapper)
Flex: mapper.paginate(pageNo, pageSize, query)
       ↑ 注意 paginate 不是 selectPage

MP:  LambdaQueryWrapper<Account> w = new LambdaQueryWrapper<>()
Flex: QueryWrapper w = QueryWrapper.create()
      where(ACCOUNT.ID.ge(100))  ← ACCOUNT 来自 APT

MP:  mapper.updateById(entity)  ← null 字段不更新
Flex: mapper.update(entity)     ← 同上，默认忽略 null
      mapper.update(entity, false)  ← 强制更新 null 字段
```

---

## 5️⃣ 3 个反模式警告（针对初级开发者）

### ⚠️ 反模式 1：在链式 API 里写超过 5 个条件的复杂 SQL

```java
// ❌ 错误：链式写 8 个条件 + 子查询 + 函数
QueryWrapper q = QueryWrapper.create()
    .select(ACCOUNT.ID, ACCOUNT.USER_NAME,
            max(ACCOUNT.BIRTHDAY),
            case_().when(ACCOUNT.ID.ge(100)).then("a").else_("b").end())
    .from(ACCOUNT)
    .leftJoin(ARTICLE).on(ACCOUNT.ID.eq(ARTICLE.ACCOUNT_ID)
        .and(ARTICLE.TITLE.like("test")))
    .where(ACCOUNT.ID.ge(100))
    .and(ACCOUNT.AGE.between(18, 60))
    .and(ACCOUNT.SEX.eq(1).or(ACCOUNT.SEX.eq(2)))
    .or(exists(selectOne().from(ARTICLE).where(ARTICLE.ID.ge(100))))
    .groupBy(ACCOUNT.USER_NAME)
    .having(ACCOUNT.AGE.avg().gt(30));

// ✅ 正确：复杂 SQL → 写 XML，标记 @Select 注解
// MyBatis-Flex 完整兼容 MyBatis XML 映射
```

> **判断点**：当链式超过 5 个 `.and()` 或包含子查询 + 函数时，**切到 XML**。Flex 的 QueryWrapper 再灵活也不适合当 SQL 引擎用。

### ⚠️ 反模式 2：用 UpdateEntity.of() 做全量更新

```java
// ❌ 错误：以为 UpdateEntity 会自动覆盖所有字段
Account a = UpdateEntity.of(Account.class, 100L);
a.setUserName("张三");  // 只设了一个字段
// 期望：所有字段更新为 null → 实际：只更新 user_name

// ✅ 正确：全量更新用 new Account() + mapper.update(entity, false)
Account full = new Account();
full.setId(100L);
full.setUserName("张三");
full.setAge(18);
full.setBirthday(new Date());
// false = 即使 null 字段也更新到数据库
mapper.update(full, false);
```

> **记住**：`UpdateEntity` 是「增量更新」工具，只更新你调了 setter 的字段。全量更新请用普通 Entity + `update(entity, false)`。

### ⚠️ 反模式 3：在 RPC 传输中传递巨量 QueryWrapper 对象

```java
// ❌ 危险：QueryWrapper 可以被序列化 RPC 传输 ≠ 什么都能传
QueryWrapper huge = QueryWrapper.create()
    .select(ACCOUNT.ALL_COLUMNS);
    // ... 添加了 1000 个 IN 条件
    // ... 或者包含了数据库敏感字段名

// ① QueryWrapper 序列化后体积可能巨大，RPC 带宽打满
// ② QueryWrapper 携带的是 SQL 相关的字段名，可能暴露数据库结构

// ✅ 正确：服务之间按"约定"传参，不要传 QueryWrapper
// 在 Provider 侧定义明确的接口：List<Account> search(String name, Integer age)
// Client 只传参数，不传 SQL 条件对象
```

> **记住**：虽然 Flex 支持 QueryWrapper RPC 传输，但这**不是推荐用法**。微服务间调用请定义明确的接口契约。

---

## 6️⃣ 可直接放进 Skill 的"切换模板"骨架

> 🔽 以下是一个完整的 MyBatis-Flex 版 CRUD 骨架，可直接替换 SKILL.md 中的 MyBatis-Plus 模板。

### Entity（Flex 版）

```java
package com.example.demo.customer;

import com.mybatisflex.annotation.Id;
import com.mybatisflex.annotation.KeyType;
import com.mybatisflex.annotation.Table;
import java.time.LocalDateTime;

/**
 * 客户实体。Flex 注解在 com.mybatisflex.annotation 包下。
 */
@Table("customer")
public class Customer {

    @Id(keyType = KeyType.Auto)
    private Long id;

    private String name;

    private String phone;

    private String email;

    // Flex 的数据填充用 @Column(onInsertValue = "now()")
    // 或在 Service 手动 set
    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;

    // Flex 逻辑删除：@Column(isLogicDelete = true)
    private Integer deleted;

    // getters & setters（同 MP 版，不赘述）
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    // ... 其他 getter/setter
}
```

### Mapper（Flex 版）

```java
package com.example.demo.customer;

import com.mybatisflex.core.BaseMapper;
import org.apache.ibatis.annotations.Mapper;

/**
 * 客户 Mapper。Flex 的 BaseMapper 位于 com.mybatisflex.core。
 */
@Mapper
public interface CustomerMapper extends BaseMapper<Customer> {
    // 复杂查询加 @Select 或 XML，无需额外配置
}
```

### Service 实现（Flex 版）

```java
package com.example.demo.customer;

import com.mybatisflex.core.paginate.Page;
import com.mybatisflex.core.query.QueryWrapper;
import com.example.demo.common.exception.BizException;
import com.example.demo.customer.dto.CustomerCreateDTO;
import com.example.demo.customer.vo.CustomerVO;
import org.springframework.stereotype.Service;

import static com.example.demo.customer.table.CustomerTableDef.CUSTOMER;
//    ↑ APT 自动生成的 TableDef，编译后出现

@Service
public class CustomerServiceImpl implements CustomerService {

    private final CustomerMapper mapper;

    public CustomerServiceImpl(CustomerMapper mapper) {
        this.mapper = mapper;
    }

    @Override
    public Long create(CustomerCreateDTO dto) {
        Customer c = new Customer();
        c.setName(dto.name());
        c.setPhone(dto.phone());
        c.setEmail(dto.email());
        c.setCreatedAt(LocalDateTime.now());
        c.setUpdatedAt(LocalDateTime.now());
        mapper.insert(c);
        return c.getId();
    }

    @Override
    public Page<CustomerVO> page(int pageNo, int pageSize, String keyword) {
        // Flex 分页：paginate(pageNo, pageSize, query)
        QueryWrapper query = QueryWrapper.create()
            .select()
            .from(CUSTOMER)
            .where(CUSTOMER.DELETED.eq(0));  // 逻辑删除条件

        if (keyword != null && !keyword.isBlank()) {
            query.and(CUSTOMER.NAME.like(keyword));
        }
        query.orderBy(CUSTOMER.CREATED_AT.desc());

        Page<Customer> page = mapper.paginate(pageNo, pageSize, query);
        return page.map(this::toVO);
    }

    @Override
    public CustomerVO getById(Long id) {
        Customer c = mapper.selectOneById(id);
        if (c == null) throw new BizException(4041, "客户不存在");
        return toVO(c);
    }

    @Override
    public void update(Long id, CustomerCreateDTO dto) {
        Customer exist = mapper.selectOneById(id);
        if (exist == null) throw new BizException(4041, "客户不存在");
        exist.setName(dto.name());
        exist.setPhone(dto.phone());
        exist.setEmail(dto.email());
        exist.setUpdatedAt(LocalDateTime.now());
        mapper.update(exist);
    }

    @Override
    public void delete(Long id) {
        // Flex 的 deleteById 返回 int（影响行数）
        int rows = mapper.deleteById(id);
        if (rows == 0) throw new BizException(4041, "客户不存在");
    }

    private CustomerVO toVO(Customer c) {
        return new CustomerVO(c.getId(), c.getName(),
            c.getPhone(), c.getEmail(), c.getCreatedAt());
    }
}
```

### Controller + DTO + VO（与 MP 版完全相同，无需改动）

> ✅ **好消息**：Controller、DTO、VO 的代码**完全不受 ORM 切换影响**。
> 它们只依赖 `jakarta.validation.*` 和 `Result<T>`，不涉及任何 ORM 注解。
> 因此切换时只需替换 **Entity + Mapper + Service** 三层。

---

## 📚 参考资源

| 资源 | 链接 |
|------|------|
| 官方文档 | https://mybatis-flex.com/ |
| GitHub 仓库 | https://github.com/mybatis-flex/mybatis-flex |
| 快速开始 | https://mybatis-flex.com/zh/intro/getting-started.html |
| 链式操作 | https://mybatis-flex.com/zh/base/chain.html |
| QueryWrapper | https://mybatis-flex.com/zh/base/querywrapper.html |
| 功能对比 | https://mybatis-flex.com/zh/intro/comparison.html |
| 性能对比 | https://mybatis-flex.com/zh/intro/benchmark.html |

> 🔄 **本指南对应 SKILL.md 第 6 项防错点**：默认锁定 MyBatis-Plus，但用户可参考此文档切换到 MyBatis-Flex。当用户问"能不能用 MyBatis-Flex"时，直接给出本指南。


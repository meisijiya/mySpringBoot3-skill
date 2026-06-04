---
name: mybatis-template
description: Use when a vibecoding user explicitly chooses "hand-written MyBatis (XML)" instead of MyBatis-Plus for springboot3-crud-gen. Triggers on "我想要手写 MyBatis", "不用 MyBatis-Plus", "用 XML 写 SQL", or when the module has complex JOINs/reports that MP's LambdaQueryWrapper can't express. Do NOT use for new projects (use springboot3-quickstart first) or for default MyBatis-Plus projects (the default crud-gen template already uses MP).
---

# 手写 MyBatis（XML Mapper）模板

> **本模板用于**：用户在 `springboot3-crud-gen` 第 0.5 步明确选择"手写 MyBatis"时的**完整替换模板**。
> **默认仍是 MyBatis-Plus**——只有用户明确说要 XML 才用本模板。

---

## ⚡ 决策公式

```
能用一行 WHERE + ORDER BY 描述清楚 → 用 MyBatis-Plus（默认）
需要 3 表 JOIN / 子查询 / GROUP BY / FORCE INDEX → 用手写 MyBatis（本模板）
```

> 🔑 **同一项目里 MP + 手写 MyBatis 共存是允许的**（见末节"共存策略"）。

---

## 1️⃣ 关键差异速查

| 维度 | MyBatis-Plus（默认） | 手写 MyBatis（本模板） |
|------|--------------------|---------------------|
| **Mapper 接口** | `extends BaseMapper<T>` | 纯接口，方法名自定义 |
| **SQL 位置** | 默认无（Wrapper 自动生成） | `resources/mapper/<module>/*.xml` |
| **单表 CRUD** | `mapper.insert/selectById/updateById/deleteById` 零代码 | 需手写 SQL，但可以精简 |
| **复杂查询** | LambdaQueryWrapper（表达力有限） | XML `<select>` 想怎么写怎么写 |
| **分页** | `Page<T> + mapper.selectPage(page, wrapper)` | `LIMIT offset, size` 手算 或 PageHelper |
| **逻辑删除** | `@TableLogic` + 全局配置 | 每个 SQL 手动加 `AND deleted=0` |
| **代码量** | 少 60% | 多 60%（但 SQL 集中管理） |
| **DBA Review** | ❌ SQL 散在 Java 代码 | ✅ XML 集中，方便审核 |
| **学习成本** | 低（链式 API 一致） | 中（要学 XML 动态 SQL 语法） |

---

## 2️⃣ Spring Boot 3.5 + Java 21 依赖配置

### pom.xml 差异（**从 MyBatis-Plus 切换**）

```xml
<!-- ❌ 删掉 MyBatis-Plus starter -->
<!-- <dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.15</version>
</dependency> -->

<!-- ✅ 改用原生 MyBatis Spring Boot Starter -->
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>3.0.4</version>  <!-- Spring Boot 3.x 兼容版 -->
</dependency>

<!-- ✅ 可选：PageHelper 分页插件（手写分页更省事） -->
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
    <version>2.1.0</version>
</dependency>
```

### application.yml 关键配置

```yaml
# ✅ 手写 MyBatis 模式（替换 mybatis-plus: 段）
mybatis:
  mapper-locations: classpath:mapper/**/*.xml   # XML 扫描路径
  type-aliases-package: com.example.demo       # 实体类别名包（resultType 可省全类名）
  configuration:
    map-underscore-to-camel-case: true         # snake_case 自动转 camelCase
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl  # 开发打印 SQL

# ✅ PageHelper 配置（用 PageHelper 替代手算 offset）
pagehelper:
  helper-dialect: mysql
  reasonable: true                              # 页码越界自动修正
  support-methods-arguments: true               # 支持 service 形参版分页
```

---

## 3️⃣ 目录结构（手写 MyBatis 版）

```
src/main/java/com/example/demo/
└── customer/                                   ← 业务模块
    ├── Customer.java                           ← POJO（**无任何注解**）
    ├── CustomerMapper.java                     ← **纯接口**（不继承 BaseMapper）
    ├── CustomerService.java                    ← Service 接口
    ├── CustomerServiceImpl.java                ← Service 实现
    ├── CustomerController.java
    ├── dto/
    │   └── CustomerCreateDTO.java              ← 入参 DTO（@Valid）
    └── vo/
        └── CustomerVO.java                     ← 出参 VO（白名单）

src/main/resources/
└── mapper/                                     ← XML 统一放这里
    └── customer/
        └── CustomerMapper.xml                  ← 手写 SQL
```

---

## 4️⃣ 完整 CRUD 模板

### 4.1 Entity（纯 POJO，无任何 ORM 注解）

```java
package com.example.demo.customer;

import java.time.LocalDateTime;

/**
 * 客户实体。纯 POJO，不需任何 MyBatis 注解。
 */
public class Customer {
    private Long id;
    private String name;
    private String phone;
    private String email;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    /** 逻辑删除标记：0=未删, 1=已删 */
    private Integer deleted;

    // === getters / setters ===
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

### 4.2 Mapper 接口（**不继承 BaseMapper**）

```java
package com.example.demo.customer;

import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Param;
import java.util.List;

/**
 * 客户 Mapper。手写 SQL 版，**不继承** BaseMapper。
 */
@Mapper
public interface CustomerMapper {

    /** 插入客户，返回主键 */
    int insert(Customer customer);

    /** 按 ID 查（自动过滤已逻辑删除） */
    Customer selectById(@Param("id") Long id);

    /** 分页查询 + 关键词模糊匹配 */
    List<Customer> selectPage(@Param("offset") int offset,
                              @Param("size") int size,
                              @Param("keyword") String keyword);

    /** 总数（用于分页） */
    long count(@Param("keyword") String keyword);

    /** 按 ID 更新（非空字段） */
    int updateById(Customer customer);

    /** 逻辑删除 */
    int logicDeleteById(@Param("id") Long id);
}
```

### 4.3 Mapper XML（手写 SQL）

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.demo.customer.CustomerMapper">

    <!-- 通用列：排除 deleted，避免业务代码不小心读到已删数据 -->
    <sql id="baseColumns">
        id, name, phone, email, created_at, updated_at
    </sql>

    <!-- 1. 插入 -->
    <insert id="insert" useGeneratedKeys="true" keyProperty="id">
        INSERT INTO customer (name, phone, email, created_at, updated_at)
        VALUES (#{name}, #{phone}, #{email}, NOW(), NOW())
    </insert>

    <!-- 2. 按 ID 查（已过滤逻辑删除） -->
    <select id="selectById" resultType="Customer">
        SELECT <include refid="baseColumns"/>
        FROM customer
        WHERE id = #{id} AND deleted = 0
    </select>

    <!-- 3. 分页 + 关键词搜索 -->
    <select id="selectPage" resultType="Customer">
        SELECT <include refid="baseColumns"/>
        FROM customer
        <where>
            deleted = 0
            <if test="keyword != null and keyword != ''">
                AND name LIKE CONCAT('%', #{keyword}, '%')
            </if>
        </where>
        ORDER BY created_at DESC
        LIMIT #{size} OFFSET #{offset}
    </select>

    <!-- 4. 总数 -->
    <select id="count" resultType="long">
        SELECT COUNT(*) FROM customer
        <where>
            deleted = 0
            <if test="keyword != null and keyword != ''">
                AND name LIKE CONCAT('%', #{keyword}, '%')
            </if>
        </where>
    </select>

    <!-- 5. 按 ID 更新（动态 SQL：只更新非空字段） -->
    <update id="updateById">
        UPDATE customer
        <set>
            <if test="name != null">name = #{name},</if>
            <if test="phone != null">phone = #{phone},</if>
            <if test="email != null">email = #{email},</if>
            updated_at = NOW()
        </set>
        WHERE id = #{id} AND deleted = 0
    </update>

    <!-- 6. 逻辑删除 -->
    <update id="logicDeleteById">
        UPDATE customer SET deleted = 1, updated_at = NOW()
        WHERE id = #{id} AND deleted = 0
    </update>

</mapper>
```

### 4.4 Service 接口（同 MyBatis-Plus 版）

```java
package com.example.demo.customer;

import com.example.demo.common.api.PageResult;
import java.util.List;

public interface CustomerService {

    Long create(CustomerCreateDTO dto);

    CustomerVO getById(Long id);

    PageResult<CustomerVO> page(int pageNo, int pageSize, String keyword);

    void update(Long id, CustomerCreateDTO dto);

    void delete(Long id);
}
```

### 4.5 Service 实现（手写分页）

```java
package com.example.demo.customer;

import com.example.demo.common.api.PageResult;
import com.example.demo.common.exception.BizException;
import org.springframework.beans.BeanUtils;
import org.springframework.stereotype.Service;
import java.util.List;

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
    public CustomerVO getById(Long id) {
        Customer c = mapper.selectById(id);
        if (c == null) throw new BizException(4041, "客户不存在");
        return toVO(c);
    }

    @Override
    public PageResult<CustomerVO> page(int pageNo, int pageSize, String keyword) {
        // ✅ 手动分页：先 count，再查数据
        long total = mapper.count(keyword);
        if (total == 0) return PageResult.empty();
        int offset = (pageNo - 1) * pageSize;
        List<Customer> list = mapper.selectPage(offset, pageSize, keyword);
        return PageResult.of(pageNo, pageSize, total, list.stream().map(this::toVO).toList());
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
        int rows = mapper.logicDeleteById(id);
        if (rows == 0) throw new BizException(4041, "客户不存在");
    }

    private CustomerVO toVO(Customer c) {
        return new CustomerVO(c.getId(), c.getName(), c.getPhone(), c.getEmail(), c.getCreatedAt());
    }
}
```

### 4.6 Controller（同 MyBatis-Plus 版）

```java
package com.example.demo.customer;

import com.example.demo.common.api.PageResult;
import com.example.demo.common.api.Result;
import jakarta.validation.Valid;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    private final CustomerService service;

    public CustomerController(CustomerService service) {
        this.service = service;
    }

    @PostMapping
    public Result<Long> create(@Valid @RequestBody CustomerCreateDTO dto) {
        return Result.ok(service.create(dto));
    }

    @GetMapping("/{id}")
    public Result<CustomerVO> get(@PathVariable Long id) {
        return Result.ok(service.getById(id));
    }

    @GetMapping
    public Result<PageResult<CustomerVO>> page(
            @RequestParam(defaultValue = "1") int pageNo,
            @RequestParam(defaultValue = "10") int pageSize,
            @RequestParam(required = false) String keyword) {
        return Result.ok(service.page(pageNo, pageSize, keyword));
    }

    @PutMapping("/{id}")
    public Result<Void> update(@PathVariable Long id, @Valid @RequestBody CustomerCreateDTO dto) {
        service.update(id, dto);
        return Result.ok();
    }

    @DeleteMapping("/{id}")
    public Result<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return Result.ok();
    }
}
```

### 4.7 PageResult 通用类（common 包）

```java
package com.example.demo.common.api;

import java.util.List;

/**
 * 分页结果封装。Java 21 Record 实现，跨 ORM 复用。
 */
public record PageResult<T>(int pageNo, int pageSize, long total, List<T> records) {

    public static <T> PageResult<T> empty() {
        return new PageResult<>(0, 0, 0, List.of());
    }

    public static <T> PageResult<T> of(int pageNo, int pageSize, long total, List<T> records) {
        return new PageResult<>(pageNo, pageSize, total, records);
    }
}
```

---

## 5️⃣ 共存策略：MP + 手写 MyBatis 同项目

> 大型项目里"简单模块用 MP，复杂报表用手写 MyBatis"是最佳实践。

### 5.1 目录组织

```
src/main/java/com/example/demo/
├── customer/                       ← 简单模块（MP）
│   ├── Customer.java
│   ├── CustomerMapper.java         ← extends BaseMapper<Customer>
│   └── CustomerServiceImpl.java    ← 用 LambdaQueryWrapper
│
├── report/                         ← 复杂模块（手写 MyBatis）
│   ├── SalesReport.java
│   ├── SalesReportMapper.java      ← 纯接口（不继承）
│   └── SalesReportServiceImpl.java
│
└── config/
    └── MyBatisConfig.java          ← 可选：MyBatis 全局配置
```

### 5.2 共存配置

```yaml
# 两种 ORM 共存只需要一个 starter：用 MP 的（它也支持 XML）
mybatis-plus:
  mapper-locations: classpath:mapper/**/*.xml   # MP 会扫描这里加载 XML
  configuration:
    map-underscore-to-camel-case: true
```

> ⚠️ **铁律**：同一个 Entity 不能"今天 MP 明天手写 MyBatis"——选一个方向固定下来。  
> 简单模块的 Entity 用 MP，复杂报表的 VO 用手写 MyBatis，**两者不冲突**。

---

## 6️⃣ 3 个反模式警告 🚨

### ❌ 反模式 1：Mapper 接口堆满 `@Select` / `@Update`

```java
// ❌ 错误：注解 SQL 散落、难维护
@Mapper
public interface CustomerMapper {
    @Select("SELECT * FROM customer WHERE name = #{name}")
    List<Customer> findByName(String name);
    
    @Update("UPDATE customer SET email=#{email} WHERE id=#{id}")
    void updateEmail(@Param("id") Long id, @Param("email") String email);
}
```

```java
// ✅ 正确：简单等值用 MP Wrapper，复杂 SQL 用 XML
// 不在接口上加 @Select/@Update 注解
```

### ❌ 反模式 2：XML 里写所有 SQL

```xml
<!-- ❌ 错误：连 SELECT * FROM customer WHERE id = #{id} 都写 XML -->
<select id="selectById" resultType="Customer">
    SELECT * FROM customer WHERE id = #{id}
</select>
```

> ✅ **90% 的 SQL 应该用 Wrapper 解决**（除非这个模块明确选用了手写 MyBatis）。  
> XML 只应该出现在：跨表 JOIN、子查询、数据库方言（`FOR UPDATE` / `FORCE INDEX`）、分页 COUNT。

### ❌ 反模式 3：循环查询 N+1

```java
// ❌ 错误：100 个订单 = 101 次查询
List<Order> orders = orderMapper.selectList(null);
for (Order order : orders) {
    User user = userMapper.selectById(order.getUserId());
}
```

```xml
<!-- ✅ 正确：一次 JOIN 搞定（这就是为什么要"手写 MyBatis"） -->
<select id="selectOrdersWithUser" resultMap="orderWithUser">
    SELECT o.*, u.name AS userName, u.email AS userEmail
    FROM `order` o
    LEFT JOIN `user` u ON o.user_id = u.id
    WHERE o.deleted = 0
</select>
```

---

## 7️⃣ 与 `springboot3-crud-gen` 主体的衔接

`crud-gen` SKILL.md 第 0.5 步（ORM 选择）**强制询问**用户：

```text
🤖 在写代码前先确认 ORM 偏好：
"本模块用 MyBatis-Plus（默认，零 SQL）还是手写 MyBatis（XML 管理 SQL）？"
- 默认（80% 场景）→ MyBatis-Plus，走主模板
- 复杂报表/跨表 JOIN → 手写 MyBatis，**加载 templates/mybatis-template.md**
```

主模板其余步骤（信号灯自检、3-5 个澄清问题、分步生成、SQL 落地、测试清单）**保持不变**。

---

> **资料可信度**：
> - ✅ **已确认**：MyBatis 3.0.4 / PageHelper 2.1.0 / `mybatis-spring-boot-starter` 坐标来自 [mybatis.org](https://mybatis.org/spring-boot-starter/mybatis-spring-boot-starter/) 官方
> - ✅ **已确认**：XML 动态 SQL 语法、`<where>`/`<if>`/`<foreach>`/`<set>` 来自 MyBatis 3 官方手册
> - 💡 **实践经验**：选型表评价、共存策略、反模式警告来自社区共识

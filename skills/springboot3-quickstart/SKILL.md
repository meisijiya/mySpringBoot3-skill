---
name: springboot3-quickstart
description: Use when the user wants to scaffold a new Spring Boot 3.5+ Java 21 backend project from an empty directory, or when a vibecoding user says 新建项目/从零开始/脚手架/初始化/scaffold, or when the project root has no pom.xml/build.gradle. Do NOT use for adding features to an existing project (use springboot3-crud-gen), fixing startup errors (use springboot3-debug), or deploying an existing jar (use springboot3-deploy).
---

# Spring Boot 3.5+ Java 21 项目初始化

## Overview

为 vibecoding 用户/初级开发者生成**最小可运行**的 Spring Boot 3.5+ Java 21 后端骨架。
默认 ORM = **MyBatis-Plus**，默认 dev DB = **H2**，**强制开启虚拟线程**。

> 🔑 **核心原则**："最小可运行 + 全局异常已就位"——不塞微服务、不预设 Redis/Kafka、不接 OAuth。

---

## When to Use / When NOT to Use

### ✅ When to Use

- 用户给出空目录并说"新建 Spring Boot 项目"
- 用户描述需求时**没有** `pom.xml` / `build.gradle`
- 用户明确要 Java 21（虚拟线程 / Record / 模式匹配）
- 已有 Spring Boot 项目但**完全没业务代码**——视为"准空白"，先调 quickstart 补齐骨架

### ❌ When NOT to Use

- 项目已有 `pom.xml` 且用户问"加个接口" → 调 `springboot3-crud-gen`
- 用户报启动失败 → 调 `springboot3-debug`
- 用户问"怎么部署" → 调 `springboot3-deploy`
- 用户明确要 JPA/Hibernate → 拒绝并说明本 Skill 默认 MyBatis-Plus

---

## Workflow

| 步骤 | 做什么 | 产出 |
|------|--------|------|
| 1 | **问 1 个澄清问题**：QPS 规模预估？| 决定要不要简化（< 10 QPS → 一切从简） |
| 2 | **问 1 个澄清问题**：预期表数量级？| < 10 张表 → 单库；> 50 张 → 提示用户考虑分库（**仍不引入 ShardingSphere**） |
| 3 | **输出目录结构清单**让用户确认 | 用户回复"OK"再生成 |
| 4 | **生成 `pom.xml`**（含 Java 21、MyBatis-Plus、H2、虚拟线程提示） | `pom.xml` |
| 5 | **生成 `application.yml`** + `application-dev.yml` + `application-prod.yml` | 3 个 yml |
| 6 | **生成 Application 入口** | `XxxApplication.java` |
| 7 | **生成全局异常处理**（防错点 10） | `GlobalExceptionHandler.java` |
| 8 | **生成 Result 包装类** | `Result.java`（Record 实现） |
| 9 | **生成一个 `/api/ping` 健康检查接口** | `PingController.java` |
| 10 | **输出"如何启动 + 如何访问 H2 Console"清单** | 文本 |
| 11 | **询问下一步**：进入 🔵 CRUD 阶段吗？| 用户确认后由主 skill 调 `springboot3-crud-gen` |

> ⚠️ **步骤 1-2 必做**——防错点 7（推过复杂方案）就是栽在这两步被跳过。

---

## MUST DO

| # | 规则 |
|---|------|
| 1 | **Java 版本必须 21**（`<java.version>21</java.version>`） |
| 2 | **MyBatis-Plus 必须包含** `mybatis-plus-spring-boot3-starter`（**不是** `spring-data-jpa`） |
| 3 | **dev profile 默认 H2**，**prod profile 用 MySQL**（驱动类可注释，部署时放开） |
| 4 | **`spring.threads.virtual.enabled=true`** 必须出现在 `application.yml` 公共段 |
| 5 | **全局异常处理类必须生成**（防错点 10） |
| 6 | **Result 包装类用 Java 21 Record** 实现 |
| 7 | **Lombok 不强制**——能省就省，推荐用 Record 替代 |
| 8 | **必须输出"启动后访问 3 个 URL"清单**：H2 Console + `/api/ping` + Swagger（如有） |
| 9 | **目录结构按领域分包**（`com.example.demo.customer` / `com.example.demo.order`），**不按层分包**（禁止 `controller/service/mapper` 平铺） |

---

## MUST NOT DO

| # | 禁止行为 | 为什么 |
|---|---------|--------|
| 1 | ❌ **不要生成 `spring-boot-starter-data-jpa` 依赖** | 防错点 6：本 Skill 默认 MyBatis-Plus |
| 2 | ❌ **不要引入 Redis / Kafka / RabbitMQ 依赖** | 防错点 7：vibecoding 阶段不需要，引入 = 启动失败 / 配置错误 |
| 3 | ❌ **不要引入 Spring Cloud / Nacos / Sentinel 依赖** | 防错点 7：单服务足够 |
| 4 | ❌ **不要生成 Security / OAuth2 / JWT 配置** | 防错点 7：留到用户明确要"加登录"时再做 |
| 5 | ❌ **不要生成 Dockerfile**（这是 deploy 子 skill 的事） | 职责切分 |
| 6 | ❌ **不要生成完整业务表 SQL** | CRUD 子 skill 写 |
| 7 | ❌ **不要把 dev/prod 密码写真实值** | 用 `${DB_PASSWORD:dev}` 占位 |
| 8 | ❌ **不要省略全局异常处理类** | 防错点 10：每个项目必须有 |
| 9 | ❌ **不要推荐 `spring init` 脚手架让用户去 start.spring.io 点点点** | vibecoding 用户要的是 AI 直接生成代码，不是再跳浏览器 |

---

## Quick Reference

### 生成的目录结构

```
demo/
├── pom.xml
├── src/main/java/com/example/demo/
│   ├── DemoApplication.java
│   ├── common/
│   │   ├── result/Result.java            ← Record 包装类
│   │   ├── exception/
│   │   │   ├── BizException.java         ← 业务异常
│   │   │   └── GlobalExceptionHandler.java   ← @RestControllerAdvice
│   │   └── ping/PingController.java      ← 健康检查
│   └── (后续 customer/order/... 由 crud-gen 生成)
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-prod.yml
│   └── schema.sql                        ← H2 测试数据（可选）
```

### pom.xml 关键依赖（**仅列必要**）

```xml
<!-- 父 POM 用 Spring Boot 3.5.x BOM -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.12</version>
    <relativePath/>
</parent>

<properties>
    <java.version>21</java.version>
    <mybatis-plus.version>3.5.9</mybatis-plus.version>
</properties>

<dependencies>
    <!-- Web（内嵌 Tomcat） -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- ✅ MyBatis-Plus for Spring Boot 3 -->
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
        <version>${mybatis-plus.version}</version>
    </dependency>

    <!-- ✅ H2 dev DB（scope=runtime，prod 不用） -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- ✅ MySQL 驱动（prod 用，dev 留个占位） -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- ✅ 参数校验 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- 测试 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### application.yml（公共段）

```yaml
spring:
  application:
    name: demo
  profiles:
    active: dev   # 本地默认 dev；部署时改为 prod
  threads:
    virtual:
      enabled: true   # ✅ 必开——Java 21 虚拟线程

server:
  port: 8080

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl   # dev 看 SQL
  global-config:
    db-config:
      logic-delete-field: deleted   # 启用逻辑删除（统一字段名）
      id-type: auto
```

### application-dev.yml

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:demo;MODE=MySQL;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password: ""
  h2:
    console:
      enabled: true
      path: /h2-console   # 浏览器访问 http://localhost:8080/h2-console
  sql:
    init:
      mode: always
      schema-locations: classpath:schema.sql
      data-locations: classpath:data.sql
```

### application-prod.yml

```yaml
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST:127.0.0.1}:${DB_PORT:3306}/${DB_NAME:demo}?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
    username: ${DB_USER:demo}
    password: ${DB_PASSWORD:demo}   # ⚠️ 部署时用环境变量覆盖
    driver-class-name: com.mysql.cj.jdbc.Driver
```

### DemoApplication.java

```java
package com.example.demo;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * 应用入口。@MapperScan 指向 MyBatis-Plus Mapper 接口所在包。
 */
@SpringBootApplication
@MapperScan("com.example.demo.**.mapper")
public class DemoApplication {

    /**
     * 启动 Spring Boot 应用。
     * @param args 启动参数
     */
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

### common/result/Result.java

```java
package com.example.demo.common.result;

/**
 * 统一 API 响应包装。用 Java 21 Record 实现，不可变、线程安全。
 *
 * @param code 业务状态码（0=成功，其他=失败）
 * @param msg  提示信息
 * @param data 业务数据
 */
public record Result<T>(int code, String msg, T data) {

    /** 成功（无数据） */
    public static Result<Void> ok() {
        return new Result<>(0, "ok", null);
    }

    /** 成功（带数据） */
    public static <T> Result<T> ok(T data) {
        return new Result<>(0, "ok", data);
    }

    /** 业务失败 */
    public static <T> Result<T> fail(int code, String msg) {
        return new Result<>(code, msg, null);
    }
}
```

### common/exception/BizException.java

```java
package com.example.demo.common.exception;

/**
 * 业务异常。Service 层抛出，由 GlobalExceptionHandler 统一翻译为 HTTP 响应。
 */
public class BizException extends RuntimeException {

    private final int code;

    public BizException(int code, String msg) {
        super(msg);
        this.code = code;
    }

    public BizException(String msg) {
        this(5001, msg);
    }

    public int getCode() {
        return code;
    }
}
```

### common/exception/GlobalExceptionHandler.java（**防错点 10**）

```java
package com.example.demo.common.exception;

import com.example.demo.common.result.Result;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.stream.Collectors;

/**
 * 全局异常处理（防错点 10）。所有 Controller 抛出的异常都走这里。
 */
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    /** 业务异常 → 200 + 自定义 code */
    @ExceptionHandler(BizException.class)
    public Result<Void> handleBiz(BizException e) {
        log.warn("BizException: code={}, msg={}", e.getCode(), e.getMessage());
        return Result.fail(e.getCode(), e.getMessage());
    }

    /** @Valid 校验失败 → 400 */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Result<Void>> handleValid(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
                .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
                .collect(Collectors.joining("; "));
        log.warn("Validation failed: {}", msg);
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(Result.fail(4000, msg));
    }

    /** 兜底异常 → 500 + 不暴露堆栈给前端 */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<Result<Void>> handleAny(Exception e) {
        log.error("Unhandled exception", e);   // 堆栈写日志
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(Result.fail(5000, "server error"));
    }
}
```

### common/ping/PingController.java

```java
package com.example.demo.common.ping;

import com.example.demo.common.result.Result;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * 健康检查。给前端 / 部署探活用。
 */
@RestController
@RequestMapping("/api")
public class PingController {

    /**
     * 探活接口。返回 "pong"。
     * @return Result&lt;String&gt; 包含 "pong"
     */
    @GetMapping("/ping")
    public Result<String> ping() {
        return Result.ok("pong");
    }
}
```

### schema.sql（H2 测试表，**仅 dev**）

```sql
-- 演示表：让 H2 启动后有数据可查
DROP TABLE IF EXISTS customer;
CREATE TABLE customer (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(64) NOT NULL,
    phone       VARCHAR(32),
    deleted     TINYINT DEFAULT 0,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 启动清单（输出给用户）

```text
✅ 启动后请依次访问：

1. http://localhost:8080/api/ping
   期望响应：{"code":0,"msg":"ok","data":"pong"}

2. http://localhost:8080/h2-console
   JDBC URL: jdbc:h2:mem:demo
   User: sa
   Password: （留空）
   点 Connect 后能看到 customer 表

3. mvn spring-boot:run   # 启动命令
   mvn clean package -DskipTests   # 打包命令（部署用）
```

---

## Common Mistakes

| # | 症状 | 修复 |
|---|------|------|
| 1 | 用户跑起来后 H2 Console 404 | 确认 `spring.h2.console.enabled=true` 在 **dev profile** 而非公共段 |
| 2 | 用户报"找不到 Mapper Bean" | 检查 `@MapperScan` 包路径与 `com.example.demo.**.mapper` 一致；漏注解或包名错 |
| 3 | 用户问"虚拟线程没生效" | 必须 Java 21 运行（`java -version` 是 21.x），且 Spring Boot 3.2+ |
| 4 | 用户问"dev 跑得好好的 prod 启动失败" | 99% 是 DB 密码占位符没替换——提示用 `--spring.profiles.active=prod` + 环境变量 |
| 5 | 用户跑 `mvn package` 后说 jar 找不到主类 | 确认 pom.xml 没手写 `<build>` 段覆盖 Spring Boot 默认插件 |
| 6 | 用户问"能加 Swagger 吗" | **当前不生成 Swagger**——如果用户明确要，调 `springboot3-crud-gen` 时一起加 `springdoc-openapi-starter-webmvc-ui` |
| 7 | 用户跑起来后接口返回 `Whitelabel Error Page` | 99% 是漏了 `@RestControllerAdvice`——重新生成 GlobalExceptionHandler.java |

---

## 🔗 与其他子 skill 的衔接

| 完成后下一步 | 调谁 |
|------------|------|
| 用户要写第一个业务接口 | `springboot3-crud-gen` |
| 启动报错了 | `springboot3-debug` |
| 想打包到服务器 | `springboot3-deploy` |

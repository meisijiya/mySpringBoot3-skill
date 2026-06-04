---
name: springboot3-deploy
description: Use when a Spring Boot 3.5+ Java 21 project is ready to ship to a server, and the user message signals 部署/上线/打包/jar/Docker/Dockerfile/生产环境/profile/健康检查/日志切割. Requires the project to have a working pom.xml/build.gradle with at least one CRUD module. Do NOT use for initial scaffolding (use springboot3-quickstart), for adding new features (use springboot3-crud-gen), or for fixing startup errors (use springboot3-debug).
---

# Spring Boot 3.5+ Java 21 部署助手

## Overview

为 vibecoding 用户/初级开发者提供**生产级最小部署方案**。
**核心原则**："**4 件套必交付 + 部署前清单必走一遍**"。

> 🔑 **防错点 9**：99% 的 vibecoding 用户第一次部署都漏掉其中之一。**4 件套** = profile + 健康检查 + 日志切割 + Docker 镜像。

---

## When to Use / When NOT to Use

### ✅ When to Use

- 用户说"打包"、"部署"、"上线"、"Docker"、"生产环境"
- 用户已完成本地开发，要发到服务器
- 用户问"怎么发布到 Linux 服务器"
- 用户问"健康检查怎么配"、"日志怎么按天切"

### ❌ When NOT to Use

- 项目还是空白 → 调 `springboot3-quickstart`
- 要加新功能 → 调 `springboot3-crud-gen`
- 启动报错 → 调 `springboot3-debug`
- 用户要"上 K8s / Helm Chart" → 不在本 Skill 范围（提示用户找 DevOps 工具）

---

## 🚦 Workflow（**4 件套 + 清单**）

### 步骤 1：问 3 个澄清问题

| # | 必问问题 | 用途 |
|---|---------|------|
| 1 | **目标服务器**：单机 / Docker / docker-compose / k8s？ | 决定生成 Dockerfile / compose / k8s manifest |
| 2 | **数据库**：MySQL 是否已经准备好？连接信息？ | 决定 yml 是否要带初始化脚本 |
| 3 | **HTTPS 需求**：是否需要 SSL 证书？ | 决定是否生成 Nginx 反代配置 |

> 用户答"单机" → 只给 jar 启动脚本；答"docker" → 给 Dockerfile + compose。

### 步骤 2：交付 4 件套

| # | 交付物 | 文件路径 | 必含内容 |
|---|--------|---------|---------|
| 1 | **profile 配置** | `application-prod.yml` | DB 用环境变量、关闭 SQL 日志、HTTPS 端点 |
| 2 | **健康检查** | pom 加 `actuator` 依赖 | `/actuator/health`、liveness、readiness 探针 |
| 3 | **日志切割** | `logback-spring.xml` | 按天切、保留 30 天、压缩归档 |
| 4 | **Docker 镜像** | `Dockerfile` | 多阶段构建、用 eclipse-temurin:21-jre、精简镜像 |

### 步骤 3：交付辅助文件

| 文件 | 适用场景 |
|------|---------|
| `docker-compose.yml` | 一键起 MySQL + 应用 |
| `start.sh` / `demo.service`（systemd） | 单机部署 |
| `nginx.conf` 片段 | HTTPS 反代 |
| `.dockerignore` | 减小镜像体积 |

### 步骤 4：输出**部署前检查清单**（**必做，11 项**）

```text
✅ 部署前必查清单（漏一项都可能翻车）：

□ 1. 目标服务器装了 Java 21？（java -version 看到 21.x）
□ 2. MySQL 已创建数据库 demo？（CREATE DATABASE demo DEFAULT CHARSET utf8mb4）
□ 3. 环境变量 DB_USER / DB_PASSWORD / DB_HOST 已设置？
□ 4. 端口 8080 防火墙已开？（或决定改 server.port）
□ 5. /var/log/demo 目录已建且应用有写权限？
□ 6. 应用 jar 路径 /opt/demo/demo.jar 已规划？
□ 7. 启动用户是非 root？（生产安全要求）
□ 8. JVM 参数已规划？建议：-Xms512m -Xmx512m -XX:+UseG1GC
□ 9. /actuator/health 接口能 200？（部署后立即 curl 验证）
□ 10. 时区是 Asia/Shanghai？（date 命令看）
□ 11. 字符集是 UTF-8？（locale 命令看）
```

### 步骤 5：输出"部署后验证清单"

```text
✅ 部署后立即验证（按顺序）：

1. curl http://localhost:8080/api/ping → {"code":0,"msg":"ok","data":"pong"}
2. curl http://localhost:8080/actuator/health → {"status":"UP"}
3. 调一个写接口（POST）→ 看日志是否记录 SQL
4. 看日志切割是否生效：ls /var/log/demo/ 应该看到 demo.log.YYYY-MM-DD
5. 看磁盘：df -h /var/log
```

---

## MUST DO

| # | 规则 | 对应防错点 |
|---|------|-----------|
| 1 | **4 件套必须全部生成**（profile / 健康检查 / 日志 / Docker） | 防错点 9 |
| 2 | **prod profile 的密码必须用环境变量**（`${DB_PASSWORD}`） | 安全 + 灵活 |
| 3 | **必须生成部署前 11 项检查清单** | 防错点 9 |
| 4 | **JVM 参数必须包含时区 + 字符集 + G1GC** | 防止乱码和时区错乱 |
| 5 | **Dockerfile 用多阶段构建**，运行镜像用 `eclipse-temurin:21-jre`（不是 jdk） | 镜像体积 |
| 6 | **日志切割必须按天**（`TimeBasedRollingPolicy`） | 防磁盘爆 |
| 7 | **actuator 健康检查必须暴露 `/actuator/health`** | k8s 探针 / 负载均衡探活 |
| 8 | **prod 关闭 SQL 日志**（避免泄露数据到日志） | 安全 |
| 9 | **生成 systemd unit 时指定非 root 用户** | 安全 |
| 10 | **必须给"部署后立即验证"清单** | 防止"装好但跑不起来" |

---

## MUST NOT DO

| # | 禁止行为 | 为什么 |
|---|---------|--------|
| 1 | ❌ **不要在 yml 里写真实密码** | 安全事故 |
| 2 | ❌ **不要生成 k8s manifest / Helm Chart** | vibecoding 阶段不需要 |
| 3 | ❌ **不要把 dev 的 H2 配置带到 prod** | prod 必须 MySQL |
| 4 | ❌ **不要建议用 `java -jar demo.jar &` 后台跑** | 没日志切割、没自启 |
| 5 | ❌ **不要省略 logback-spring.xml** | 默认 Spring Boot 日志不会切 |
| 6 | ❌ **不要在 Dockerfile 里 COPY 整个项目** | 镜像臃肿 |
| 7 | ❌ **不要建议用 root 跑应用** | 安全 |
| 8 | ❌ **不要跳过"部署前清单"直接给部署命令** | 翻车高发 |
| 9 | ❌ **不要用 `openjdk:21` 这种非官方镜像** | 推荐 `eclipse-temurin:21-jre` |
| 10 | ❌ **不要在 prod 启用 H2 Console** | 严重安全风险 |

---

## Quick Reference：4 件套代码模板

### ① application-prod.yml（**profile 拆分**）

```yaml
spring:
  application:
    name: demo
  profiles:
    active: prod   # 部署时确认是 prod
  threads:
    virtual:
      enabled: true
  datasource:
    url: jdbc:mysql://${DB_HOST:127.0.0.1}:${DB_PORT:3306}/${DB_NAME:demo}?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8&useUnicode=true
    username: ${DB_USER:demo}
    password: ${DB_PASSWORD:CHANGEME}   # ⚠️ 必须用环境变量注入；默认值不能等于弱密码
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
  sql:
    init:
      mode: never   # ⚠️ prod 不要执行 schema.sql

server:
  port: 8080
  compression:
    enabled: true
  shutdown: graceful

# ❌ prod 关闭 SQL 日志（防止数据泄露）
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.nologging.NoLoggingImpl

# ✅ 健康检查端点
management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      show-details: when-authorized   # 不要暴露 details 给所有人
      probes:
        enabled: true
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

### ② pom.xml 增量（**健康检查**）

```xml
<!-- ✅ Actuator：健康检查 + 探针 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### ③ logback-spring.xml（**日志切割**）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- 控制台输出（开发 / Docker 日志） -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- 文件输出 + 按天切割 + 保留 30 天 + 压缩归档 -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>/var/log/demo/demo.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>/var/log/demo/demo.%d{yyyy-MM-dd}.log.gz</fileNamePattern>
            <maxHistory>30</maxHistory>
            <totalSizeCap>10GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>

    <!-- 第三方日志调低噪音 -->
    <logger name="com.example.demo" level="INFO"/>
    <logger name="org.springframework" level="WARN"/>
    <logger name="com.zaxxer.hikari" level="WARN"/>

</configuration>
```

### ④ Dockerfile（**多阶段构建**）

```dockerfile
# ========== 阶段 1：构建 ==========
FROM eclipse-temurin:21-jdk AS builder
WORKDIR /build

# 先 COPY pom 利用 Docker 缓存
COPY pom.xml .
RUN mvn -B dependency:go-offline

COPY src ./src
RUN mvn -B clean package -DskipTests

# ========== 阶段 2：运行 ==========
FROM eclipse-temurin:21-jre
WORKDIR /app

# 时区 + 字符集
ENV TZ=Asia/Shanghai \
    LANG=C.UTF-8 \
    JAVA_OPTS="-Xms512m -Xmx512m -XX:+UseG1GC -Duser.timezone=Asia/Shanghai -Dfile.encoding=UTF-8"

COPY --from=builder /build/target/*.jar app.jar

# 非 root 用户
RUN groupadd -r demo && useradd -r -g demo demo \
    && mkdir -p /var/log/demo \
    && chown -R demo:demo /var/log/demo /app
USER demo

EXPOSE 8080
# 用 wget 而非 curl：eclipse-temurin:21-jre 精简版**没有 curl**，但 wget 是基础镜像自带
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD wget -q --spider http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar app.jar"]
```

> ✅ **本 Skill 默认推荐用 `wget`**（如上方 Dockerfile 所示）——`eclipse-temurin:21-jre` 精简版**没有 curl** 但 `wget` 基础镜像自带。
> **生产推荐**：用 k8s/容器平台的 liveness/readiness 探针，不依赖容器内 HEALTHCHECK（k8s 探针配置见 deploy 章节末）。

### ⑤ docker-compose.yml（一键起 MySQL + 应用）

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: demo-mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-rootpass}
      MYSQL_DATABASE: ${DB_NAME:-demo}
      MYSQL_USER: ${DB_USER:-demo}
      MYSQL_PASSWORD: ${DB_PASSWORD:-demopass}
      TZ: Asia/Shanghai
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --default-authentication-plugin=mysql_native_password
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 3s
      retries: 5

  app:
    build: .
    container_name: demo-app
    depends_on:
      mysql:
        condition: service_healthy
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      DB_NAME: ${DB_NAME:-demo}
      DB_USER: ${DB_USER:-demo}
      DB_PASSWORD: ${DB_PASSWORD:-demopass}
      TZ: Asia/Shanghai
    ports:
      - "8080:8080"
    volumes:
      - ./logs:/var/log/demo   # 日志挂载到宿主机
    restart: unless-stopped

volumes:
  mysql-data:
```

### ⑥ demo.service（**systemd 自启**）

```ini
[Unit]
Description=Demo Spring Boot Application
After=network.target mysql.service
Wants=mysql.service

[Service]
Type=simple
User=demo
Group=demo
WorkingDirectory=/opt/demo
Environment="DB_HOST=127.0.0.1"
Environment="DB_PORT=3306"
Environment="DB_NAME=demo"
Environment="DB_USER=demo"
Environment="DB_PASSWORD=demopass"   # ⚠️ 生产建议用 EnvironmentFile=
Environment="TZ=Asia/Shanghai"
Environment="JAVA_OPTS=-Xms512m -Xmx512m -XX:+UseG1GC -Duser.timezone=Asia/Shanghai -Dfile.encoding=UTF-8"
ExecStart=/usr/bin/java $JAVA_OPTS -jar /opt/demo/demo.jar
SuccessExitStatus=143
Restart=always
RestartSec=10

# 日志走 journald
StandardOutput=journal
StandardError=journal
SyslogIdentifier=demo

[Install]
WantedBy=multi-user.target
```

### ⑦ start.sh（**快速启动脚本**）

```bash
#!/bin/bash
# /opt/demo/start.sh
# 用法：./start.sh start | stop | restart | status

APP_NAME=demo
APP_JAR=/opt/demo/demo.jar
APP_USER=demo
LOG_DIR=/var/log/demo

case "$1" in
    start)
        echo "Starting $APP_NAME..."
        mkdir -p $LOG_DIR
        chown -R $APP_USER:$APP_USER $LOG_DIR
        sudo -u $APP_USER nohup java \
            -Xms512m -Xmx512m \
            -XX:+UseG1GC \
            -Duser.timezone=Asia/Shanghai \
            -Dfile.encoding=UTF-8 \
            -jar $APP_JAR \
            --spring.profiles.active=prod \
            > $LOG_DIR/stdout.log 2>&1 &
        echo $! > /var/run/$APP_NAME.pid
        echo "Started, PID: $(cat /var/run/$APP_NAME.pid)"
        ;;
    stop)
        PID=$(cat /var/run/$APP_NAME.pid 2>/dev/null)
        if [ -n "$PID" ]; then
            kill $PID && echo "Stopped $APP_NAME (PID $PID)"
            rm -f /var/run/$APP_NAME.pid
        fi
        ;;
    restart) $0 stop; sleep 2; $0 start ;;
    status)
        PID=$(cat /var/run/$APP_NAME.pid 2>/dev/null)
        if [ -n "$PID" ] && kill -0 $PID 2>/dev/null; then
            echo "$APP_NAME is running (PID $PID)"
        else
            echo "$APP_NAME is not running"
        fi
        ;;
    *) echo "Usage: $0 {start|stop|restart|status}" ;;
esac
```

### ⑧ .dockerignore

```
target/
.idea/
.vscode/
*.iml
.git/
.gitignore
.mvn/
mvnw
mvnw.cmd
README.md
```

---

## 部署流程示例

### 方案 A：单机 jar 部署

```bash
# 服务器上
1. 上传 demo.jar 到 /opt/demo/
2. 装 Java 21：apt install -y openjdk-21-jre
3. 写 demo.service 到 /etc/systemd/system/
4. 创建 demo 用户：useradd -r -m -s /bin/bash demo
5. mkdir -p /var/log/demo && chown demo:demo /var/log/demo
6. 在 /opt/demo/env 写环境变量（DB_HOST/DB_USER/DB_PASSWORD）
7. systemctl daemon-reload
8. systemctl enable demo && systemctl start demo
9. systemctl status demo
10. curl http://localhost:8080/actuator/health
```

### 方案 B：docker-compose 一键起

```bash
# 服务器上
1. 上传项目（含 Dockerfile + docker-compose.yml）
2. 在项目根写 .env 文件：DB_USER=demo / DB_PASSWORD=xxx / MYSQL_ROOT_PASSWORD=xxx
3. docker compose up -d --build
4. docker compose ps   # 看健康状态
5. docker compose logs -f app
6. curl http://localhost:8080/actuator/health
```

---

## Common Mistakes

| # | 症状 | 修复 |
|---|------|------|
| 1 | 部署后 `curl /actuator/health` 返回 404 | 漏加 `spring-boot-starter-actuator` 依赖；或 yml 没 expose health |
| 2 | 部署后日志文件一直涨，磁盘爆 | 漏 `logback-spring.xml`；Spring Boot 默认不切日志 |
| 3 | 部署后启动报"Access denied for user 'demo'@'xxx'" | 99% 是环境变量没传；`systemctl show demo` 看 Environment |
| 4 | 部署后接口时间比实际少 8 小时 | 时区没设：启动参数加 `-Duser.timezone=Asia/Shanghai` |
| 5 | 部署后中文乱码 | 字符集没设：启动参数加 `-Dfile.encoding=UTF-8` + yml 配 utf8mb4 |
| 6 | 部署后 `mvn package` 找不到主类 | pom.xml 漏 `spring-boot-maven-plugin` |
| 7 | 部署后 OOM | 容器没限内存；建议 `-Xmx512m` 起 + k8s 配 resources.limits |
| 8 | Docker 镜像 800MB+ | 没用多阶段构建；运行镜像用 jre 不用 jdk |
| 9 | Docker 容器启动后立即退出 | 99% 是 prod profile 没设 DB 密码，注入失败；`docker logs` 看 |
| 10 | 部署后第一次访问慢（>5s） | MyBatis-Plus 启动时执行了 `schema.sql`；prod 设 `spring.sql.init.mode: never` |

---

## 🔗 与其他子 skill 的衔接

| 完成后下一步 | 调谁 |
|------------|------|
| 部署后发现 bug | `springboot3-debug` |
| 部署后想加新模块 | `springboot3-crud-gen` |
| 部署前要补全局异常等骨架 | `springboot3-quickstart` |

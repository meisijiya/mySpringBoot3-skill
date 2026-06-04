---
name: springboot3-security-jwt
description: Use when a vibecoding user needs to add login/authentication/JWT to a Spring Boot 3.5+ Java 21 project, especially for 毕设/课设/小型后台管理. Triggers on 登录/注册/JWT/Token/鉴权/认证/权限/RBAC/Spring Security/BCrypt. Companion skill to springboot3-crud-gen (which delegates here for auth needs, MUST NOT #11). Do NOT use for OAuth2 third-party login (WeChat/Google/GitHub), complex enterprise IAM, or non-Spring-Boot projects. Works with MyBatis-Plus/MyBatis/MyBatis-Flex persistence.
---

# Spring Boot 3.5+ Java 21 安全鉴权（Spring Security 6 + JJWT 0.12+）

> 🔑 **本 Skill 是 springboot3-skill 包的"鉴权外挂"**——当 crud-gen MUST NOT #11 触发时（用户问"加登录"），由本 Skill 接手。
> 目标读者：Java 初级 / 在校生做毕设 / 课设需要"能登录的系统"。

---

## Overview

基于 **Spring Security 6 + JJWT 0.12+** 实现**自签发 JWT 鉴权**。无需 OAuth2 server，毕设级别即可跑通。

**3 大核心原则**：

1. **零 OAuth2 概念**（毕设不需要三方登录）
2. **JJWT 0.12+ 链式 API**（比 Nimbus 简单 50%）
3. **Refresh Token 轮换**（Access 1h + Refresh 7d，每次刷新重发）

> ⚠️ **本 Skill 不覆盖**：OAuth2 三方登录（微信/GitHub）、企业级 IAM（Keycloak/Auth0）、微服务网关统一鉴权、审计日志/合规系统。

---

## When to Use / When NOT to Use

### ✅ When to Use

- 用户在 `springboot3-crud-gen` 第 1 步澄清后说"需要登录/鉴权"
- 毕设/课设要"加个用户登录"
- 后台管理系统要"区分管理员/普通用户"（RBAC）
- 已有 Spring Boot 3.5+ Java 21 项目，**想加 JWT 登录**（独立使用本 Skill 也 OK）

### ❌ When NOT to Use

- **OAuth2 三方登录**（微信扫码登录）→ 用 `spring-security-oauth2-client`
- **企业级 SSO** → 用 Keycloak/Auth0
- **微服务统一鉴权** → 用 Spring Cloud Gateway + 本 Skill 不够
- **Spring Boot 2.x / Java 17** → 语法/包不兼容
- **只想"快速能登录"** → 用 Sa-Token（10 行代码搞定）
- **不需要登录** → 调 `springboot3-crud-gen` 即可

---

## 🚦 Workflow（7 步）

> ⚠️ **必做顺序**：先确认项目骨架 → 选鉴权方案 → 加依赖 → 写 4 段配置 → 写 4 个核心类 → 加 RBAC → 写测试。

### 步骤 1：项目骨架自检

| 自检项 | 要求 | 不通过怎么办 |
|--------|------|------------|
| Spring Boot 3.5+ & Java 21 | ✅ | 升级 |
| 已有 `pom.xml` + 启动类 | ✅ | 调 `springboot3-quickstart` |
| 已有 `GlobalExceptionAdvice` | ✅ | 同上 |
| 已有数据库（MySQL/H2） | ✅ | 配置 `application.yml` |
| 已有 `spring.threads.virtual.enabled=true` | ✅ | 加 yml 配置 |

### 步骤 2：选鉴权方案

| 方案 | 适用 | 本 Skill 是否支持 |
|------|------|----------------|
| **JWT（自签发）** | 毕设 90% 场景 | ✅ 必含 |
| **Session** | 企业内网 | ❌ 本 Skill 跳过 |
| **OAuth2** | 三方登录 | ❌ 本 Skill 跳过 |
| **Sa-Token** | 想要"10 行搞定" | ❌ 推荐独立 skill |

**默认走 JWT 路线**。

### 步骤 3：加依赖

```xml
<!-- pom.xml 加这 4 段 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- JJWT 0.12+（三模块都要） -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

### 步骤 4：写 4 段配置

**`application.yml`** 新增：
```yaml
jwt:
  secret: "${JWT_SECRET:请改成32位以上随机字符串，至少256位二进制}"  # ⚠️ 必改！
  access-token-ttl: 3600000     # 1 小时
  refresh-token-ttl: 604800000  # 7 天
```

**`SecurityConfig.java`**（核心配置，~50 行）

**`JwtUtil.java`**（token 工具类，~80 行）

**`JwtAuthenticationFilter.java`**（过滤器，~40 行）

> 📌 完整代码见下方 **Quick Reference**。

### 步骤 5：写 4 个核心类

| 类 | 职责 | 必含方法 |
|----|------|---------|
| **`SecurityConfig`** | SecurityFilterChain + PasswordEncoder + AuthenticationProvider | `filterChain()` / `passwordEncoder()` / `authenticationProvider()` |
| **`JwtUtil`** | 签发/解析/验证 JWT | `generateAccessToken()` / `generateRefreshToken()` / `extractUsername()` / `isTokenValid()` |
| **`JwtAuthenticationFilter`** | 解析请求头 Token → 设置 SecurityContext | `doFilterInternal()` |
| **`UserDetailsServiceImpl`** | 从 DB 加载用户（含角色/权限） | `loadUserByUsername()` |

外加：
- `AuthController`（4 个接口：login/register/refresh/logout）
- `AuthService`（业务逻辑：密码校验、Token 签发、Refresh 轮换）
- `User` 实体（实现 `UserDetails` 接口）

### 步骤 6：加 RBAC（可选，毕设强烈推荐）

3 张表：
```sql
sys_user (id, username, password, ...)
sys_role (id, name, code)              -- ROLE_ADMIN / ROLE_USER
sys_permission (id, code, name)       -- user:list / order:create ...
sys_user_role (user_id, role_id)      -- 多对多
sys_role_permission (role_id, perm_id) -- 多对多
```

使用 `@PreAuthorize("hasAuthority('user:list')")` 在 Controller 方法上做权限控制。

### 步骤 7：写测试

```java
@WebMvcTest(AuthController.class)
@Import(SecurityConfig.class)
class AuthControllerTest {
    @Test
    @WithMockUser(username = "admin", roles = "ADMIN")
    void shouldAllowAdminToAccessProtectedEndpoint() throws Exception {
        // ...
    }
}
```

---

## MUST DO

| # | 规则 | 对应避坑 |
|---|------|---------|
| 1 | **密码用 BCrypt 加密**（不能 MD5/SHA1） | 避坑 1-2 |
| 2 | **Access Token TTL ≤ 30 分钟**（默认 1h），**Refresh ≤ 7 天** | 避坑 3 |
| 3 | **关闭 CSRF**（JWT 无状态）`.csrf(AbstractHttpConfigurer::disable)` | 避坑 5 |
| 4 | **配 CORS**（前后端分离必须）`.cors(Customizer.withDefaults())` | 避坑 6 |
| 5 | **无状态 Session**`.sessionCreationPolicy(STATELESS)` | 防 session 冲突 |
| 6 | **@EnableMethodSecurity** 必须加（否则 @PreAuthorize 不生效） | 避坑 8 |
| 7 | **过滤器顺序**：`.addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)` | 避坑 9 |
| 8 | **Refresh Token 轮换**（每次 refresh 签发新 token，旧 token 作废） | 避坑 10 |
| 9 | **JWT secret 用环境变量**（不能写死）`${JWT_SECRET:dev-secret}` | 防 secret 泄露 |
| 10 | **返回 401/403 区分**（401=未认证，403=未授权） | 避坑 7 |

---

## MUST NOT DO

| # | 禁止行为 | 为什么 |
|---|---------|--------|
| 1 | ❌ **密码存明文** | 数据库泄露 = 全员密码泄露 |
| 2 | ❌ **用 MD5/SHA1 加密密码** | 彩虹表秒破 |
| 3 | ❌ **Token 放 localStorage** | XSS 一键偷走 |
| 4 | ❌ **Token 永久有效** | 一旦泄露永远有效 |
| 5 | ❌ **Refresh Token 不轮换** | 泄露后无限滥用 |
| 6 | ❌ **写死 JWT secret 在 yml** | 项目上传 Git = secret 泄露 |
| 7 | ❌ **401/403 返回混淆** | 前端无法判断是"该登录"还是"该升级权限" |
| 8 | ❌ **过滤器加错位置** | `addFilterAfter` / `addFilterBefore` 位置错 = 过滤器不执行 |
| 9 | ❌ **没加 @EnableMethodSecurity 就用 @PreAuthorize** | 注解静默失效 |
| 10 | ❌ **用 Spring Security 自定义 UserDetails 却忘实现 `isAccountNonLocked()`** | 默认返回 false = 所有用户都被锁 |

---

## Quick Reference（核心代码）

### 1️⃣ SecurityConfig.java

```java
package com.example.demo.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationProvider;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity   // ⚠️ 必须加，否则 @PreAuthorize 失效
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http,
                                           JwtAuthenticationFilter jwtFilter) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)   // JWT 无状态，关闭 CSRF
            .cors(Customizer.withDefaults())          // 前后端分离必须
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(
                    "/api/auth/login",
                    "/api/auth/register",
                    "/api/auth/refresh"
                ).permitAll()
                .anyRequest().authenticated()        // 其他接口必须登录
            )
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();   // strength 默认 10 已够用
    }

    @Bean
    public AuthenticationProvider authenticationProvider(
            UserDetailsService userDetailsService,
            PasswordEncoder passwordEncoder) {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder);
        return provider;
    }
}
```

### 2️⃣ JwtUtil.java

```java
package com.example.demo.security;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.Date;
import java.util.Map;

@Component
public class JwtUtil {

    @Value("${jwt.secret}")
    private String secretKey;

    @Value("${jwt.access-token-ttl}")
    private long accessTokenTtl;

    @Value("${jwt.refresh-token-ttl}")
    private long refreshTokenTtl;

    public String generateAccessToken(String username, Map<String, Object> claims) {
        return buildToken(username, claims, accessTokenTtl);
    }

    public String generateRefreshToken(String username) {
        return buildToken(username, Map.of("type", "refresh"), refreshTokenTtl);
    }

    private String buildToken(String subject, Map<String, Object> claims, long ttl) {
        SecretKey key = Keys.hmacShaKeyFor(secretKey.getBytes(StandardCharsets.UTF_8));
        return Jwts.builder()
            .subject(subject)
            .claims(claims)
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + ttl))
            .signWith(key)
            .compact();
    }

    public String extractUsername(String token) {
        return extractAllClaims(token).getSubject();
    }

    public boolean isTokenValid(String token, UserDetails userDetails) {
        String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }

    public boolean isTokenExpired(String token) {
        return extractAllClaims(token).getExpiration().before(new Date());
    }

    private Claims extractAllClaims(String token) {
        SecretKey key = Keys.hmacShaKeyFor(secretKey.getBytes(StandardCharsets.UTF_8));
        return Jwts.parser()
            .verifyWith(key)
            .build()
            .parseSignedClaims(token)
            .getPayload();
    }
}
```

### 3️⃣ JwtAuthenticationFilter.java

```java
package com.example.demo.security;

import io.micrometer.common.lang.NonNull;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtUtil jwtUtil;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(@NonNull HttpServletRequest request,
                                    @NonNull HttpServletResponse response,
                                    @NonNull FilterChain filterChain) throws ServletException, IOException {
        String authHeader = request.getHeader("Authorization");
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        String token = authHeader.substring(7);
        String username = jwtUtil.extractUsername(token);

        if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);
            if (jwtUtil.isTokenValid(token, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                    new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

### 4️⃣ UserDetailsServiceImpl.java

```java
package com.example.demo.security;

import com.example.demo.user.User;
import com.example.demo.user.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class UserDetailsServiceImpl implements UserDetailsService {

    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("用户不存在: " + username));
    }
}
```

### 5️⃣ AuthController.java

```java
package com.example.demo.auth;

import com.example.demo.common.api.Result;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService authService;

    @PostMapping("/register")
    public Result<String> register(@Valid @RequestBody RegisterRequest req) {
        authService.register(req);
        return Result.ok("注册成功");
    }

    @PostMapping("/login")
    public Result<AuthResponse> login(@Valid @RequestBody LoginRequest req) {
        return Result.ok(authService.authenticate(req));
    }

    @PostMapping("/refresh")
    public Result<AuthResponse> refresh(@RequestBody RefreshRequest req) {
        return Result.ok(authService.refresh(req.refreshToken()));
    }

    @PostMapping("/logout")
    public Result<String> logout(@RequestBody RefreshRequest req) {
        authService.logout(req.refreshToken());
        return Result.ok("已退出");
    }
}
```

---

## 🚫 10 大避坑速查

| # | 坑 | 错误 | 正确 |
|---|----|------|------|
| 1 | 密码明文 | DB 存 `password: 123456` | BCrypt 加密：`new BCryptPasswordEncoder().encode(raw)` |
| 2 | MD5/SHA1 加密 | `md5(password.getBytes())` | BCrypt（自带随机盐） |
| 3 | Token 有效期太长 | 7 天甚至永久 | Access ≤ 1h + Refresh 7d 轮换 |
| 4 | Token 放 localStorage | 前端 `localStorage.setItem('token', t)` | Authorization Header（前端不持久化） |
| 5 | 没关 CSRF | 用 JWT 还开着 CSRF | `.csrf(AbstractHttpConfigurer::disable)` |
| 6 | 没配 CORS | 前端报"No 'Access-Control-Allow-Origin'" | `.cors(Customizer.withDefaults())` + Controller `@CrossOrigin` |
| 7 | 401 vs 403 混淆 | Token 过期返回 403 | **401**=未认证（没登录/Token 过期），**403**=未授权（没权限） |
| 8 | 没加 @EnableMethodSecurity | `@PreAuthorize` 注解不生效 | `@EnableWebSecurity` + `@EnableMethodSecurity` 都加 |
| 9 | 过滤器位置错 | `.addFilter(jwtFilter)` 顺序随机 | `addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)` |
| 10 | Refresh Token 不轮换 | 旧 token 永久有效 | 每次 refresh **重发**新 Refresh，旧 token 入黑名单 |

---

## ❓ 常见错误速查

### Q1：登录后调其他接口返回 403？

- ✅ 检查请求头：`Authorization: Bearer <token>`（注意 Bearer 后有空格）
- ✅ 检查 `@EnableMethodSecurity` 是否加
- ✅ 检查过滤器位置：必须是 `addFilterBefore`

### Q2：Token 过期返回什么状态码？

- ✅ 后端返回 **401 Unauthorized**（不是 403）
- ✅ 响应体：`{"code": 401, "msg": "Token 过期，请重新登录"}`
- ✅ 前端收到 401 → 自动跳登录页

### Q3：注册后立即登录报"用户不存在"？

- ✅ 检查 `UserRepository.findByUsername()` 是否走对表
- ✅ 检查事务提交：register 完必须 `flush()` 或方法加 `@Transactional`

### Q4：CORS 报错"No 'Access-Control-Allow-Origin'"？

- ✅ SecurityConfig 配 `.cors(Customizer.withDefaults())`
- ✅ 同时加 `@CrossOrigin` 在 Controller 上 OR 写 `CorsConfigurationSource` Bean
- ✅ 允许的 origin 写具体域名（不要 `*` + 允许凭证）

### Q5：过滤器不执行？

- ✅ 检查是否 `@Component`（Filter 必须被 Spring 管理）
- ✅ 检查 `addFilterBefore` 的位置对不对
- ✅ 加日志确认 `doFilterInternal` 是否被调用

### Q6：Refresh Token 用旧 token 还能 refresh？

- ✅ 每次 refresh **必须**签发新的 Refresh Token
- ✅ 旧 Refresh Token 加入黑名单（DB / Redis）
- ✅ Access Token 黑名单可选（看业务需求）

---

## 🔄 与 springboot3-crud-gen 的衔接

`crud-gen` 触发鉴权需求的标准流程：

```text
👤 用户："我要做个学生管理系统，要有登录，不同角色看到不同菜单"
🚦 crud-gen 第 1 步：用户要"登录" → 触发 MUST NOT #11
📞 crud-gen 告诉用户：
   "本 Skill 不覆盖鉴权（参见 MUST NOT #11）。
    请调 springboot3-security-jwt 独立 Skill 加登录。
    加完登录后再回来，我帮你加学生管理模块（用 RBAC 权限控制）。"
```

**衔接要点**：
- crud-gen 调本 Skill 前，项目**必须先有** `spring-boot-starter-security` 依赖 + `SecurityConfig`
- 本 Skill 完成后，crud-gen 生成的 Controller 方法**可以加** `@PreAuthorize("hasAuthority('user:list')")` 做权限控制

---

## 🚀 快速启动（15 分钟跑通）

```bash
# 1. 在已有 Spring Boot 3.5+ Java 21 项目里加 4 个依赖
# 2. 复制本 Skill Quick Reference 里的 5 个核心类到 src/main/java
# 3. application.yml 加 jwt 配置
# 4. 建 1 张 sys_user 表（id/username/password）
# 5. 启动项目 → Postman 测试：
#    POST /api/auth/register → 注册
#    POST /api/auth/login    → 拿 token
#    GET  /api/users         → 带 Authorization: Bearer <token> 才能访问
```

---

> **资料来源**：
> - [Spring Security 6 官方文档](https://docs.spring.io/spring-security/reference/)
> - [JJWT 0.12+ GitHub](https://github.com/jwtk/jjwt)
> - [jwt.io 概念入门](https://jwt.io/introduction)
> - 实战参考：[mall-swarm Sa-Token](https://github.com/macrozheng/mall-swarm) / [SpringBlade 多 Granter 认证](https://github.com/chillzhuang/SpringBlade)

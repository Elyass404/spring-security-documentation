# Spring Security: Comprehensive Documentation

This repository serves as a detailed reference guide for the core concepts, internal architecture, and practical implementation of Spring Security within a Spring Boot application. It focuses on the fundamental Request Flow, **Basic Authentication**, and **Authorization** strategies.

## Table of Contents

| Section | Description |
| :--- | :--- |
| **1. Core Concepts** | Detailed breakdown of Authentication vs. Authorization and the Filter Chain architecture. |
| **2. Authentication Architecture** | Deep dive into how `AuthenticationManager`, `AuthenticationProvider`, and `UserDetailsService` collaborate. |
| **3. Basic Authentication** | Step-by-step implementation for HTTP Basic Auth and internal filter mechanics. |
| **4. Authorization Strategies** | Securing specific URLs (`SecurityFilterChain`) and individual methods (`@PreAuthorize`). |
| **5. Security Hardening** | Understanding CSRF protection and essential HTTP security headers. |
| **6. Error Handling** | Customizing API responses for 401 (Unauthorized) and 403 (Forbidden) errors. |

---

## 1. Core Concepts & Architecture

Spring Security operates primarily as a **chain of filters** integrated into the Servlet container. Unlike standard logic that runs inside your controllers, Spring Security intercepts every incoming request *before* it reaches your application logic.

### A. The Two Pillars of Security

To understand any security framework, you must distinguish between these two fundamental concepts:

| Term | Definition | Key Question |
| :--- | :--- | :--- |
| **Authentication** | The process of verifying the identity of the user (for example, logging in). | *Are you who you say you are?* |
| **Authorization** | The process of verifying whether an authenticated user has the necessary permissions to perform an action. | *Are you allowed to do this?* |

### B. The Filter Chain Engine

The security logic is composed of many small, specialized filters rather than a single monolithic block.

#### 1. `FilterChainProxy` (The Dispatcher)

- Entry point for Spring Security.
- Acts as a traffic controller by examining the request URL and selecting the appropriate security filter chain.
- Enables different security rules for different application areas (for example, `/api/**` vs `/admin/**`).

#### 2. `SecurityContextPersistenceFilter` (The Memory)

- Executes early in the filter chain.
- Checks whether the user is already authenticated (typically via the HTTP session).
- Loads existing authentication data into the `SecurityContext` if present.

#### 3. `SecurityContext` (The Storage)

- Thread-local storage for security information during a single request.
- Holds the **`Authentication`** object, which contains:
  - **Principal**: The user identity (username or custom user object).
  - **Credentials**: The password (usually cleared after authentication).
  - **Authorities**: Roles or permissions granted to the user.

---

## 2. The Authentication Architecture

Spring Security is agnostic about how and where users are stored (database, LDAP, in-memory). It uses a **delegation model** to separate authentication responsibilities.

### The Component Flow

#### 1. `AuthenticationManager` (The Orchestrator)

- Top-level interface responsible for authentication.
- Delegates authentication requests to a `ProviderManager`, which manages multiple providers.

#### 2. `AuthenticationProvider` (The Executor)

- Performs the actual authentication logic.
- Common implementation: `DaoAuthenticationProvider` for database-backed authentication.
- Validates credentials by comparing submitted data with stored user details.

#### 3. `UserDetailsService` (The Bridge)

- Core interface that connects Spring Security to your persistence layer.
- Responsibilities:
  - Accept a username.
  - Query the repository.
  - Return a fully populated `UserDetails` object.
- Required method:
  ```java
  UserDetails loadUserByUsername(String username);
  ```

#### 4. `PasswordEncoder` (The Security Lock)

- Handles password hashing and verification.
- Plain-text password storage is strictly prohibited.
- Recommended implementation:
  ```java
  BCryptPasswordEncoder
  ```

---

## 3. Implementation: HTTP Basic Authentication

HTTP Basic Authentication is a stateless protocol commonly used for simple REST APIs or machine-to-machine communication.

### The Mechanism

1. **Encoding**  
   The client concatenates the username and password using a colon (`username:password`) and Base64-encodes the result.

2. **Transmission**  
   The encoded value is sent in the HTTP header:
   ```http
   Authorization: Basic <Base64String>
   ```

3. **Processing**  
   `BasicAuthenticationFilter` intercepts the request, decodes the header, and forwards credentials to the `AuthenticationManager`.

### Configuration Example

```java
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // 1. Authorization rules
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            
            // 2. Authentication method
            .httpBasic(basic -> basic.init());

        // For stateless APIs, CSRF protection is commonly disabled
        // http.csrf(csrf -> csrf.disable());

        return http.build();
    }
}
```

---

## 4. Authorization Strategies

After successful authentication, Spring Security determines whether the user may access the requested resource.

### A. URL-Based Authorization

Configured globally within the `SecurityFilterChain`. Rules are evaluated from top to bottom.

```java
.authorizeHttpRequests(auth -> auth
    // Most specific rules first
    .requestMatchers("/admin/**").hasRole("ADMIN")
    .requestMatchers("/public/**").permitAll()
    
    // Catch-all rule
    .anyRequest().authenticated()
)
```

#### Common Authorization Methods

| Method | Description |
| :--- | :--- |
| `hasRole("ADMIN")` | Checks for `ROLE_ADMIN` authority (prefix added automatically). |
| `hasAuthority("READ_PRIVILEGE")` | Checks for an exact permission string. |
| `permitAll()` | Allows access without authentication. |
| `denyAll()` | Denies access regardless of user identity. |

### B. Method-Level Security

Provides fine-grained control at the method level (service or controller).  
Enable it by adding `@EnableMethodSecurity` to your configuration.

#### `@PreAuthorize` Example

```java
// Only an ADMIN can delete, or the user can delete their own account
@PreAuthorize("hasRole('ADMIN') or #userId == principal.id")
public void deleteUser(@PathVariable Long userId) {
    userService.delete(userId);
}
```

---

## 5. Security Hardening

Effective security extends beyond authentication and authorization.

### A. CSRF (Cross-Site Request Forgery)

- **Attack**: A logged-in user is tricked into submitting an unwanted state-changing request.
- **Defense**: Spring Security requires a unique CSRF token for POST, PUT, and DELETE requests.
- **When to Disable**:
  - Safe to disable for stateless APIs using tokens or Basic Authentication.
  ```java
  http.csrf(csrf -> csrf.disable());
  ```

### B. Security Headers

Spring Security automatically adds headers to protect against browser-based attacks:

- **X-Frame-Options**: Prevents clickjacking.
- **X-Content-Type-Options**: Prevents MIME sniffing.
- **Content-Security-Policy (CSP)**: Restricts sources for scripts, styles, and images to mitigate XSS.

---

## 6. Custom Error Handling (API Focus)

For REST APIs, redirecting to HTML login pages is inappropriate. APIs must return structured JSON responses with correct HTTP status codes.

### Core Handlers

#### `AuthenticationEntryPoint` (401 Unauthorized)

- Triggered when an unauthenticated user accesses a protected endpoint.
- Returns HTTP 401.

#### `AccessDeniedHandler` (403 Forbidden)

- Triggered when an authenticated user lacks sufficient permissions.
- Returns HTTP 403.

### Configuration Example

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        // Authentication and authorization configuration

        .exceptionHandling(ex -> ex
            .authenticationEntryPoint(new CustomAuthenticationEntryPoint())
            .accessDeniedHandler(new CustomAccessDeniedHandler())
        );

    return http.build();
}
```

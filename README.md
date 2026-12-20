# EXP 05 – Setting Up Spring Security in a Spring Boot Project

## AIM:
To write a program for setting up Spring Security in a Spring Boot project to secure endpoints with basic authentication and role-based access control.

## ALGORITHM:
1. Create a new Spring Boot project using Spring Initializr.
2. Add the dependencies: Spring Web and Spring Security.
3. Create the main application class using the `@SpringBootApplication` annotation.
4. Create a configuration class named `SecurityConfig` using the `@Configuration` and `@EnableWebSecurity` annotations.
5. Define a `SecurityFilterChain` bean to configure HTTP security.
6. Allow public access to the `/public` endpoint using `permitAll()`.
7. Require authentication for all other endpoints using `authenticated()`.
8. Enable HTTP Basic Authentication using `httpBasic()`.
9. Create an in-memory user using `InMemoryUserDetailsManager`.
10. Define the username, password, and role for the user.
11. Create a REST Controller with public and private endpoints.
12. Run the Spring Boot application.
13. Test the endpoints using a browser or Postman with valid credentials.
14. Verify that public endpoints are accessible without authentication and private endpoints require authentication.

## PROGRAM CODE:

### Project Structure

```text
spring-security-demo/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── DemoApplication.java
│       │       ├── SecurityConfig.java
│       │       └── HelloController.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

### 1. pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>spring-security-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.2</version>
        <relativePath/>
    </parent>

    <dependencies>

        <!-- Spring Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Security -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

### 2. SecurityConfig.java (Security Configuration Class)

```java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http)
            throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .anyRequest().authenticated()
            )
            .httpBasic();

        return http.build();
    }

    @Bean
    public InMemoryUserDetailsManager userDetailsService() {

        UserDetails user = User.withDefaultPasswordEncoder()
            .username("user")
            .password("password")
            .roles("USER")
            .build();

        return new InMemoryUserDetailsManager(user);
    }
}
```

### 3. HelloController.java (REST Controller)

```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/public")
    public String publicEndpoint() {
        return "This is a public endpoint.";
    }

    @GetMapping("/private")
    public String privateEndpoint() {
        return "This is a secured endpoint. You are authenticated!";
    }
}
```

### 4. DemoApplication.java (Main Class)

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

### 5. application.properties

```properties
server.port=8080
```

## OUTPUT:

### 1. Public Endpoint (Without Authentication)

**URL:** `http://localhost:8080/public`

**Response:**

```text
This is a public endpoint.
```

**HTTP Status:** 200 OK

### 2. Private Endpoint (Without Authentication)

**URL:** `http://localhost:8080/private`

**Response:**

```text
401 Unauthorized
```

### 3. Private Endpoint (With Authentication)

**URL:** `http://localhost:8080/private`

**Username:** `user`

**Password:** `password`

**Response:**

```text
This is a secured endpoint. You are authenticated!
```

**HTTP Status:** 200 OK

## RESULT:

Thus, Spring Security was successfully configured in the Spring Boot application using HTTP Basic Authentication and in-memory user authentication. The public endpoint was accessible without authentication, while the private endpoint was secured and accessible only with valid login credentials.

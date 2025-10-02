To fix the CORS issue in your Spring Boot backend, you can configure CORS globally or for specific controllers.

1. Global CORS Configuration:

Create a configuration class like this:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/**")
                    .allowedOrigins("http://localhost:9009")
                    .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                    .allowedHeaders("*")
                    .allowCredentials(true);
            }
        };
    }
}
```

2. Controller-level CORS Configuration:

Add @CrossOrigin annotation to your controller class or methods:

```java
import org.springframework.web.bind.annotation.CrossOrigin;

@CrossOrigin(origins = "http://localhost:9009")
@RestController
public class TrainerController {
    // controller methods
}
```

After adding the CORS configuration, restart your Spring Boot backend server.

This will allow your Angular frontend running on http://localhost:9009 to make API requests to the backend without CORS errors.

Let me know if you want me to help you create or update the Spring Boot configuration files.

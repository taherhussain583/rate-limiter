Spring Boot API Rate Limiter (Token Bucket)
==========================================

A production-style rate limiting middleware for Spring Boot APIs using the
Token Bucket algorithm. Applies limits per client (API key header with IP
fallback) and returns standard HTTP 429 responses.

Features
--------
- Token Bucket rate limiting (burst-friendly)
- Spring OncePerRequestFilter middleware
- Per-client buckets using X-API-KEY (fallback: client IP)
- Configurable limits via application.yml
- Proper HTTP 429 + Retry-After
- Automated tests using MockMvc

How It Works (Token Bucket)
---------------------------
- Each client has a bucket of tokens with a maximum capacity
- Each request consumes one token
- Tokens are refilled over time at a fixed rate
- If no token is available, the request is rejected with HTTP 429

Why Token Bucket?
-----------------
- Allows short bursts (better UX than fixed window limits)
- Controls average request rate
- Commonly used in API gateways and production systems

Configuration
-------------
Edit src/main/resources/application.yml:

    rate-limit:
      enabled: true
      capacity: 10
      refill-tokens: 10
      refill-interval-ms: 1000
      key-header: X-API-KEY
      paths:
        include: "/api/**"
        exclude: "/health,/actuator/**"

Run the Application
-------------------
From the project root:

    ./mvnw spring-boot:run

Run Tests
---------
From the project root:

    ./mvnw test

Try It Manually
---------------
Send requests using curl:

    curl -H "X-API-KEY: taher" http://localhost:8080/api/ping

After exceeding the limit, the API returns:
- HTTP 429 Too Many Requests
- Retry-After header
- JSON error response

Scaling Notes
-------------
- Current implementation uses in-memory buckets (single-instance safe)
- For multi-instance deployments, store bucket state in Redis
- Can also be integrated behind API gateways like Nginx or Envoy

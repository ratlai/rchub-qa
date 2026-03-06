---
name: performance-testing
description: "Artillery load testing and performance testing - HTTP, WebSocket, scenarios, phases, custom JS functions, assertions, and CI/CD integration"
metadata:
  languages: "javascript"
  versions: "2.0.30"
  revision: 1
  updated-on: "2026-03-06"
  source: community
  tags: "artillery,testing,performance,load,stress,http,websocket,api,ci-cd"
---

# Artillery Performance & Load Testing Guidelines

## Installation

```bash
npm install -g artillery
# Or use npx:
npx artillery --version
```

## Quick Start

```bash
# Quick HTTP test (no config file needed)
artillery quick --count 50 --num 10 http://localhost:3000/api/health
# 50 virtual users, each sends 10 requests
```

```yaml
# load-test.yml
config:
  target: "http://localhost:3000"
  phases:
    - duration: 60
      arrivalRate: 10

scenarios:
  - flow:
      - get:
          url: "/api/health"
```

```bash
artillery run load-test.yml
```

## Test Script Structure

```yaml
config:
  target: "http://localhost:3000"       # base URL
  phases:                                # load profile
    - duration: 30                       # seconds
      arrivalRate: 5                     # new users per second
  defaults:
    headers:
      Content-Type: "application/json"
  plugins:
    expect: {}                           # assertion plugin

scenarios:
  - name: "Browse and purchase"
    flow:
      - get:
          url: "/api/products"
      - post:
          url: "/api/cart"
          json:
            productId: "abc123"
```

## Phases (Load Profiles)

```yaml
config:
  phases:
    # Warm up
    - name: "Warm up"
      duration: 30
      arrivalRate: 5

    # Ramp up
    - name: "Ramp up"
      duration: 60
      arrivalRate: 5
      rampTo: 50

    # Sustained load
    - name: "Sustained"
      duration: 120
      arrivalRate: 50

    # Spike test
    - name: "Spike"
      duration: 10
      arrivalRate: 200

    # Fixed number of users
    - name: "Fixed"
      duration: 60
      arrivalCount: 100                  # exactly 100 users over 60s

    # Max virtual users cap
    - name: "Capped"
      duration: 60
      arrivalRate: 100
      maxVusers: 50                      # never exceed 50 concurrent
```

## HTTP Requests

```yaml
scenarios:
  - flow:
      # GET
      - get:
          url: "/api/users"

      # GET with query string
      - get:
          url: "/api/users?page=1&limit=10"

      # POST with JSON body
      - post:
          url: "/api/users"
          json:
            name: "Alice"
            email: "alice@test.com"

      # POST with form data
      - post:
          url: "/api/upload"
          form:
            field1: "value1"
            field2: "value2"

      # PUT
      - put:
          url: "/api/users/{{ userId }}"
          json:
            name: "Updated Name"

      # DELETE
      - delete:
          url: "/api/users/{{ userId }}"

      # PATCH
      - patch:
          url: "/api/users/{{ userId }}"
          json:
            status: "active"
```

## Headers, Auth, Cookies

```yaml
config:
  defaults:
    headers:
      Content-Type: "application/json"
      Accept: "application/json"

scenarios:
  - flow:
      # Per-request headers
      - get:
          url: "/api/admin"
          headers:
            Authorization: "Bearer {{ token }}"

      # Basic auth
      - get:
          url: "/api/protected"
          auth:
            user: "admin"
            pass: "secret"

      # Cookies (auto-managed per virtual user session)
      - post:
          url: "/api/login"
          json:
            email: "user@test.com"
            password: "password"
      # Subsequent requests carry session cookies automatically
      - get:
          url: "/api/dashboard"
```

## Capturing Responses

```yaml
scenarios:
  - flow:
      # Capture from JSON response
      - post:
          url: "/api/login"
          json:
            email: "user@test.com"
            password: "password"
          capture:
            - json: "$.token"
              as: "authToken"
            - json: "$.user.id"
              as: "userId"

      # Use captured values
      - get:
          url: "/api/users/{{ userId }}"
          headers:
            Authorization: "Bearer {{ authToken }}"

      # Capture from headers
      - post:
          url: "/api/resource"
          capture:
            - header: "location"
              as: "resourceUrl"

      # Capture with regex
      - get:
          url: "/page"
          capture:
            - regexp: "csrf-token\" content=\"(.+?)\""
              as: "csrfToken"
              group: 1
```

## Assertions (expect plugin)

```yaml
config:
  plugins:
    expect: {}

scenarios:
  - flow:
      - get:
          url: "/api/users"
          expect:
            - statusCode: 200
            - contentType: json
            - hasProperty: "length"
            - headerEquals:
                - "cache-control"
                - "no-cache"

      - post:
          url: "/api/users"
          json:
            name: "Alice"
          expect:
            - statusCode: 201
            - hasProperty: "id"
            - equals:
                - "name"
                - "Alice"

      - get:
          url: "/api/missing"
          expect:
            - statusCode: 404

      # Response time assertion
      - get:
          url: "/api/health"
          expect:
            - statusCode: 200
            # (use ensure plugin for latency thresholds — see below)
```

## Ensure (Pass/Fail Thresholds)

```yaml
config:
  ensure:
    thresholds:
      - http.response_time.p99: 500      # p99 < 500ms
      - http.response_time.p95: 300      # p95 < 300ms
      - http.response_time.median: 100   # median < 100ms
    conditions:
      - expression: "http.codes.200 / (http.codes.200 + http.codes.500) > 0.99"
        strict: true                     # fail test if not met
```

## Custom JavaScript Functions

```yaml
# load-test.yml
config:
  target: "http://localhost:3000"
  processor: "./helpers.js"              # custom JS file

scenarios:
  - flow:
      - function: "generateUser"
      - post:
          url: "/api/users"
          json:
            name: "{{ name }}"
            email: "{{ email }}"
      - function: "logResponse"
```

```javascript
// helpers.js
module.exports = {
  generateUser(requestParams, context, ee, next) {
    const id = Math.floor(Math.random() * 10000);
    context.vars.name = `User_${id}`;
    context.vars.email = `user${id}@test.com`;
    return next();
  },

  logResponse(requestParams, response, context, ee, next) {
    console.log(`Status: ${response.statusCode}, Body: ${response.body}`);
    return next();
  },

  // Before/after request hooks
  setAuth(requestParams, context, ee, next) {
    requestParams.headers = requestParams.headers || {};
    requestParams.headers.Authorization = `Bearer ${context.vars.token}`;
    return next();
  },
};
```

## Hooks (beforeRequest / afterResponse)

```yaml
scenarios:
  - flow:
      - get:
          url: "/api/data"
          beforeRequest: "setAuth"
          afterResponse: "checkResponse"
```

```javascript
// helpers.js
module.exports = {
  setAuth(requestParams, context, ee, next) {
    requestParams.headers.Authorization = `Bearer ${context.vars.token}`;
    return next();
  },

  checkResponse(requestParams, response, context, ee, next) {
    if (response.statusCode !== 200) {
      ee.emit('error', `Unexpected status: ${response.statusCode}`);
    }
    return next();
  },
};
```

## CSV / Payload Data

```csv
email,password
alice@test.com,pass1
bob@test.com,pass2
charlie@test.com,pass3
```

```yaml
config:
  payload:
    - path: "./users.csv"
      fields:
        - "email"
        - "password"
      order: random                      # random | sequence
      skipHeader: true

scenarios:
  - flow:
      - post:
          url: "/api/login"
          json:
            email: "{{ email }}"
            password: "{{ password }}"
```

## Environments

```yaml
config:
  target: "http://localhost:3000"
  environments:
    staging:
      target: "https://staging.example.com"
      phases:
        - duration: 60
          arrivalRate: 10
    production:
      target: "https://api.example.com"
      phases:
        - duration: 120
          arrivalRate: 50
```

```bash
artillery run --environment staging load-test.yml
artillery run --environment production load-test.yml
```

## Variables and Inline Data

```yaml
config:
  variables:
    apiVersion: "v2"

scenarios:
  - flow:
      - get:
          url: "/api/{{ apiVersion }}/users"

      # Random from list
      - post:
          url: "/api/products"
          json:
            category: "{{ $randomString() }}"

  # Weighted scenarios
  - name: "Browse"
    weight: 70                           # 70% of virtual users
    flow:
      - get:
          url: "/api/products"
  - name: "Purchase"
    weight: 30                           # 30% of virtual users
    flow:
      - post:
          url: "/api/orders"
          json:
            productId: "abc123"
```

## WebSocket Testing

```yaml
config:
  target: "ws://localhost:3000"
  engines:
    ws: {}

scenarios:
  - engine: ws
    flow:
      - send: '{"type": "subscribe", "channel": "updates"}'
      - think: 1
      - send: '{"type": "message", "text": "hello"}'
      - think: 2
```

## Socket.io Testing

```yaml
config:
  target: "http://localhost:3000"
  engines:
    socketio: {}

scenarios:
  - engine: socketio
    flow:
      - emit:
          channel: "join"
          data: { "room": "general" }
      - think: 1
      - emit:
          channel: "message"
          data: { "text": "hello" }
      - think: 2
```

## Think Time and Flow Control

```yaml
scenarios:
  - flow:
      - get:
          url: "/api/products"
      - think: 2                         # pause 2 seconds (simulate user)

      # Loop
      - loop:
          - get:
              url: "/api/products/{{ $loopCount }}"
          - think: 1
        count: 5

      # Conditional (with processor function)
      - function: "checkCondition"
      - get:
          url: "/api/{{ nextPage }}"
          ifTrue: "hasNextPage"
```

## Reports

```bash
# JSON report
artillery run --output report.json load-test.yml

# HTML report from JSON
artillery report report.json --output report.html

# Key metrics in output:
# http.response_time (min, max, median, p95, p99)
# http.requests, http.codes.200, http.codes.500
# vusers.created, vusers.completed, vusers.failed
```

## Running Tests

```bash
artillery run load-test.yml                             # run test
artillery run --output report.json load-test.yml        # save report
artillery run --environment staging load-test.yml       # use environment
artillery run --target http://staging.example.com test.yml  # override target
artillery run --overrides '{"config":{"phases":[{"duration":10,"arrivalRate":1}]}}' test.yml
artillery run --count 10 --num 5 test.yml               # override VUs
artillery quick --count 20 --num 10 http://localhost:3000/api/health  # quick test
artillery report report.json                            # generate HTML report
```

## CI/CD Integration

```yaml
# GitHub Actions example
- name: Install Artillery
  run: npm install -g artillery

- name: Run load test
  run: artillery run --output report.json --ensure load-test.yml

- name: Generate report
  if: always()
  run: artillery report report.json --output report.html

- name: Upload report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: artillery-report
    path: report.html
```

Use `--ensure` flag or `config.ensure` thresholds to make the test exit with non-zero code on failure.

## Tips

- Use `phases` to model realistic traffic — warm up, ramp, sustain, then spike
- Use `weight` on scenarios to distribute virtual users across different user journeys
- Use `capture` to chain responses — login first, then use the token for authenticated endpoints
- Use `think` between requests to simulate real user pauses — without it, Artillery fires requests as fast as possible
- Use the `expect` plugin for per-request assertions (status codes, response shape)
- Use `config.ensure` thresholds for CI pass/fail gates on p95/p99 latency and error rates
- Use `processor` JS files for dynamic data generation, custom auth, or complex logic
- Use CSV payloads with `order: random` for realistic, varied test data
- Use `environments` to share one test script across dev/staging/production with different targets and load profiles
- Use `--output` + `artillery report` for shareable HTML reports in CI artifacts

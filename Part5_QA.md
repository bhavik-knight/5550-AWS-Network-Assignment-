# AWS Academy Serverless API Lab Assignment
 
## Student Information
 
| Field | Details |
|-------|---------|
| **Name** | Bhavik Kantilal Bhagat |
| **A Number** | A00494758 |
| **Course** | MCDA 5550 - Mobile Development - AWS Module |
| **Assignment** | Part5 - Question and Answer |

---
---

# Question 1: Serverless Architecture Flow

## Question
Explain the complete request flow when a user sends a request to the API endpoint you created.

Your explanation should include:
- How the request travels from the client to API Gateway
- How Lambda processes the request
- How the response returns to the client
- Which responsibilities are handled by AWS and which are handled by the developer

---

## Answer

### Client Request Initiation

When a user opens the API Invoke URL (e.g., `https://75ftagv0el.execute-api.us-east-1.amazonaws.com/dev/studentapi`) in a web browser, the client sends an HTTP GET request to the internet. This request contains the URL path, HTTP method, headers, and any query parameters. The request travels through the internet to AWS infrastructure, where API Gateway serves as the entry point for all incoming API calls.

### API Gateway Processing

API Gateway receives the incoming HTTP request and immediately performs several critical functions. First, it parses the request to extract the HTTP method (GET) and the resource path (/studentapi). API Gateway then validates the request against the API configuration to ensure the resource and method exist. It checks that the request matches the defined GET method on the /studentapi resource. Once validated, API Gateway transforms the HTTP request into a Lambda-compatible event object containing request metadata such as headers, query parameters, request context, and body content. It then forwards this event object to the StudentAPIFunction Lambda function for processing.

### Lambda Function Execution

The Lambda service receives the event object and executes your function code. The handler function (lambda_handler in Python) receives this event object as a parameter along with a context object containing execution metadata. Your code executes the business logic—in this case, returning a JSON response with statusCode 200 and a simple message. The function returns this response object to Lambda, which handles all infrastructure concerns like resource allocation, scaling, and execution environment management.

### Response Path and Return

Lambda returns the response object back to API Gateway. API Gateway receives this response and transforms it into a proper HTTP response format. It sets the HTTP status code (200), adds appropriate headers, and includes the function's body in the HTTP response body. API Gateway then sends this formatted HTTP response back through the internet to the client's web browser.

### Browser Display and AWS vs Developer Responsibilities

The browser receives the HTTP response and renders the content, displaying "Hello from your serverless API!" to the user. 

**AWS Handles:** API Gateway and Lambda automatically scale to handle thousands of concurrent requests without any configuration. AWS manages infrastructure availability, security through IAM roles and encryption, request routing to appropriate resources, detailed monitoring through CloudWatch, and automatic failover. AWS also handles networking, load balancing, and service reliability.

**Developer Handles:** You write the Lambda function code defining business logic. You create and structure the API Gateway resources and HTTP methods. You configure the integration between API Gateway and Lambda. You define the response format and handle any business logic requirements. You perform testing and debugging using CloudWatch logs.

This separation of concerns allows developers to focus on code and API design while AWS manages the complex infrastructure, scaling, and operational aspects of running production systems.

---

---

# Question 2: Scalability and Performance

## Question
Your API suddenly receives 10,000 requests per minute from a new mobile application.

Explain:
- How API Gateway and Lambda scale automatically
- Two possible performance challenges
- Two strategies to improve performance or reliability

---

## Answer

### Automatic Scaling

When your API receives 10,000 requests per minute, AWS automatically scales without manual intervention. API Gateway handles millions of requests per second across distributed servers with no upper limits. Lambda automatically scales by creating new execution environments for each request, supporting up to 1,000 concurrent executions per account. Each execution is independent and runs in isolation without interfering with others.

### Performance Challenges

Two significant challenges emerge despite automatic scaling. **Cold starts** occur when Lambda initializes new function instances, requiring 1-3 seconds to download code, initialize the runtime, and execute setup code. With many new instances triggered by high traffic, numerous users experience delayed responses.

The second challenge is **database bottlenecks**. While Lambda scales infinitely, databases have finite connection limits and throughput. If 1,000 concurrent Lambda executions connect to the same database, connection pools become exhausted, causing request queuing and failures.

### Improvement Strategies

Address cold starts by using **Lambda Layers** to package dependencies separately and **provisioned concurrency** to maintain warm instances ready for immediate traffic. Implement **API Gateway caching** to store responses for identical requests, reducing backend invocations and improving response times.

For predictable workloads, allocate guaranteed concurrency using **Reserved Concurrency**, ensuring consistent performance. Finally, **optimize Lambda code and memory allocation** by writing efficient code and increasing memory (which also increases CPU), reducing execution time and enabling each instance to handle more requests.

These strategies collectively improve reliability, reduce latency, and prevent performance degradation under high load.

---

---

# Question 3: Monitoring and Troubleshooting

## Question
A user reports that the API sometimes returns an HTTP 500 error.

Explain how you would investigate this issue using:
- Amazon CloudWatch
- API Gateway monitoring tools

Describe what information you would examine and how you would determine whether the issue comes from API Gateway or Lambda.

---

## Answer

### CloudWatch Logs Investigation

When investigating HTTP 500 errors, CloudWatch Logs is the primary diagnostic tool. Navigate to the Lambda log group (`/aws/lambda/StudentAPIFunction`) and examine the latest log stream corresponding to when errors occurred.

Look for error messages and exception stack traces showing what failed and where in your code the error originated. Check function duration and memory usage metrics. If logs show "Task timed out" or excessive duration, the function is hanging or making slow external calls. If memory usage is consistently high, increase allocated memory. Exception stack traces pinpoint the exact line causing failure.

### API Gateway Metrics and Error Analysis

CloudWatch provides metrics dashboards showing invocations, errors, and durations. API Gateway monitoring reveals total 500 errors, 400 errors, latency, and request counts. Create dashboards to visualize error patterns and identify whether errors correlate with traffic spikes.

Distinguish between **gateway errors** (occurring in API Gateway before reaching Lambda) and **integration errors** (occurring in Lambda). API Gateway logs indicate whether requests reach Lambda or fail at the gateway level.

### Determining Error Source

To identify the problem's origin, systematically examine evidence. **If CloudWatch Logs show Lambda exceptions, the problem is in Lambda code**—check the stack trace to locate the problematic line and fix the bug.

**If API Gateway shows 500 errors but Lambda logs show successful invocations, the problem is in API Gateway** or integration configuration. The gateway may be misconfigured, throttling requests, or failing to format responses correctly.

Additionally, **check IAM roles and permissions**. If Lambda lacks permissions to access required resources, execution fails with permission errors visible in logs. Verify the Lambda execution role has appropriate policies for any AWS services the function uses.

This systematic approach quickly identifies whether errors originate from your code, API configuration, or permission issues.

---

---

# Question 4: API Design with Multiple Services

## Question
Imagine your application must support multiple services such as:
- /users
- /products
- /status

Explain how you would design this API using API Gateway resources and HTTP methods.

Discuss why structuring APIs into multiple endpoints improves:
- Maintainability
- Scalability
- Clarity

---

## Answer

### API Structure Design

To support multiple services in API Gateway, create a hierarchical resource structure. Start with a root `/api` resource serving as the base path. Under this, create separate branches: `/users`, `/products`, and `/status`.

For `/users`, attach GET (retrieve all users) and POST (create user) methods. Create a child resource `/{id}` with GET (retrieve specific user) and PUT (update user) methods. The `/products` resource supports GET and POST methods. The `/status` resource contains a single GET method. Each HTTP method maps to a specific Lambda function: `ListUsersFunction`, `CreateUserFunction`, `GetUserFunction`, `UpdateUserFunction`, and corresponding product and status functions. This separation ensures each function has a single, well-defined responsibility.

### Improved Maintainability

This structure significantly improves code maintainability. Each Lambda function focuses on a specific operation, making code easier to understand and modify. When fixing bugs in user creation logic, developers only examine the `CreateUserFunction` code, not a monolithic function. Changes to product management are isolated to product functions without affecting user operations. Developers can independently develop, test, and deploy functions without coordinating across services, reducing complexity and version control conflicts.

### Enhanced Scalability and Clarity

Multiple endpoints enable independent resource scaling based on demand. If users frequently query `/users`, scale those Lambda functions independently while keeping `/status` minimal since it's called infrequently. This granular scaling optimizes cost and performance.

The clear RESTful structure provides self-documenting APIs. Developers intuitively understand that GET `/users` retrieves users and POST `/users` creates users, following standard REST conventions. Resource paths logically organize operations, making APIs intuitive for consumers. Comprehensive documentation becomes straightforward, and onboarding new developers requires less time when the API structure is logical and predictable.

---

---

# Question 5: Security Considerations

## Question
The API endpoint you created is publicly accessible.

Explain:
- The potential security risks
- Two security mechanisms in API Gateway that can help protect the API

---

## Answer

### Security Risks of Public APIs

A publicly accessible API without security controls introduces significant vulnerabilities. **Unauthorized access** allows anyone with the Invoke URL to call your endpoint without authentication, enabling attackers to access sensitive data or modify information without restriction.

**DDoS (Distributed Denial of Service) attacks** flood your API with thousands of requests, overwhelming the service and causing unavailability. Since Lambda automatically scales, these massive request volumes trigger numerous invocations and consume AWS resources.

**Cost escalation** directly follows from DDoS attacks and uncontrolled usage. Each Lambda invocation incurs charges. A single attacker sending millions of requests per minute could generate substantial AWS bills before detection. API Gateway charges compound costs further, potentially causing unexpected financial damage.

**Data exposure** occurs when APIs return sensitive information to anyone without verification. If your API returns user data, financial information, or proprietary business data, any unauthenticated user can retrieve this by repeatedly calling the endpoint. This violates data privacy and exposes the organization to legal liability.

### Security Mechanisms: API Keys and Rate Limiting

**API Keys** provide foundational security by requiring clients to include valid keys in request headers. Create API keys in API Gateway and enforce their requirement through usage plans. This prevents casual unauthorized access and allows identification and revocation of compromised keys. While not suitable for user authentication, API Keys effectively control which applications can access your API.

**Rate Limiting** through usage plans throttles request volume by defining maximum requests per second or day per API key. When users exceed limits, API Gateway returns HTTP 429 (Too Many Requests) errors. Rate limiting prevents DDoS attacks by stopping any single client from overwhelming your service and controls costs by limiting total request volumes. It ensures consistent performance for legitimate users while preventing attackers from degrading service.

These mechanisms, combined with AWS WAF, resource policies, and Lambda authorizers, transform a vulnerable public API into a controlled, protected service.

---

---

Reference AI Chatlink: https://claude.ai/share/3ccc4024-449f-4d17-99ce-b95871979ec9
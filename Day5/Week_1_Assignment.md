# Week 1 Assignment — Generative AI and Prompt Engineering (draft)

**Role:** Software Engineering Mentor

## How LLMs work

A large language model (LLM) is a system trained to recognize patterns in language and generate text. It breaks input into tokens, which can be words, parts of words, or punctuation. During pre-training, it learns to predict the next token from large amounts of text. Many modern LLMs use a transformer architecture, where attention helps the model relate tokens to one another in context.

Training adjusts the model's parameters over many examples. Additional fine-tuning and feedback can make its responses more useful and aligned with instructions. When I send a prompt, the model is not learning the subject from scratch; at inference time it uses its existing parameters and the available context to predict a response, one token at a time.

The context window is the amount of input and output the model can consider in a conversation. Details outside that window may no longer be available. Prompt wording, examples, and output constraints all shape the response. Sampling settings such as temperature can also make responses more varied, so the same prompt may not always produce the same answer.

An LLM can explain a concept, suggest exercises, review code, or help draft feedback. It is helpful to specify the audience, goal, relevant context, and desired format rather than asking a vague question. For mentoring, I can also ask it to show assumptions and adapt the difficulty to the learner.

A fluent answer is not necessarily a correct one. Models can invent facts, reflect biases, miss context, or make mistakes in reasoning and code. I should check important claims against reliable sources, test code before using it, and review examples for suitability. I should also avoid putting confidential information into a model without the right authorization and safeguards.

---

# Part B – Reusable Prompt Engineering Library

These 15 examples pair a brief initial prompt with a more specific, reusable version. The inputs are synthetic, and both outputs were generated together in one batch to illustrate the difference; they are not separate model runs. The observations are qualitative, and no code or external tools were executed. Replace the placeholders with your own non-sensitive inputs and test the prompts separately before relying on the results.

---

## Prompt 01 – Explaining a Programming Concept

**Category:** Technical Teaching

### Test Input

Topic: Stack data structure  
Audience: Beginner programming students

### Initial Prompt

> Explain stack.

### Initial Output

A stack is a linear data structure that follows the Last In, First Out (LIFO) principle. Its main operations are push, pop, and peek.

### Improved Reusable Prompt

> Act as a software engineering mentor. Explain {{topic}} to
> {{audience}} using a simple definition, a real-world analogy,
> core operations, time complexity, and a short dry run.
> Finish with one common beginner mistake.
> Keep the explanation concise.

### Improved Output

A stack is a data structure in which the last inserted element is removed first.

Think of a stack of plates: the plate placed on top is usually removed first.

| Operation | Purpose | Typical Complexity |
|---|---|---|
| push | Insert an element | O(1) |
| pop | Remove the top element | O(1) |
| peek | Access the top element | O(1) |
| empty | Check whether the stack is empty | O(1) |

Dry run:

- push(10): [10]
- push(20): [10, 20]
- push(30): [10, 20, 30]
- pop(): [10, 20]
- peek(): 20

Common mistake: attempting to access or remove an element from an empty stack.

Complexities assume a conventional stack implementation; insertion may be amortized O(1) for dynamically resized arrays.

### Evaluation

**Criterion:** Beginner accessibility and conceptual completeness.

The initial output correctly defines a stack but provides limited teaching support. The improved output adds an analogy, operations, complexity, and a practical example.

---

## Prompt 02 – Algorithm Dry Run

**Category:** Data Structures and Algorithms

### Test Input

Algorithm: Binary Search  
Array: [2, 5, 8, 12, 16, 23, 38]  
Target: 16

### Initial Prompt

> Explain binary search using this array.

### Initial Output

Binary search repeatedly checks the middle element of a sorted array and reduces the search range until the target is found. The target 16 is located at index 4.

### Improved Reusable Prompt

> Act as a DSA instructor. Perform a manual dry run of
> {{algorithm}} on {{array}} for target {{target}}.
> Use zero-based indexing and show low, high, mid,
> middle value, and decision for every iteration.
> State the final result, prerequisite, and time complexity.
> Do not claim that code was executed.

### Improved Output

Binary search requires a sorted array.

| Iteration | Low | High | Mid | Value | Decision |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 12 | Search right |
| 2 | 4 | 6 | 5 | 23 | Search left |
| 3 | 4 | 4 | 4 | 16 | Target found |

Final result: Index 4.

Time complexity: O(log n) in the worst case.

Auxiliary space: O(1) for an iterative implementation.

This is a manual trace, not an execution result.

### Evaluation

**Criterion:** Traceability of algorithm execution.

The improved output demonstrates every search decision, allowing students to understand how the final index is obtained.

---

## Prompt 03 – Code Debugging

**Category:** C++ Programming

### Test Input

```cpp
int sum(int arr[], int n) {
    int total = 0;

    for (int i = 0; i <= n; i++) {
        total += arr[i];
    }

    return total;
}
```

Expected behavior: Return the sum of n array elements.

### Initial Prompt

> Fix this code.

### Initial Output

Change `i <= n` to `i < n` to avoid accessing an element outside the array.

### Improved Reusable Prompt

> Act as a senior C++ mentor. Review {{code}} against
> {{expected_behavior}}.
> Identify the root cause, explain its consequences,
> provide corrected code with minimal changes, and suggest
> three test cases with expected results.
> State relevant assumptions.
> Do not claim that the code was compiled or executed.

### Improved Output

Root cause: The loop condition allows `i` to become equal to `n`.

For an array containing n elements, valid indices range from 0 to n - 1. Accessing `arr[n]` causes undefined behavior.

Corrected code:

```cpp
int sum(int arr[], int n) {
    int total = 0;

    for (int i = 0; i < n; i++) {
        total += arr[i];
    }

    return total;
}
```

Suggested tests:

| Input | Expected Result |
|---|---:|
| [1, 2, 3], n = 3 | 6 |
| [-5, 5], n = 2 | 0 |
| [], n = 0 | 0 |

Assumptions:

- The caller supplies at least n valid elements when n is positive.
- n is non-negative.
- The sum fits within the range of an integer.

The correction has not been compiled or executed.

### Evaluation

**Criterion:** Root-cause identification and correction completeness.

Both outputs identify the bug. The improved output additionally explains undefined behavior, provides corrected code, and identifies assumptions and test cases.

---

## Prompt 04 – Unit Test Generation

**Category:** Java and Software Testing

### Test Input

```java
boolean isEligible(int age) {
    return age >= 18 && age <= 60;
}
```

### Initial Prompt

> Generate test cases.

### Initial Output

- Age 18: true
- Age 25: true
- Age 60: true
- Age 15: false
- Age 65: false

### Improved Reusable Prompt

> Act as a software testing engineer. Analyze {{code}} and
> generate test cases using equivalence partitioning and
> boundary value analysis.
> Present the test input, expected output, and purpose.
> Distinguish implemented behavior from unspecified business rules.
> Do not claim that tests were executed.

### Improved Output

| Test ID | Age | Expected Output | Purpose |
|---|---:|---|---|
| TC01 | 17 | false | Below lower boundary |
| TC02 | 18 | true | Lower boundary |
| TC03 | 19 | true | Above lower boundary |
| TC04 | 35 | true | Valid equivalence class |
| TC05 | 59 | true | Below upper boundary |
| TC06 | 60 | true | Upper boundary |
| TC07 | 61 | false | Above upper boundary |
| TC08 | -1 | false | Negative input |
| TC09 | 0 | false | Zero input |
| TC10 | 150 | false | Unusually high input |

The implementation returns false for invalid age ranges. Whether invalid ages should instead produce a validation error is not specified.

These are proposed test cases, not executed tests.

### Evaluation

**Criterion:** Boundary coverage and treatment of unspecified behavior.

The improved output systematically covers both boundaries and separates observed code behavior from potential business requirements.

---

## Prompt 05 – REST API Design

**Category:** Spring Boot and Backend Development

### Test Input

Design an API for a synthetic task management application supporting task creation, retrieval, modification, and deletion.

### Initial Prompt

> Design a task management API.

### Initial Output

Use the following endpoints:

- POST /tasks
- GET /tasks
- GET /tasks/{id}
- PUT /tasks/{id}
- DELETE /tasks/{id}

### Improved Reusable Prompt

> Act as a backend architect. Design a REST API for
> {{application_requirements}}.
> Include HTTP methods, endpoints, success status codes,
> relevant error codes, a sample request, validation rules,
> and explicit assumptions.
> Avoid inventing business requirements.

### Improved Output

| Method | Endpoint | Success | Possible Errors |
|---|---|---|---|
| POST | /api/tasks | 201 | 400 |
| GET | /api/tasks | 200 | 500 |
| GET | /api/tasks/{id} | 200 | 404 |
| PATCH | /api/tasks/{id} | 200 | 400, 404 |
| DELETE | /api/tasks/{id} | 204 | 404 |

Sample creation request:

```json
{
  "title": "Complete documentation",
  "description": "Prepare API reference",
  "status": "PENDING"
}
```

Proposed validation rules:

- Title must not be blank.
- Status must match an allowed value.
- Task identifiers must have a valid format.

Design assumptions:

- PATCH supports partial updates.
- Task identifiers are generated by the server.
- Authentication, authorization, pagination, and ownership
  requirements have not been specified.

The endpoints and validation rules are design proposals.

### Evaluation

**Criterion:** API contract completeness.

The improved response provides a more actionable API contract while explicitly identifying requirements that remain unspecified.

---

## Prompt 06 – Log Analysis

**Category:** Backend Troubleshooting

### Test Input

```text
10:00:01 INFO  Application started
10:00:04 INFO  Connecting to database
10:00:09 ERROR Connection timed out
10:00:09 WARN  Retrying connection
10:00:14 ERROR Connection timed out
10:00:14 ERROR Application initialization failed
```

### Initial Prompt

> Analyze these logs.

### Initial Output

The application failed to initialize because it could not connect to the database.

### Improved Reusable Prompt

> Act as a production support engineer. Analyze {{logs}}.
> Separate confirmed observations from possible causes.
> Provide an event timeline, prioritized diagnostic checks,
> and missing information required to establish the root cause.
> Do not invent infrastructure details or claim checks were performed.

### Improved Output

Confirmed observations:

- The application started at 10:00:01.
- A database connection attempt began at 10:00:04.
- Two connection timeouts were recorded.
- Application initialization subsequently failed.

Possible causes:

- Database service unavailable.
- Incorrect database host or port.
- Network or firewall restrictions.
- Database overloaded or responding slowly.

Recommended diagnostic order:

1. Verify the configured database host and port.
2. Check database service availability.
3. Check network connectivity and firewall rules.
4. Review database-side logs and resource utilization.
5. Review connection timeout configuration.

Missing information:

- Database type.
- Connection configuration.
- Deployment environment.
- Database-side logs.

The underlying cause of the timeouts cannot be established from these logs alone.

### Evaluation

**Criterion:** Evidence-based diagnosis.

The improved output distinguishes observed symptoms from unverified hypotheses and provides a structured investigation plan.

---

## Prompt 07 – Constructive Student Feedback

**Category:** Mentoring and Assessment

### Test Input

Synthetic learner observations:

- Understands arrays and loops.
- Solves basic programming problems.
- Struggles with recursion.
- Frequently misses edge cases.
- Explains solutions clearly.

### Initial Prompt

> Give feedback to the student.

### Initial Output

The student has good programming fundamentals but needs to improve recursion and edge-case handling. More practice is recommended.

### Improved Reusable Prompt

> Act as a supportive software engineering mentor.
> Generate constructive feedback using {{observations}}.
> Include strengths, improvement areas, specific practice
> activities, and measurable short-term goals.
> Use professional language and avoid unsupported personal judgments.

### Improved Output

Strengths:

- Demonstrates a good understanding of arrays and loops.
- Can solve basic programming problems.
- Communicates solution approaches clearly.

Improvement areas:

- Understanding recursive calls and base cases.
- Identifying boundary conditions before implementation.

Recommended practice:

- Manually trace factorial and recursive array traversal.
- Solve three beginner recursion problems.
- Write at least three edge-case tests before coding each solution.

Suggested one-week goals:

- Explain the base case and recursive case of a simple function.
- Complete three recursion exercises.
- Demonstrate edge-case testing in three programming solutions.

Progress should be reviewed using submitted solutions and explanations.

### Evaluation

**Criterion:** Constructiveness and actionability.

The improved response converts general feedback into specific learning activities and measurable goals without making unsupported judgments.

---

## Prompt 08 – Multiple-Choice Question Generation

**Category:** Teaching Assessment

### Test Input

Topic: Object-Oriented Programming  
Subtopic: Runtime polymorphism in C++  
Difficulty: Beginner to intermediate

### Initial Prompt

> Create an MCQ on runtime polymorphism.

### Initial Output

Which keyword is used to support runtime polymorphism in C++?

A. static  
B. virtual  
C. const  
D. private  

Answer: B. virtual

### Improved Reusable Prompt

> Act as a programming assessment designer. Create one
> {{difficulty}} multiple-choice question on {{topic}}
> focusing on {{subtopic}}.
> Use a short code-based scenario where appropriate.
> Provide four plausible options, exactly one correct answer,
> and an explanation of why each option is correct or incorrect.
> Avoid ambiguous or implementation-dependent behavior.

### Improved Output

Consider the following C++ code:

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void show() {
        cout << "Base";
    }
};

class Derived : public Base {
public:
    void show() override {
        cout << "Derived";
    }
};

int main() {
    Derived d;
    Base* ptr = &d;
    ptr->show();
}
```

What is the expected output?

A. Base  
B. Derived  
C. Compilation error  
D. No output  

Correct answer: B. Derived

Explanation:

- A is incorrect because the virtual function enables dynamic dispatch.
- B is correct because the pointer refers to a Derived object.
- C is incorrect because the shown inheritance and override are valid.
- D is incorrect because the selected function writes to standard output.

The expected output is determined through code reasoning, not execution.

### Evaluation

**Criterion:** Assessment of conceptual application.

The initial question tests keyword recognition. The improved question tests whether students understand how runtime polymorphism behaves in a concrete program.

---

## Prompt 09 – Requirements Analysis

**Category:** Software Engineering and Business Analysis

### Test Input

"A library application should allow users to borrow books and return them."

### Initial Prompt

> Write requirements for this application.

### Initial Output

- Users should be able to view books.
- Users should be able to borrow books.
- Users should be able to return books.
- The system should maintain borrowing records.

### Improved Reusable Prompt

> Act as a software requirements analyst. Analyze
> {{requirement_statement}}.
> Separate explicitly stated requirements from inferred
> supporting requirements.
> Provide testable acceptance criteria and clarification questions.
> Do not treat assumptions as approved requirements.

### Improved Output

Explicit functional requirements:

- FR01: Users shall be able to borrow books.
- FR02: Users shall be able to return borrowed books.

Proposed supporting requirements requiring confirmation:

- Maintain book availability information.
- Associate borrowing records with users.
- Prevent borrowing when no copy is available.

Proposed acceptance criteria:

- Given an available book and an eligible user, when a borrowing
  request is accepted, then a borrowing record is created.
- Given an active borrowing record, when the corresponding book
  is returned successfully, then the record is marked as returned.

Clarification questions:

1. Is there a maximum borrowing limit?
2. Are books subject to return deadlines?
3. Are late-return penalties required?
4. Can users reserve unavailable books?
5. How are users identified and authenticated?

Non-functional requirements have not been specified.

### Evaluation

**Criterion:** Requirements traceability and assumption management.

The improved output clearly separates stated requirements from proposed functionality and identifies unresolved business decisions.

---

## Prompt 10 – SQL Query Generation

**Category:** Database Development

### Test Input

Table: employees

| Column | Type |
|---|---|
| employee_id | INTEGER |
| department | VARCHAR |
| salary | DECIMAL |

Requirement: Find departments whose average salary is greater than 50,000.

### Initial Prompt

> Write the SQL query.

### Initial Output

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

### Improved Reusable Prompt

> Act as a database mentor. Generate a SQL query for
> {{requirement}} using {{schema}}.
> Explain the purpose of each major clause, identify relevant
> NULL-handling behavior, and state database assumptions.
> Do not invent records or claim query execution.

### Improved Output

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

Explanation:

- SELECT returns the department and its average salary.
- FROM identifies the employees table.
- GROUP BY creates one group for each department.
- AVG calculates the average of non-NULL salaries.
- HAVING filters groups after aggregation.

Important considerations:

- NULL salaries are ignored by AVG.
- A department with only NULL salaries will not satisfy the
  comparison.
- If department is nullable, NULL department values can form
  their own group.

The query uses commonly supported SQL syntax. No database records were supplied, so actual result rows cannot be determined.

### Evaluation

**Criterion:** SQL correctness and explanation of edge cases.

Both queries satisfy the stated requirement. The improved output adds meaningful aliases, explains aggregation, and addresses NULL values.

---

## Prompt 11 – Code Review

**Category:** Software Quality and Maintainability

### Test Input

```python
def calculate(a, b):
    try:
        return a / b
    except:
        return 0
```

### Initial Prompt

> Review this Python code.

### Initial Output

The function should avoid using a bare except statement and handle division by zero explicitly.

### Improved Reusable Prompt

> Act as a senior Python code reviewer. Review {{code}}
> for correctness, readability, exception handling, and
> maintainability.
> Classify findings by severity, explain their impact,
> and provide a suggested revision.
> Identify any behavior changes and assumptions.

### Improved Output

| Severity | Finding | Impact |
|---|---|---|
| High | Bare except clause | Can suppress unexpected exceptions |
| Medium | Returns zero on failure | Makes errors indistinguishable from valid zero results |
| Low | Generic function name | Reduces readability |

Suggested revision:

```python
def divide(numerator, denominator):
    if denominator == 0:
        raise ValueError("Denominator must not be zero")

    return numerator / denominator
```

Assumption: Invalid division should be reported to the caller.

Behavior changes:

- Division by zero now raises an explicit exception.
- Unexpected errors are no longer silently suppressed.
- The function name and parameters have changed.

If returning zero is an approved business requirement, a different revision may be appropriate.

The revised code has not been executed.

### Evaluation

**Criterion:** Review prioritization and behavioral transparency.

The improved output identifies multiple issues, explains their consequences, and explicitly acknowledges that the proposed revision changes the original behavior.

---

## Prompt 12 – Cloud Computing Explanation

**Category:** Cloud and System Design

### Test Input

Topic: Load balancing  
Scenario: A web application receives requests from 1,000 users and has three backend servers.

### Initial Prompt

> Explain load balancing.

### Initial Output

Load balancing distributes incoming traffic across multiple servers to improve application availability and performance.

### Improved Reusable Prompt

> Act as a cloud computing mentor. Explain {{topic}} using
> {{scenario}}.
> Include a simple architecture diagram, request flow,
> benefits, limitations, and a server failure example.
> Avoid unsupported performance guarantees.

### Improved Output

Load balancing distributes incoming requests among eligible backend servers.

Example architecture:

```text
        Users
          |
          v
    Load Balancer
      /    |    \
     v     v     v
 Server1 Server2 Server3
```

Request flow:

1. A user sends a request to the application.
2. The load balancer receives the request.
3. A routing algorithm selects an eligible backend server.
4. The backend processes the request.
5. The response is returned to the user.

Benefits:

- Distributes workload.
- Supports horizontal scaling.
- Can improve service availability.

Failure example:

If Server2 becomes unhealthy and health checks detect the failure, the load balancer can route subsequent requests to Server1 and Server3.

Limitations:

- Remaining servers must have sufficient capacity.
- Existing requests may still fail during an outage.
- Traffic distribution may not be perfectly equal.
- The load-balancing layer also requires appropriate reliability design.

The number of users alone is insufficient to determine actual server utilization or request distribution.

### Evaluation

**Criterion:** Architectural clarity and factual accuracy.

The improved output explains the request flow, failure handling, and operational limitations without guaranteeing equal distribution or uninterrupted availability.

---

## Prompt 13 – Security Review

**Category:** Secure Software Development

### Test Input

```python
query = "SELECT * FROM users WHERE username = '" + username + "'"
cursor.execute(query)
```

### Initial Prompt

> Is this code secure?

### Initial Output

No. Concatenating user input into an SQL query can cause SQL injection. Use parameterized queries instead.

### Improved Reusable Prompt

> Act as a defensive application security reviewer.
> Analyze {{code}} for security risks.
> Explain the vulnerability, possible impact, recommended
> mitigation, and a safe corrected example.
> State framework or database assumptions.
> Do not provide exploitation payloads or claim security testing.

### Improved Output

Vulnerability: SQL injection risk.

Root cause:

The username value is concatenated directly into the SQL statement. Untrusted input may alter the intended query structure.

Potential impact:

- Unauthorized data access.
- Exposure of sensitive database records.
- Authentication or authorization bypass in vulnerable contexts.

The actual impact depends on the surrounding application and database permissions.

Recommended mitigation:

Use parameterized queries so that input values are handled separately from SQL instructions.

Example using Python's sqlite3 parameter style:

```python
query = "SELECT * FROM users WHERE username = ?"
cursor.execute(query, (username,))
```

Additional recommendations:

- Apply least-privilege database permissions.
- Validate input according to application requirements.
- Retrieve only necessary columns.
- Avoid exposing database errors to users.

Placeholder syntax varies across database drivers.

This is a static review, not a completed security assessment.

### Evaluation

**Criterion:** Defensive usefulness and accurate risk communication.

The improved response explains the root cause, provides a safe correction, and acknowledges that the actual impact depends on the application environment.

---

## Prompt 14 – Technical Interview Preparation

**Category:** Interviewing and Mentoring

### Test Input

Role: Junior Java Developer  
Experience level: Entry-level  
Topics: Java, OOP, and Collections

### Initial Prompt

> Generate interview questions.

### Initial Output

1. What is Java?
2. What is inheritance?
3. What is polymorphism?
4. What is an ArrayList?
5. What is a HashMap?

### Improved Reusable Prompt

> Act as a technical interviewer. Prepare five interview
> questions for {{role}} at {{experience_level}} covering
> {{topics}}.
> Include difficulty, expected answer points, one follow-up
> question, and a scoring rubric.
> Keep the assessment appropriate for the experience level.

### Improved Output

### Q1. What is the difference between JDK, JRE, and JVM?

Difficulty: Beginner  
Maximum marks: 2

Expected answer:

- JVM executes Java bytecode.
- JRE represents the runtime environment.
- JDK provides development tools and runtime capabilities.

Follow-up: Why is Java considered platform-independent?

### Q2. What is encapsulation?

Difficulty: Beginner  
Maximum marks: 2

Expected answer:

- Combines state and behavior within a class.
- Controls access to internal implementation details.

Follow-up: Why might a field be declared private?

### Q3. Differentiate method overloading and overriding.

Difficulty: Intermediate  
Maximum marks: 2

Expected answer:

- Overloading uses different parameter lists.
- Overriding provides a subclass implementation of an
  inherited instance method.

Follow-up: Can a method be overloaded using only a different return type?

### Q4. Compare ArrayList and LinkedList.

Difficulty: Intermediate  
Maximum marks: 2

Expected answer:

- ArrayList uses a dynamically resized array.
- LinkedList uses linked nodes.
- Indexed access is generally faster in ArrayList.

Follow-up: Is insertion into a LinkedList always O(1)?

### Q5. How does HashMap store key-value pairs?

Difficulty: Intermediate  
Maximum marks: 2

Expected answer:

- Uses hashing to locate buckets.
- Uses equality checks to distinguish keys.
- Handles hash collisions internally.

Follow-up: Why should equal objects have equal hash codes?

Scoring rubric for each question:

| Score | Description |
|---|---|
| 0 | Incorrect or no answer |
| 1 | Partially correct answer |
| 2 | Correct explanation of essential concepts |

Total possible marks: 10.

No candidate was interviewed or scored.

### Evaluation

**Criterion:** Interview consistency and assessment usability.

The improved response provides expected answer points, follow-up questions, and a consistent scoring rubric suitable for a structured mock interview.

---

## Prompt 15 – Lesson Plan Generation

**Category:** Curriculum and Teaching Planning

### Test Input

Topic: Introduction to Graphs  
Audience: Second-year computer science students  
Duration: 100 minutes  
Prerequisites: Arrays, queues, and basic recursion

### Initial Prompt

> Prepare a lesson plan on graphs.

### Initial Output

- Introduction to graphs.
- Types of graphs.
- Graph representation.
- Breadth-first search.
- Depth-first search.
- Practice questions.

### Improved Reusable Prompt

> Act as a software engineering instructor. Prepare a
> {{duration}} lesson plan on {{topic}} for {{audience}}
> with prerequisites {{prerequisites}}.
> Include measurable learning objectives, a time-based
> teaching schedule, examples, hands-on activities,
> formative assessment, and homework.
> Ensure the allocated time equals the requested duration.

### Improved Output

Learning objectives:

By the end of the session, students should be able to:

- Identify vertices and edges in a graph.
- Distinguish directed and undirected graphs.
- Represent a graph using an adjacency list and matrix.
- Manually trace basic BFS and DFS traversals.

Teaching schedule:

| Time | Activity | Duration |
|---|---|---:|
| 00–10 min | Prerequisite revision | 10 min |
| 10–25 min | Graph terminology and types | 15 min |
| 25–40 min | Adjacency matrix and adjacency list | 15 min |
| 40–60 min | BFS explanation and dry run | 20 min |
| 60–80 min | DFS explanation and dry run | 20 min |
| 80–95 min | Hands-on programming activity | 15 min |
| 95–100 min | Exit assessment | 5 min |
| Total | | 100 min |

Example graph:

```text
    0
   / \
  1   2
  |
  3
```

Starting from vertex 0 and visiting smaller-numbered neighbors first:

- BFS: 0, 1, 2, 3
- DFS: 0, 1, 3, 2

Hands-on activity:

Construct an adjacency list and implement BFS for the example graph.

Formative assessment:

1. What is the difference between a vertex and an edge?
2. Which data structure is commonly used in BFS?
3. Why is a visited array necessary?

Homework:

- Implement recursive DFS.
- Compare adjacency list and adjacency matrix space complexity.
- Explain how BFS and DFS can be extended to visit disconnected graphs.

The schedule is a proposed teaching plan. Actual pacing may depend on student understanding.

### Evaluation

**Criterion:** Time management and instructional completeness.

The improved output provides measurable learning objectives, a complete 100-minute schedule, practical activities, and assessment questions.

---

# Part C – Comparative Evaluation Summary

The following table summarizes qualitative observations from the 15 batched demonstrations.

| No. | Prompt Category | Initial Limitation | Improvement Demonstrated |
|---:|---|---|---|
| 1 | Concept Explanation | Limited teaching context | Analogy, operations, complexity |
| 2 | Algorithm Dry Run | Missing intermediate steps | Complete manual trace |
| 3 | Code Debugging | Minimal correction | Root cause, code, test cases |
| 4 | Unit Testing | Limited boundary coverage | Systematic boundary analysis |
| 5 | API Design | Endpoint list only | API contract and assumptions |
| 6 | Log Analysis | Limited diagnosis | Evidence and hypotheses separated |
| 7 | Student Feedback | Generic advice | Measurable learning goals |
| 8 | MCQ Generation | Keyword recognition | Code-based conceptual assessment |
| 9 | Requirements | Unmarked assumptions | Requirements traceability |
| 10 | SQL Generation | Query without explanation | Clause explanation and NULL handling |
| 11 | Code Review | Single finding | Severity, impact, behavior changes |
| 12 | Cloud Explanation | Abstract definition | Architecture and failure scenario |
| 13 | Security Review | Basic mitigation | Defensive correction and limitations |
| 14 | Interview Preparation | Questions only | Answer points and scoring rubric |
| 15 | Lesson Planning | Topic outline | Time-bound instructional plan |

These observations describe differences between the displayed outputs. They do not establish statistically significant improvements in model performance.

---

# Part D – General Reusable Prompt Framework

Based on the demonstrations, a reusable prompt can be structured using the following components.

## 1. Role

Define the perspective from which the model should respond.

Example:

> Act as a senior software engineering mentor.

## 2. Task

Clearly specify the required action.

Example:

> Review the provided Java code for logical errors.

## 3. Context

Provide relevant background information.

Example:

> The intended audience is beginner programming students.

## 4. Input

Supply the actual information to be processed.

Example:

> Source code: {{code}}

## 5. Constraints

Define boundaries and requirements.

Example:

> Do not invent execution results or modify unrelated functionality.

## 6. Output Format

Specify how the response should be organized.

Example:

> Return findings, corrected code, and proposed test cases.

## 7. Evaluation Criteria

Define what a successful response should contain.

Example:

> Prioritize correctness, clarity, and edge-case coverage.

## Universal Prompt Template

```text
Act as {{role}}.

Task:
{{task}}

Context:
{{context}}

Input:
{{input}}

Requirements:
{{requirements}}

Constraints:
{{constraints}}

Output Format:
{{output_format}}

Evaluation Criteria:
{{evaluation_criteria}}

Clearly distinguish facts, assumptions, and recommendations.
Identify missing information when it affects correctness.
Do not fabricate evidence, execution results, or verification.
```

Not every task requires all seven components. Simple tasks may benefit from shorter prompts, while complex engineering tasks often require additional context and constraints.

---

# Part E – Key Learnings

The following observations were derived from the batched demonstrations:

1. Specific instructions can produce more structured responses.
2. Providing audience information helps tailor technical explanations.
3. Defining an output format improves response consistency.
4. Explicit evaluation criteria make outputs easier to assess.
5. Reusable placeholders allow prompts to be adapted to new tasks.
6. Requesting assumptions helps distinguish known facts from inferred details.
7. Boundary value analysis improves the systematic coverage of proposed tests.
8. Separating observations from hypotheses supports responsible debugging.
9. AI-generated feedback becomes more actionable when measurable goals are requested.
10. Generated code, SQL queries, and technical recommendations require independent verification.
11. Longer prompts are not automatically better; relevant instructions are more important than unnecessary detail.
12. A single batched comparison cannot establish how consistently a prompt will perform across different models or independent runs.

---

# Part F – Responsible AI Usage for Software Engineering Mentors

A software engineering mentor should follow these practices when using generative AI:

- Use synthetic or appropriately anonymized examples.
- Avoid submitting passwords, API keys, access tokens, or confidential source code.
- Review generated explanations before teaching them.
- Compile and test generated code in an appropriate environment.
- Verify technical claims using reliable documentation.
- Avoid treating AI-generated assessments as final judgments without human review.
- Clearly distinguish expected results from observed execution results.
- Acknowledge uncertainty when evidence is incomplete.
- Encourage students to understand generated solutions rather than simply copy them.
- Treat external documents and retrieved content as potentially untrusted input.

---

# Conclusion

Large Language Models provide useful capabilities for software engineering education, development, debugging, assessment, and documentation.

Understanding tokens, context windows, training, inference, and next-token prediction helps mentors recognize both the capabilities and limitations of these systems.

The 15 batched prompt demonstrations illustrate how relevant context, clear instructions, explicit constraints, and structured output requirements can make AI-generated responses more useful for practical engineering and teaching tasks.

However, improved prompting does not guarantee factual correctness, secure implementation, or successful execution. Human review, technical verification, and responsible handling of information remain essential.

**Next step:** Run each initial and improved prompt separately with the same input, save the actual outputs, and compare them before treating the library as tested.
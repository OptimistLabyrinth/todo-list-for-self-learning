# Backend Software Developer Roadmap
## Learn by Building Projects

A comprehensive project-based learning path from student to tech leader. Language, library, and framework agnostic.

---

# Level 1: Student - Deep Learning Guide

## Recommended Project Order

| # | Project | Why This Order |
|---|---------|----------------|
| 1 | CLI Task Manager | Master file I/O first |
| 2 | HTTP Server from Scratch | Understand the protocol |
| 3 | Static File Server | Apply HTTP knowledge |
| 4 | URL Shortener | Combine I/O + HTTP + algorithms |
| 5 | Expense Tracker | Solidify with data manipulation |

---

## Project Enhancements

### 1. CLI Task Manager - Go Deeper

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Add JSON file persistence | JSON parsing, file handling |
| Add argument parsing (`task add "Buy milk"`) | CLI design patterns, argv handling |
| Add search/filter functionality | String manipulation, algorithms |
| Add due dates with sorting | Date handling, comparison functions |
| Handle edge cases gracefully | Error handling, defensive programming |

**Resource**: [Task Tracker CLI - roadmap.sh](https://roadmap.sh/projects/task-tracker)

---

### 2. HTTP Server - Go Deeper

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Parse HTTP headers manually | Protocol internals |
| Handle multiple concurrent connections | Threading/async basics |
| Implement different HTTP methods (GET, POST, PUT, DELETE) | REST foundations |
| Add request logging | I/O, timestamps, formatting |
| Return proper status codes (200, 404, 500) | HTTP semantics |

**Resources**:
- [freeCodeCamp HTTP Networking](https://www.freecodecamp.org/news/http-full-course/)
- [Wireshark TCP/IP Fundamentals](https://www.coursera.org/projects/wireshark-for-beginners-tcp-ip-protocol-fundamentals)
- [Boot.dev HTTP Servers Course](https://www.boot.dev/courses/learn-http-servers-golang)

---

### 3. Static File Server - Go Deeper

| Enhancement | What You'll Learn |
|-------------|-------------------|
| Support multiple MIME types | Content-Type headers, file extensions |
| Implement directory listing | HTML generation, security considerations |
| Add caching headers (ETag, Last-Modified) | HTTP caching fundamentals |
| Prevent directory traversal attacks | Security, path validation |
| Handle 404 errors gracefully | Error pages, user experience |

---

### 4. URL Shortener - Understand the Algorithms

| Concept | Details |
|---------|---------|
| Hashing algorithms | MD5, SHA-256 - understand trade-offs |
| Base62 encoding | Why use a-z, A-Z, 0-9 (62 chars = short URLs) |
| Collision handling | What happens when two URLs hash to same code? |
| Key length calculation | 6 chars in Base62 = 62^6 = ~56 billion unique URLs |

**Resources**:
- [Python URL Shortener: Hashing vs Base62](https://www.w3resource.com/projects/python/python-url-shortener-project.php)
- [URL Shortener Design - GeeksforGeeks](https://www.geeksforgeeks.org/how-to-design-a-tiny-url-or-url-shortener/)

---

### 5. Expense Tracker - Go Deeper

| Enhancement | What You'll Learn |
|-------------|-------------------|
| CSV import/export | Different file formats, parsing |
| Monthly/yearly summaries | Date aggregation, reporting |
| Category-based filtering | Data organization, search |
| Budget warnings | Business logic, thresholds |
| Data validation | Input sanitization, error handling |

---

## Additional Skills to Practice

| Skill | How to Practice |
|-------|-----------------|
| Git proficiency | Commit each feature separately; practice branching, merging |
| Debugging | Intentionally break your HTTP server and fix it |
| Basic testing | Write simple tests for CLI Task Manager |
| Documentation | Add README to each project |
| Code review | Review your own code after 1 week |

---

## Key Principles

### Build Without Frameworks First

> "Your goal should be to build very simple web servers... use flat JSON files or just in-memory storage on your server code initially."
> - Boot.dev

**Why this matters**: Understanding raw TCP sockets and HTTP parsing before using Express/Flask gives you debugging superpowers later.

### Learn by Breaking Things

1. Build your HTTP server
2. Use Wireshark to observe the traffic
3. Intentionally break it (wrong headers, malformed responses)
4. Debug and fix it
5. Document what you learned

---

## Checklist Before Moving to Level 2

- [ ] Can explain how HTTP request/response cycle works
- [ ] Can read and write files in your chosen language
- [ ] Comfortable with basic data structures (arrays, maps, lists)
- [ ] Can use Git for version control (commit, branch, merge)
- [ ] Built at least 3 of the 5 projects from scratch
- [ ] Can debug simple networking issues

---

## Recommended Resources

### Courses
- [Learn Backend Development - Boot.dev](https://blog.boot.dev/backend/become-backend-developer/)
- [HTTP Networking Course - freeCodeCamp](https://www.freecodecamp.org/news/http-full-course/)
- [Networking Fundamentals - Coursera](https://www.coursera.org/learn/packt-networking-fundamentals-and-protocols-5wjji)

### Project References
- [Task Tracker CLI - roadmap.sh](https://roadmap.sh/projects/task-tracker)
- [Best Backend Projects - Boot.dev](https://blog.boot.dev/backend/best-backend-projects/)
- [Backend Project Ideas - Fynd Academy](https://www.fynd.academy/blog/backend-project-ideas)

### Tools
- [Wireshark](https://www.wireshark.org/) - See HTTP traffic at packet level
- [curl](https://curl.se/) - Test your HTTP servers
- [Postman](https://www.postman.com/) - API testing tool

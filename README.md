# Getting Started with Go (Golang)
### A Beginner's Capstone Toolkit — Moringa School | February 2026

---

## 1. Title & Objective

**Project Title:** Getting Started with Go (Golang) — Building a Hello World App and a Simple HTTP Server

**Technology Chosen:** Go (also called Golang) — an open-source, statically typed, compiled programming language designed at Google.

**Why Go?**
- Excluded languages (Python, Java, JavaScript) pushed exploration of a modern alternative.
- Go is widely used in backend services, cloud infrastructure (Docker, Kubernetes), and CLI tools.
- Compiles to a single binary — easy to distribute and run anywhere.
- Clean, minimal syntax makes it very learnable for beginners.

**End Goal:** By the end of this guide you will have:
1. Go installed and configured on your machine.
2. A working **Hello World** program.
3. A minimal **HTTP server** that responds to browser requests — all written in Go.

---

## 2. Quick Summary of Go

**What is Go?**

Go is a statically typed, compiled language created by Google engineers Robert Griesemer, Rob Pike, and Ken Thompson, first released in 2009. It combines the performance of C with the readability of modern languages. Go has built-in concurrency (goroutines & channels), a fast compiler, and a rich standard library.

**Where is Go Used?**
- Cloud & DevOps tooling — Docker, Kubernetes, and Terraform are all written in Go.
- Backend web services and REST APIs (using `net/http` or frameworks like Gin, Echo).
- Command-line tools and system utilities.
- Microservices and distributed systems.

**One Real-World Example:**

> **Docker** — the world's most popular containerisation platform — is built entirely in Go. Its ability to compile to a single, self-contained binary was a key reason the Docker team chose Go.

| Property | Detail |
|---|---|
| Typing | Static, strongly typed |
| Paradigm | Procedural, concurrent |
| File extension | `.go` |
| Package manager | Go Modules (`go mod`) |
| License | BSD-style open source |
| Official website | https://go.dev |

---

## 3. System Requirements

| Requirement | Details |
|---|---|
| Operating System | Windows 10/11, macOS 11+, or Ubuntu 20.04+ |
| Disk Space | ~500 MB for Go installation |
| RAM | Minimum 2 GB recommended |
| Code Editor | VS Code (recommended) with the Go extension |
| Terminal | Command Prompt / PowerShell (Windows), Terminal (Mac/Linux) |
| Internet | Required to download Go and modules |

> **VS Code Extension:** Install the official **Go** extension by the Go team (`golang.go`) from the Extensions marketplace.

---

## 4. Installation & Setup Instructions

### Step 1 — Download Go

Visit **https://go.dev/dl/** and download the installer for your operating system. Choose the latest stable release (e.g., `go1.22.x`).

### Step 2 — Install Go

**Windows:** Run the downloaded `.msi` installer and follow the wizard. Go is added to PATH automatically.

```bash
# macOS (using Homebrew — recommended)
brew install go

# Ubuntu / Debian Linux
sudo apt update
sudo apt install golang-go
```

### Step 3 — Verify Installation

Open a **new** terminal window and run:

```bash
go version
# Expected output:
# go version go1.22.4 linux/amd64
```

### Step 4 — Configure GOPATH (optional but recommended)

Go uses a workspace directory. By default it is `~/go`. You can customise it by adding these lines to your shell config (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```

After editing, reload your shell:
```bash
source ~/.bashrc
```

### Step 5 — Create Your First Project

```bash
mkdir hello-go && cd hello-go
go mod init hello-go
# Creates go.mod — the project manifest
```

---

## 5. Minimal Working Examples

### Example A — Hello World

This is the simplest Go program. It imports the `fmt` package (standard library) and prints a line to the terminal. Save the file as `main.go` inside your project folder.

```go
// main.go — Hello World in Go
package main           // Every Go program starts with a package declaration

import "fmt"           // Import the format/print standard library

func main() {          // main() is the entry point of the program
    fmt.Println("Hello, World!")  // Print to stdout with a newline
}
```

**Run it:**
```bash
go run main.go
# Output:
# Hello, World!
```

**Build a binary:**
```bash
go build -o hello main.go
./hello          # Run the compiled binary
# Output:
# Hello, World!
```

---

### Example B — Simple HTTP Server

Go's standard library includes a full HTTP package. The program below starts a web server on port 8080 and responds with a greeting when you visit it in your browser. No external packages needed.

```go
// server.go — Simple HTTP Server in Go
package main

import (
    "fmt"
    "net/http"   // Built-in HTTP server & client library
)

// handler is called every time a request comes in
func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintf(w, "Hello from Go HTTP Server! Path: %s", r.URL.Path)
}

func main() {
    http.HandleFunc("/", handler)   // Route all requests to handler()
    fmt.Println("Server running at http://localhost:8080")
    http.ListenAndServe(":8080", nil) // Start the server on port 8080
}
```

**Run it:**
```bash
go run server.go
# Server running at http://localhost:8080
```

**Expected output in browser:** Visit `http://localhost:8080` and you will see:
```
Hello from Go HTTP Server! Path: /
```

> Press `Ctrl+C` in the terminal to stop the server.

---

## 6. AI Prompt Journal

> **Reflection:** Using AI prompts dramatically accelerated the learning curve. Instead of reading lengthy documentation first, I could ask targeted questions and get working code immediately, then read the docs to deepen understanding. The key was being specific in each prompt.

---

### Prompt 1

**Prompt used:**
> "Give me a beginner-friendly overview of the Go programming language. What is it used for and why should I learn it?"

**AI Response Summary:**
The AI explained Go's origins at Google, its key features (static typing, garbage collection, concurrency with goroutines), and common use cases in cloud/backend development. It also compared Go to Python for performance.

**Helpfulness Evaluation:** ✅ Very helpful. Gave a clear, structured overview that helped frame the technology section of this toolkit.

---

### Prompt 2

**Prompt used:**
> "Give me step-by-step instructions to install Go on Ubuntu Linux and verify the installation."

**AI Response Summary:**
The AI provided the `apt install` commands, verification step (`go version`), and also mentioned configuring GOPATH. It included a note about using the official go.dev download for the latest version.

**Helpfulness Evaluation:** ✅ Excellent. Commands worked as described. The note about GOPATH was a bonus I had not considered.

---

### Prompt 3

**Prompt used:**
> "Write a commented Hello World program in Go and explain each line for a complete beginner."

**AI Response Summary:**
The AI wrote the `package/import/func main` structure with inline comments explaining package declaration, the import statement, and `fmt.Println`. It also explained how to run with `go run`.

**Helpfulness Evaluation:** ✅ Excellent. The line-by-line comments were directly used in Example A of this toolkit.

---

### Prompt 4

**Prompt used:**
> "How do I build a simple HTTP server in Go using only the standard library? Show me the minimal working code with comments."

**AI Response Summary:**
The AI produced the `net/http` example with `HandleFunc` and `ListenAndServe`, explained the `http.ResponseWriter` and `http.Request` parameters, and showed how to test it with curl and a browser.

**Helpfulness Evaluation:** ✅ Very helpful. Introduced me to the `net/http` package which is more powerful than expected for a standard library.

---

### Prompt 5

**Prompt used:**
> "What are the most common errors beginners make when learning Go and how do I fix them?"

**AI Response Summary:**
The AI listed: unused imports (compile error), unused variables (compile error), missing `package main`, incorrect GOPATH, and nil pointer dereferences. It gave short fix explanations for each.

**Helpfulness Evaluation:** ✅ Very helpful. Directly informed Section 7 of this toolkit.

---

## 7. Common Issues & Fixes

### Error: `command not found: go`

**Cause:** Go is not installed or not on PATH.

**Fix:** Re-run the installation. On Linux, add the following to `~/.bashrc` and run `source ~/.bashrc`:
```bash
export PATH=$PATH:/usr/local/go/bin
```

**Reference:** https://go.dev/doc/install

---

### Error: `imported and not used: "fmt"`

**Cause:** Go will not compile if you import a package but never use it.

**Fix:** Remove the unused import. This is a compile-time error, not a warning.

**Reference:** https://go.dev/doc/faq#unused_variable_and_import

---

### Error: `declared but not used: x`

**Cause:** Go requires all declared variables to be used.

**Fix:** Use the variable or remove the declaration. If intentionally unused, use `_` as the variable name.

**Reference:** https://stackoverflow.com/questions/22045841/declared-and-not-used

---

### Error: `go: go.mod file not found`

**Cause:** Running `go run` outside a module directory.

**Fix:** Run `go mod init <module-name>` in your project directory first.

**Reference:** https://go.dev/ref/mod

---

### Error: `listen tcp :8080: bind: address already in use`

**Cause:** Another process is already using port 8080.

**Fix:** Find and kill the process, or change the port in your code:
```bash
lsof -i :8080
kill <PID>
# OR change ":8080" to ":9090" in your server.go
```

**Reference:** https://stackoverflow.com/questions/4421633

---

## 8. References

### Official Documentation
- Go Official Website: https://go.dev
- Go Installation Guide: https://go.dev/doc/install
- A Tour of Go (interactive tutorial): https://go.dev/tour/
- Go Standard Library Docs: https://pkg.go.dev/std
- Effective Go: https://go.dev/doc/effective_go
- Go Modules Reference: https://go.dev/ref/mod

### Video Tutorials
- "Go in 100 Seconds" — Fireship on YouTube: https://youtu.be/446E-r0rXHI
- "Golang Tutorial for Beginners" — TechWorld with Nana: https://youtu.be/yyUHQIec83I
- "Build a REST API with Go" — Traversy Media: https://youtu.be/SonwZ6MF5BE

### Helpful Blog Posts & Courses
- **Go by Example:** https://gobyexample.com — Short, runnable code examples for every Go concept.
- **FreeCodeCamp Go Tutorial:** https://www.freecodecamp.org/news/go-beginners-handbook/
- **DigitalOcean Go Series:** https://www.digitalocean.com/community/tutorial-series/how-to-code-in-go

### Community
- Go Forum: https://forum.golangbridge.org
- Go on Stack Overflow: https://stackoverflow.com/questions/tagged/go
- r/golang subreddit: https://reddit.com/r/golang

---

*Moringa School Capstone | Getting Started with Go | February 2026*

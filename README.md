# HTTP Parser and Server (From Scratch)

## 📌 Overview
This project is a **low-level implementation of an HTTP parser and HTTP server built completely from scratch**, without relying on any built-in HTTP libraries or web frameworks.

The goal of this project is to **deeply understand how HTTP works under the hood**, including request parsing, protocol structure, socket communication, and response handling.

This project is educational, protocol-focused, and intentionally minimalistic.

---

## 🎯 Objectives
- Understand the **HTTP/1.1 protocol** at a fundamental level
- Manually parse raw HTTP requests
- Build an HTTP server using **low-level socket programming**
- Handle client-server communication without abstractions
- Learn how web servers work internally

---

## 🚫 What This Project Does NOT Use
This project intentionally avoids:
- Built-in HTTP libraries (e.g. `http`, `requests`, `express`, etc.)
- Web frameworks
- Third-party parsing tools

Only **basic system and networking primitives** are used.

---

## ⚙️ Features
- TCP socket-based HTTP server
- Manual parsing of:
  - Request line (method, path, version)
  - Headers
  - Body (basic support)
- Supports common HTTP methods:
  - `GET`
  - `POST`
- Generates valid HTTP responses
- Handles multiple client requests sequentially
- Clear separation between parsing logic and server logic

---

## 🧠 How It Works (High-Level)
1. Server opens a TCP socket and listens on a specified port
2. Client sends a raw HTTP request
3. Server reads raw bytes from the socket
4. HTTP parser:
   - Splits request into lines
   - Extracts method, path, headers, and body
5. Server processes the request
6. Server sends a properly formatted HTTP response
7. Connection is closed or reused (depending on implementation)

---

## 📂 Project Structure
├── src/
│   ├── server/        # Low-level TCP socket server implementation
│   ├── parser/        # HTTP request parsing (request line, headers, body)
│   ├── response/      # HTTP response creation and formatting
│   └── utils/         # Shared helper and utility functions
├── tests/             # Test cases for parser and server components
├── docs/              # HTTP protocol notes and technical references
├── README.md          # Project documentation
└── LICENSE            # License information


---

## 🚀 Getting Started

### Prerequisites
- Basic understanding of networking concepts
- A supported operating system (Linux, macOS, or Windows)
- Compiler or interpreter for the chosen programming language

### Clone the Repository

---

```bash
git clone https://github.com/your-username/http-parser-server-from-scratch.git
cd http-parser-server-from-scratch

---

### Run the Server

# Example command (adjust based on implementation)
./run_server


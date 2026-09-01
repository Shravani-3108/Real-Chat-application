# 💬 SyncChat – Real-Time Messaging Application

## 📌 Project Overview

**SyncChat** is a real-time messaging application built using **Java, Spring Boot, WebSockets, and Thymeleaf**.

The application enables multiple users to communicate through a real-time messaging system using **bidirectional WebSocket communication**. Unlike traditional HTTP request-response communication, WebSockets maintain a persistent connection between the client and server, allowing messages and other events to be delivered with low latency.

The project demonstrates the implementation of **real-time communication, event-driven message handling, concurrent client interactions, and server-side message synchronization**.

---

## ✨ Key Features

* 💬 Real-time multi-client messaging
* 🔌 Bidirectional communication using WebSockets
* ⚡ Low-latency message delivery
* 👥 Support for multiple connected clients
* 🔄 Real-time message synchronization
* 🧩 Event-driven communication
* 🌐 Server-side message broadcasting
* 🖥️ Web-based chat interface using Thymeleaf
* ⚙️ Spring Boot backend
* 🛡️ Structured and modular backend architecture

---

## 🏗️ System Architecture

```text
                         SyncChat
                            │
                            ▼
                  ┌───────────────────┐
                  │   Client Browser  │
                  │    Thymeleaf UI   │
                  └─────────┬─────────┘
                            │
                       WebSocket
                       Connection
                            │
                            ▼
                  ┌───────────────────┐
                  │    Spring Boot    │
                  │     Backend       │
                  └─────────┬─────────┘
                            │
                  ┌─────────┴─────────┐
                  │                   │
                  ▼                   ▼
          WebSocket Handler      Message Service
                  │                   │
                  └─────────┬─────────┘
                            │
                            ▼
                  Connected Clients
```

---

## 🔌 Why WebSockets?

Traditional HTTP communication follows a **request-response model**, where the client sends a request and the server responds.

For a real-time chat application, continuously polling the server for new messages can create unnecessary network requests and introduce latency.

SyncChat uses **WebSockets** because they provide a persistent, bidirectional communication channel.

```text
HTTP

Client ───── Request ─────> Server
Client <──── Response ───── Server

New message?
Client ───── Request ─────> Server
Client <──── Response ───── Server


WebSocket

Client ═══════════════════ Server
          Persistent
          Connection

Client ───── Message ─────> Server
Client <──── Message ───── Server
Server ──── Event ────────> Client
```

### Advantages of WebSockets for SyncChat

* Real-time message delivery
* Bidirectional communication
* Persistent connection
* Lower communication overhead for frequent events
* Server can push messages directly to clients
* Suitable for multi-user real-time applications

---

## ⚙️ How SyncChat Works

### 1️⃣ Client Connection

When a user opens SyncChat, the client establishes a WebSocket connection with the Spring Boot server.

```text
Client
   │
   │ WebSocket Handshake
   ▼
Spring Boot Server
   │
   │ Connection Established
   ▼
Persistent WebSocket Connection
```

---

### 2️⃣ Sending a Message

When a user sends a message, the message is transmitted through the established WebSocket connection.

```text
User A
  │
  │ Message
  ▼
WebSocket Connection
  │
  ▼
Spring Boot Server
  │
  │ Process Event
  ▼
Connected Clients
  │
  ├──────────────► User A
  │
  └──────────────► User B
```

The server processes the incoming event and distributes the message to the appropriate connected clients.

---

### 3️⃣ Real-Time Synchronization

Because the WebSocket connection remains active, connected clients can receive new messages without repeatedly sending HTTP requests.

This enables real-time synchronization between multiple users.

---

## 🧩 Backend Architecture

The application follows a modular Spring Boot architecture.

```text
┌─────────────────────────────┐
│       Client / Browser      │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│    WebSocket Configuration  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     WebSocket Handler       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Message Service       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     Connected Clients       │
└─────────────────────────────┘
```

### WebSocket Configuration

Configures the WebSocket endpoint and communication settings required for establishing client-server connections.

### WebSocket Handler

Receives and processes WebSocket messages and handles communication events.

### Message Service

Contains the application's message-processing logic and coordinates message delivery.

---

## 🔄 Communication Flow

```text
                    ┌──────────────┐
                    │    User A    │
                    └──────┬───────┘
                           │
                       WebSocket
                           │
                           ▼
                ┌────────────────────┐
                │    Spring Boot     │
                │      Server        │
                └─────────┬──────────┘
                          │
                    Message Event
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
        ┌──────────┐            ┌──────────┐
        │  User A  │            │  User B  │
        └──────────┘            └──────────┘
```

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* Spring WebSocket
* WebSocket API

### Frontend

* Thymeleaf
* HTML5
* CSS3
* JavaScript

### Build Tool

* Maven

### Development Tools

* IntelliJ IDEA
* Git
* GitHub
* Postman

---

## 📂 Project Structure

```text
SyncChat/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── syncchat/
│   │   │           ├── config/
│   │   │           ├── controller/
│   │   │           ├── service/
│   │   │           ├── websocket/
│   │   │           └── model/
│   │   │
│   │   └── resources/
│   │       ├── templates/
│   │       ├── static/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

> Update the package and folder names above if your actual repository structure is different.

---

## 🚀 Installation & Setup

### Prerequisites

Make sure the following are installed:

* Java 17 or higher
* Maven
* Git
* IntelliJ IDEA or another Java IDE

---

### 1️⃣ Clone the Repository

```bash
git clone <repository-url>
cd SyncChat
```

---

### 2️⃣ Build the Application

```bash
mvn clean install
```

---

### 3️⃣ Run the Application

```bash
mvn spring-boot:run
```

Alternatively, run the main Spring Boot application class from IntelliJ IDEA.

---

### 4️⃣ Open the Application

Open the application in your browser using the configured Spring Boot server URL.

Example:

```text
http://localhost:8080
```

---

## 🔌 WebSocket Communication

SyncChat uses WebSockets to maintain a persistent connection between the client and server.

The general communication flow is:

```text
Client
   │
   │ Connect
   ▼
WebSocket Endpoint
   │
   ▼
Spring Boot WebSocket Handler
   │
   │ Message Event
   ▼
Message Processing
   │
   ▼
Broadcast / Delivery
   │
   ▼
Connected Clients
```

---

## 🌐 HTTP vs WebSocket in SyncChat

SyncChat can use HTTP and WebSocket communication for different purposes.

| Communication                | HTTP                    | WebSocket          |
| ---------------------------- | ----------------------- | ------------------ |
| Communication model          | Request / Response      | Bidirectional      |
| Connection                   | Typically request-based | Persistent         |
| Server push                  | Not native              | Supported          |
| Real-time messaging          | Less suitable           | Highly suitable    |
| Overhead for frequent events | Higher                  | Lower              |
| Main use in SyncChat         | Page/API operations     | Real-time messages |

### Why WebSocket?

WebSocket was selected specifically for **real-time communication**, where the server needs to deliver new messages to connected clients immediately.

HTTP remains suitable for traditional request-response operations, while WebSocket handles real-time events.

---

## ⚡ Handling Multiple Clients

SyncChat is designed to support communication between multiple simultaneously connected clients.

Conceptually:

```text
                    Spring Boot
                        Server
                          │
            ┌─────────────┼─────────────┐
            │             │             │
            ▼             ▼             ▼
         Client A      Client B      Client C
```

When an event is received, the server processes it and sends the appropriate update to connected clients.

This event-driven approach allows multiple users to participate in real-time communication.

---

## 🧠 Key Technical Concepts

This project demonstrates practical implementation of:

* WebSocket communication
* Bidirectional communication
* Client-server architecture
* Event-driven architecture
* Real-time messaging
* Concurrent client communication
* Spring Boot
* Dependency Injection
* WebSocket handlers
* HTTP vs WebSocket communication
* Server-side event processing
* Multi-client synchronization

---

## 🎯 Design Decisions

### Why Spring Boot?

Spring Boot simplifies backend development by providing:

* Dependency Injection
* Embedded server
* Auto-configuration
* Modular application structure
* Easy integration with Spring WebSocket

### Why WebSockets?

WebSockets are better suited for SyncChat because the application requires:

* Real-time communication
* Low-latency message delivery
* Bidirectional communication
* Server-initiated updates
* Persistent connections

### Why Thymeleaf?

Thymeleaf was used to provide a server-integrated web interface while keeping the initial application architecture simple.

The frontend can later be migrated to a dedicated React application.

---

## 🔮 Future Enhancements

The project can be extended into a more complete full-stack messaging platform.

### Frontend

* React.js frontend
* Responsive chat interface
* User dashboard
* Chat sidebar
* Profile management
* Message search

### Real-Time Features

* 👤 Online/offline status
* ✍️ Typing indicators
* ✓ Message delivery status
* ✓ Read receipts
* 👥 Group conversations
* 🔔 Real-time notifications

### Authentication & Security

* Spring Security
* JWT-based authentication
* Role-based authorization
* Secure WebSocket authentication

### Media Sharing

* Profile image upload
* Image messages
* File sharing
* Cloud storage integration

### Database

* PostgreSQL
* Persistent chat history
* User and conversation management
* Message indexing

---

## 🤖 Planned AI Features

SyncChat can be extended with AI capabilities to provide intelligent assistance within conversations.

### 1. AI Conversation Summarization

Users can generate concise summaries of long conversations.

```text
Long Conversation
       ↓
     AI Model
       ↓
Conversation Summary
```

Example:

```text
📌 Discussion Summary

• Project deadline: Friday
• Backend task assigned to Rahul
• UI task assigned to Priya
• PostgreSQL selected as database
• Deployment discussion pending
```

---

### 2. Smart Reply

The AI system can generate context-aware reply suggestions.

```text
Message Received
       ↓
    AI Model
       ↓
Suggested Replies
```

Example:

```text
"Can you send me the database schema?"

[Sure, I'll send it.]
[Yes, I'll share it shortly.]
[Give me a few minutes.]
```

---

### 3. Semantic Message Search

Instead of searching only for exact keywords, users can search conversations using natural language.

Example:

```text
User:
"What did we decide about the database?"

        ↓

Semantic Retrieval

        ↓

Relevant Messages

        ↓

AI-generated Answer
```

This can be implemented using **embeddings and vector similarity search**.

---

## 🧠 Planned AI/RAG Architecture

A future version of SyncChat can incorporate a Retrieval-Augmented Generation pipeline.

```text
              Chat Messages
                    │
                    ▼
             Text Processing
                    │
                    ▼
              Embedding Model
                    │
                    ▼
             Vector Database
                    │
                    ▼
          Semantic Similarity Search
                    │
                    ▼
             Relevant Messages
                    │
                    ▼
                  LLM
                    │
                    ▼
          Context-Aware Response
```

This would allow the AI assistant to answer questions using the user's relevant conversation history rather than relying only on the model's general knowledge.

---



## 🎯 Learning Outcomes

Through the development of SyncChat, I gained practical experience in:

* Building real-time applications using Spring Boot.
* Implementing WebSocket-based communication.
* Understanding persistent client-server connections.
* Designing event-driven communication.
* Handling multiple connected clients.
* Understanding HTTP and WebSocket communication models.
* Structuring Spring Boot applications into modular components.
* Developing server-side message handling logic.
* Working with Java and Spring Boot.
* Using Maven for project management.
* Using Git and GitHub for version control.

---

## 🔮 Future Scope

SyncChat can evolve from a basic real-time messaging application into a **full-stack AI-powered communication platform** by integrating:

* React.js
* PostgreSQL
* Spring Security
* JWT authentication
* Redis
* Cloud storage
* AI-powered conversation summaries
* Smart replies
* Semantic message search
* RAG-based conversational assistance

The long-term goal is to provide a scalable messaging platform that combines **real-time communication with intelligent AI-assisted collaboration**.

---


## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

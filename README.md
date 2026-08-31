# Tip4Serv MCP Server — Manage Your Store with AI

**Connect ChatGPT, Claude, Cursor, VS Code and other MCP-compatible AI clients to your Tip4Serv store.**

The official **Tip4Serv MCP Server** brings AI-powered and agentic commerce workflows to Tip4Serv through the **Model Context Protocol (MCP)**.

Manage your store, retrieve customers, analyze data, manage subscriptions, create gift cards and perform authorized store operations simply by talking to your AI assistant.

> **"Summarize my store."**
> **"Who are my two best customers?"**
> **"Create a €50 gift card."**
> **"Show me more details about my best customers."**

No local server to install. No API integration to build.

**Connect your AI assistant → authorize your Tip4Serv account → start managing your store with natural language.**

🌐 **[Tip4Serv](https://tip4serv.com)**
📚 **[Tip4Serv API Documentation](https://tip4serv.gitbook.io/tip4serv-api)**
🔌 **[MCP Endpoint](https://mcp.tip4serv.com)**
📦 **Official MCP Registry:** `com.tip4serv/mcp-server`

---

## 🤖 What is Tip4Serv MCP?

**Tip4Serv MCP** is a remote Model Context Protocol server that allows compatible AI assistants and AI agents to securely interact with your Tip4Serv store.

Instead of manually navigating your dashboard or writing API integrations, you can ask your AI assistant to perform supported Tip4Serv operations using natural language.

For example:

```text
"Summarize my store."

"Who are my best customers?"

"Get more information about these customers."

"Create a gift card."

"Show me my subscriptions."

"Read my store configuration."
```

Your AI client determines which Tip4Serv MCP tools are needed to complete the request while remaining restricted to the **permissions you explicitly authorize**.

---

## ✨ Why Use Tip4Serv MCP?

MCP gives AI assistants controlled access to Tip4Serv functionality without requiring you to build a custom API integration.

It's especially useful if:

* 🤖 You want to **manage your Tip4Serv store with AI**
* 🛒 You want to automate e-commerce or store-management tasks
* 💬 You want to interact with your store using natural language
* ⚡ You need quick automations without building custom tooling
* 👨‍💻 You want an AI coding assistant to interact with Tip4Serv while building a custom storefront
* 🎨 You want to build a custom website but have limited coding experience
* 🔌 You are building your own MCP-compatible application or AI agent

---

## 🧠 AI-Powered Commerce

Tip4Serv MCP turns your AI assistant into an interface for your commerce operations.

Instead of:

```text
Dashboard → Customers → Search → Filter → Customer → Details
```

You can ask:

```text
"Who are my two best customers and show me more details about them?"
```

Instead of manually navigating multiple pages, the AI can select the appropriate authorized MCP tools and retrieve the information needed to answer your request.

This opens the door to **AI-assisted commerce**, store management and automation using Tip4Serv as the commerce infrastructure.

---

## 🚀 Quick Start

Tip4Serv MCP is a **remote MCP server**.

You don't need to clone this repository, run Node.js, manage a server or expose your Tip4Serv API key.

### MCP Endpoint

```text
https://mcp.tip4serv.com
```

### Authentication

```text
OAuth 2.0
```

### Setup

1. Open your MCP-compatible AI client.
2. Add a new remote HTTP MCP server.
3. Enter:

```text
https://mcp.tip4serv.com
```

4. Start the authentication process.
5. Sign in to your Tip4Serv account.
6. Review the requested permissions.
7. Grant only the permissions you need.
8. Start talking to your Tip4Serv store.

Try:

```text
"Summarize my Tip4Serv store."
```

That's it.

---

## 🔌 Compatible MCP Clients

Tip4Serv MCP can be used with MCP-compatible clients supporting the required remote server and authentication flow.

Examples include:

* **ChatGPT**
* **Claude Code**
* **Cursor**
* **VS Code**
* **Custom MCP clients**
* **AI agents supporting MCP**

Client capabilities and MCP support can evolve over time, so refer to your client's documentation for its current remote MCP setup procedure.

---

# 💬 Examples

Here are real examples of using AI to interact with a Tip4Serv store.

## Summarize My Store

Ask your AI assistant:

```text
"Summarize my store."
```

![Summarize my store](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252FpfTnGt19fo9AYejvGdhq%252FChatGPT_a1pcVxpWHP.png%3Falt%3Dmedia%26token%3Dd1054208-d14c-40bd-bad7-2012ecb5fc35\&width=768\&dpr=1\&quality=100\&sign=4f8ef730\&sv=2)

---

## Create a Coupon Code

Ask:

```text
"Create a 50$ coupon code."
```

![Create a giftcard](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252FngvrYMvFPmjG3G03gwiC%252FChatGPT_QZAHehOJOH.png%3Falt%3Dmedia%26token%3D9df36265-bb14-4f14-ad1c-4375d331a243\&width=768\&dpr=1\&quality=100\&sign=ebe56b6\&sv=2)

---

## Find Your Best Customers

Ask:

```text
"Who are my two best customers?"
```

![Who are my two best customers](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252F3v3i5Ipk8xYUNnsHS7Oi%252Fbbdadd3273d5a9ee3792101918427cd9.png%3Falt%3Dmedia%26token%3Da346219a-6119-4c66-afcf-77e78f978bc1\&width=768\&dpr=1\&quality=100\&sign=d3312f52\&sv=2)

Then continue the conversation naturally:

```text
"Get more details about these two customers."
```

![Get more details about my two best customers](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252FQXiAMSuPhJfl6JGUXg0m%252Ffe5bac3c058a9948e9ace25b1038e1db.png%3Falt%3Dmedia%26token%3D11676e39-0943-4036-ae77-6594349e4620\&width=768\&dpr=1\&quality=100\&sign=eaffd3e5\&sv=2)

This is where MCP becomes particularly powerful: you can continue the conversation instead of manually performing each operation yourself.

---

# 🔐 Permission-Based Access

Tip4Serv MCP uses **OAuth 2.0 authorization**.

When connecting an MCP client, you choose which permissions the client is allowed to use.

This means an AI assistant doesn't automatically receive unrestricted access to your Tip4Serv account.

Access depends on the permissions you explicitly authorize.

```text
AI Client
    │
    ▼
Tip4Serv MCP
    │
    ▼
OAuth Authorization
    │
    ▼
You approve permissions
    │
    ▼
Authorized MCP Tools
    │
    ▼
Your Tip4Serv Store
```

---

# 🚨 Security — Grant the Minimum Permissions Required

## AI systems can make mistakes.

AI systems and LLM-powered applications can be vulnerable to **prompt injection**, malicious instructions and unexpected behavior.

When you authorize an MCP client, you are giving an automated system permission to perform operations on your behalf.

For this reason, you should follow the **principle of least privilege**.

### Always:

* Grant only the permissions required for your specific use case
* Review permissions carefully during OAuth authorization
* Prefer read-only permissions when write access isn't necessary
* Revoke MCP authorizations you no longer use
* Review important actions before execution when your client supports confirmations
* Keep destructive or sensitive permissions disabled unless they are genuinely required

### Avoid:

* Granting full administrative permissions by default
* Giving write permissions when you only need analytics or store information
* Allowing untrusted content to instruct an AI agent with sensitive permissions
* Connecting unknown or untrusted MCP clients to your Tip4Serv account

Incorrectly configured permissions could potentially result in actions such as:

* Unintended subscription changes
* Modification of store settings
* Unwanted administrative operations
* Exposure of information accessible through the authorized scopes

**You remain responsible for the permissions you authorize and the actions performed using those permissions.**

Learn more about prompt injection:

https://en.wikipedia.org/wiki/Prompt_injection

---

# 🛠️ Custom MCP Client Integration

Developers can connect their own MCP-compatible clients and AI agents to Tip4Serv.

## Server

```text
https://mcp.tip4serv.com
```

## Authentication

```text
OAuth 2.0
```

## Authorization

Permissions are selected during the Tip4Serv OAuth authorization flow.

## Connection Flow

```text
Your AI Application
        │
        ▼
Register Tip4Serv
as Remote MCP Server
        │
        ▼
https://mcp.tip4serv.com
        │
        ▼
OAuth Authentication
        │
        ▼
Tip4Serv Authorization
        │
        ▼
User Selects Permissions
        │
        ▼
Authorized MCP Session
        │
        ▼
Tip4Serv Tools
```

Typical integration flow:

1. Register `https://mcp.tip4serv.com` as a remote HTTP MCP server.
2. Initiate OAuth authentication.
3. Redirect the user to Tip4Serv authorization.
4. Let the user review and select permissions.
5. Complete the authorization flow.
6. Allow the AI client to discover the Tip4Serv MCP tools available under those permissions.
7. Use those tools as part of your AI workflows.

---

# 🧩 Tip4Serv for AI & Developers

Tip4Serv can be integrated in different ways depending on what you're building.

## 🖥️ Dashboard

Manage your store manually through the Tip4Serv interface.

👉 https://tip4serv.com/login

## 🔌 API

Build your own storefront, application or integration using the Tip4Serv API.

👉 https://tip4serv.gitbook.io/tip4serv-api

## 🤖 MCP

Allow AI assistants and AI agents to interact with Tip4Serv through natural language and Model Context Protocol tools.

👉 https://mcp.tip4serv.com

Together, these provide multiple ways to build and operate on top of Tip4Serv:

```text
                  TIP4SERV
                     │
       ┌─────────────┼─────────────┐
       │             │             │
       ▼             ▼             ▼
   Dashboard         API           MCP
       │             │             │
       ▼             ▼             ▼
    Humans      Applications    AI Agents
                  & Custom      & Assistants
                 Storefronts
```

---

# 🎨 Build a Custom Storefront

Want complete control over your storefront design?

Tip4Serv also provides an open-source **Next.js e-commerce storefront starter** demonstrating a complete Tip4Serv API integration.

### Duster — Tip4Serv Next.js Storefront

https://github.com/Tip4Serv/nextjs-ecommerce-storefront-tip4serv

Use Duster as a starting point, customize the frontend yourself or use an AI coding assistant to redesign it while Tip4Serv handles the commerce infrastructure.

This makes it possible to combine:

```text
Tip4Serv API → Custom Storefront

Tip4Serv MCP → AI Store Management

Tip4Serv → Commerce Infrastructure
```

---

# 📦 Official MCP Registry

Tip4Serv MCP is published on the **Official Model Context Protocol Registry**.

**Registry ID:** `com.tip4serv/mcp-server`

👉 **[Official MCP Registry](https://registry.modelcontextprotocol.io/)**

Tip4Serv is provided as a **remote MCP server**:

* ✅ No local installation required
* ✅ No local server to maintain
* ✅ No Tip4Serv API key copied into your AI client
* ✅ OAuth 2.0 authentication
* ✅ Permission-based authorization
* ✅ Compatible with supported remote MCP clients

### MCP Endpoint

```text
https://mcp.tip4serv.com
```

---

# 🌐 About Tip4Serv

**Tip4Serv is a commerce and monetization platform for gaming communities, digital products and online memberships.**

Tip4Serv provides the infrastructure needed to sell online while giving developers multiple ways to build on top of the platform.

Use the dashboard to manage your store manually, the **Tip4Serv API** to build custom applications and storefronts, or the **Tip4Serv MCP Server** to connect AI assistants and AI agents.

🌐 **[Tip4Serv](https://tip4serv.com)**
📚 **[API Documentation](https://tip4serv.gitbook.io/tip4serv-api)**
🤖 **[MCP Server](https://mcp.tip4serv.com)**

---

# ⭐ Support the Project

If you find the Tip4Serv MCP integration useful, consider giving this repository a **GitHub Star**.

It helps other developers, store owners and MCP users discover the project.

---

# 💬 Support

Need help connecting Tip4Serv MCP?

* 💬 **Discord:** https://tip4serv.com/discord
* 📧 **Email:** [contact@tip4serv.com](mailto:contact@tip4serv.com)
* 🌐 **Website:** https://tip4serv.com
* 📚 **API Documentation:** https://tip4serv.gitbook.io/tip4serv-api

---

**Tip4Serv MCP Server — AI-powered commerce through the Model Context Protocol.**

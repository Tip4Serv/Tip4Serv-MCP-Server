# Manage your store from ChatGPT — MCP

🤖 **Using Tip4Serv MCP**

---

## Overview

The **Tip4Serv MCP (Model Context Protocol)** allows AI clients to securely interact with your Tip4Serv store through controlled, permission-based access.

MCPs are a perfect fit if you fall into one of the following categories:

- You want to build a custom website for your store, but you don’t know how to code.
- You want to automate tasks around your store, but you don’t know how to code.
- You need quick automations, very fast.
- You want to manage your store directly from your chatbot.

MCP enables AI tools such as **Cursor**, **VS Code**, **ChatGPT**, **Claude Code**, or custom MCP clients to call Tip4Serv actions on your behalf — for example:

- Retrieving customers  
- Managing subscriptions  
- Reading store configuration  
- Performing administrative operations (based on granted permissions)

---

## MCP Endpoint

The MCP endpoint exposed by Tip4Serv is:
https://mcp.tip4serv.com

Unlike traditional APIs, MCP is designed for **AI-driven workflows**, where a large language model (LLM) decides *when* and *how* to call actions based on user prompts — **within the limits of the permissions you explicitly approve**.

Here is an example of what you can do with an MCP:

> *(examples / screenshots can be added here)*

---

## 🚨 Security Warning — Read Carefully

### IMPORTANT — LIMIT PERMISSIONS TO THE STRICT MINIMUM

AI systems are still vulnerable to **prompt injection attacks** and unexpected behavior.

Learn more about prompt injection:  
https://en.wikipedia.org/wiki/Prompt_injection

When connecting Tip4Serv MCP to any AI client, you are delegating **operational power to an automated system**.

Granting excessive permissions can lead to **severe and irreversible consequences**.

### ⚠️ Potential Risks of Misconfigured Permissions

- Unsubscription of your entire customer base  
- Massive data flooding or unintended data exposure  
- Modification of critical store settings  
- Automated destructive actions triggered by malicious or poorly written prompts  

### ✅ Best Practices

- Always grant **only the permissions strictly required** for your use case  
- Avoid using **full admin scopes** unless absolutely necessary  
- Regularly review and revoke unused MCP authorizations  
- Never connect MCP to untrusted prompts or third-party instructions  

👉 **You are fully responsible for the permissions you approve.**

---

## Setting up the MCP Client

Tip4Serv MCP can be used with multiple MCP-compatible clients, including:

- ChatGPT  
- Claude Code  
- VS Code  
- Cursor  
- Custom MCP Clients  

---

## Custom MCP Client Configuration

If you are building your own MCP-compatible client, use the following configuration:

### Configuration

**MCP Endpoint**

https://mcp.tip4serv.com

**Authentication**

OAuth 2.0

**Permissions**

Selected during authorization redirect

### Flow

1. Register Tip4Serv MCP as an HTTP MCP server  
2. Initiate OAuth authentication  
3. Redirect the user to the Tip4Serv authorization page  
4. User selects permissions  
5. MCP client receives authorized context  

---

## Examples

Here are a couple of screenshots & prompts you can take inspiration from to manage your store:


![Summarize my store](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252FpfTnGt19fo9AYejvGdhq%252FChatGPT_a1pcVxpWHP.png%3Falt%3Dmedia%26token%3Dd1054208-d14c-40bd-bad7-2012ecb5fc35&width=768&dpr=1&quality=100&sign=4f8ef730&sv=2)

![Create a giftcard](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252FngvrYMvFPmjG3G03gwiC%252FChatGPT_QZAHehOJOH.png%3Falt%3Dmedia%26token%3D9df36265-bb14-4f14-ad1c-4375d331a243&width=768&dpr=1&quality=100&sign=ebe56b6&sv=2)

![Who are my two best customers](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252F3v3i5Ipk8xYUNnsHS7Oi%252Fbbdadd3273d5a9ee3792101918427cd9.png%3Falt%3Dmedia%26token%3Da346219a-6119-4c66-afcf-77e78f978bc1&width=768&dpr=1&quality=100&sign=d3312f52&sv=2)

![Get more details about my two best customers](https://tip4serv.gitbook.io/tip4serv-api/~gitbook/image?url=https%3A%2F%2F2041233550-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FBNeojEBzYfoVjtrs89cG%252Fuploads%252FQXiAMSuPhJfl6JGUXg0m%252Ffe5bac3c058a9948e9ace25b1038e1db.png%3Falt%3Dmedia%26token%3D11676e39-0943-4036-ae77-6594349e4620&width=768&dpr=1&quality=100&sign=eaffd3e5&sv=2)

---




## 🔹 Registry & Discovery

This MCP server is published on the official Model Context Protocol registry:

https://registry.modelcontextprotocol.io/servers/com.tip4serv/mcp-server

Tip4Serv MCP is published as a **remote MCP server** and can be discovered through MCP registries.

- No local installation required  
- No source code exposure  
- OAuth-secured remote access  

---

## Support

For technical questions, reach out to us:

- 💬 Discord: **https://tip4serv.com/discord**
- 📧 Email: **contact@tip4serv.com**

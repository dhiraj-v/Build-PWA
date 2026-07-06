# The Complete Web Fundamentals Reference
### Everything you must know to build a website or Progressive Web App — once, for good.

---

> **How to use this document:**
> Read it top to bottom once, slowly. Every concept appears *exactly when you need it* in the story of how a web app is built and visited. After that, use it as a lookup. You will not need another source.

---

## The One Diagram You Must Internalize

Before anything else, burn this into your head. This is the entire system.

```
YOU (Browser)
     |
     | types: https://myapp.com
     ↓
[ DNS ] — "Who is myapp.com?" → returns an IP address
     |
     ↓
[ CDN / Load Balancer ] — serves cached files fast, or routes to server
     |
     ↓
[ Web Server / Backend API ] — processes logic, talks to database
     |
     ↓
[ Database ] — stores and retrieves persistent data
     |
     ↑
Response travels all the way back to your browser
     |
     ↓
[ Browser renders HTML + CSS + JS ] — what you actually see
```

Every single concept in web development lives inside this diagram. The rest of this document is just zooming into each box.

---

## Part 1 — The Internet's Addressing System

### What is an IP Address?

Every machine on the internet has a numeric address, called an IP address. Think of it like a postal address for computers.

Example: `142.250.80.46`

The problem: humans can't remember numbers like that for every website.

### What is DNS? (Domain Name System)

DNS is the internet's phonebook. It translates human-readable names into IP addresses.

When you type `google.com`, your computer asks a DNS server: *"What IP address is this?"* The DNS server replies with a number, and your computer connects to that number.

**Mental model:** DNS is to the internet what Contacts is to your phone. You tap "Mum" — your phone finds the number — it dials. You never see the number.

### What is a Domain Name?

`myapp.com` is a domain name. You buy it from a registrar (like GoDaddy or Namecheap). Buying a domain is just buying the right to point that name to any IP address you choose.

- `myapp.com` → the root domain
- `www.myapp.com` → a subdomain (www is just a convention, not required)
- `api.myapp.com` → another subdomain, commonly used to separate the backend API

### What is HTTP / HTTPS?

HTTP (HyperText Transfer Protocol) is the language browsers and servers use to talk to each other. It defines how requests and responses are structured.

- **HTTP** = unencrypted. Anyone between you and the server can read it.
- **HTTPS** = HTTP + TLS encryption. The S stands for Secure. The padlock in your browser means HTTPS.

Every modern website must use HTTPS. Browsers flag HTTP sites as "Not Secure." HTTPS is not optional.

**How a request looks (simplified):**
```
GET /about          ← "Give me the /about page"
Host: myapp.com
```

**How a response looks (simplified):**
```
200 OK              ← "Here it is"
Content-Type: text/html

<html>...</html>
```

### HTTP Status Codes — the ones you must know

| Code | Meaning |
|------|---------|
| 200 | OK — success |
| 301 | Moved Permanently — redirect |
| 400 | Bad Request — you sent something wrong |
| 401 | Unauthorized — not logged in |
| 403 | Forbidden — logged in but not allowed |
| 404 | Not Found — that page/resource doesn't exist |
| 500 | Internal Server Error — the server broke |

---

## Part 2 — What a Website Actually Is

### The Three Languages of the Browser

A browser understands exactly three languages. Every website is made of these three, nothing else.

| Language | Role | Analogy |
|----------|------|---------|
| **HTML** | Structure and content | The skeleton and organs |
| **CSS** | Visual appearance | The skin and clothes |
| **JavaScript** | Behaviour and interactivity | The muscles and nervous system |

The browser is a program that reads these three languages and turns them into what you see on screen. That's it. Every framework, every tool, every library — it all compiles down to these three things in the end.

### What Happens When a Browser "Renders" a Page

1. Browser receives HTML from the server
2. It parses HTML → builds a tree of elements called the **DOM** (Document Object Model)
3. It parses CSS → figures out how to style each element
4. It executes JavaScript → which can modify the DOM dynamically
5. It paints pixels on your screen

The DOM is the live, in-memory representation of the page. JavaScript manipulates the DOM to make pages interactive without reloading.

### Static vs Dynamic Websites

**Static website:**
- The server sends the same files to every visitor
- No logic, no database, no personalisation
- Fast and cheap to host
- Good for: portfolios, landing pages, documentation

**Dynamic website:**
- The server generates a response based on who's asking, what they asked, what's in the database
- Requires a backend that runs code
- Good for: apps with user accounts, real-time data, personalised content

Most apps you want to build are dynamic.

---

## Part 3 — Frontend and Backend

### Frontend

The frontend is everything that runs **in the browser** — on the user's device.

It is made of HTML, CSS, and JavaScript. The frontend's job is:
- Display content
- Handle user interactions (clicks, form inputs)
- Communicate with the backend (fetch data, send data)
- Show the result to the user

The frontend has **no permanent memory** of its own. When you close the tab, it's gone. That's why there's a backend.

### Backend

The backend is code that runs **on a server** — a machine you control, not the user's device.

The backend's job is:
- Receive requests from the frontend
- Run business logic (e.g., "is this user allowed to see this?")
- Read/write from the database
- Return a response

The user never sees the backend directly. They only see what the frontend renders from the data the backend returned.

### Why This Separation Exists

- Security: you never expose your database or secret keys to the browser
- Scalability: many users share one backend
- Flexibility: one backend can serve a web app, a mobile app, and a third-party integration — all from the same API

---

## Part 4 — The Backend API

### What is an API?

API stands for Application Programming Interface. In web development, when people say "the API," they mean **a set of URLs your backend exposes that the frontend calls to get or send data.**

Think of an API as a menu at a restaurant:
- The menu lists what you can order (available endpoints)
- You place your order (send a request)
- The kitchen prepares it (backend logic runs)
- The waiter brings it back (response returns)

You don't go into the kitchen. You don't know how it's made. You just get the result.

### REST — The Standard Way to Design APIs

REST (Representational State Transfer) is a set of conventions for structuring URLs and requests. Almost every web API you encounter follows REST.

The conventions:

| Action | HTTP Method | Example URL |
|--------|-------------|-------------|
| Get all items | GET | `/api/articles` |
| Get one item | GET | `/api/articles/42` |
| Create an item | POST | `/api/articles` |
| Update an item | PUT/PATCH | `/api/articles/42` |
| Delete an item | DELETE | `/api/articles/42` |

The URL describes **what** (the resource). The HTTP method describes **what to do** with it.

### What is JSON?

JSON (JavaScript Object Notation) is the format APIs use to send data back and forth. It's just structured text.

```json
{
  "id": 42,
  "title": "My Article",
  "published": true
}
```

The frontend sends JSON. The backend receives JSON. The backend responds with JSON. That's the full data exchange.

### What is Authentication?

Authentication is how the backend knows who is making the request.

The most common modern approach: **tokens**.

1. User logs in with email + password
2. Backend verifies them and issues a **token** (a long string of characters)
3. The frontend stores this token
4. Every future request includes the token in its headers
5. The backend reads the token and knows who you are

The token is like a wristband at a concert. You prove yourself once at the door, wear the wristband, and can enter and exit freely after that.

---

## Part 5 — The Database

### What a Database Does

A database stores data **permanently**. Unlike the server's memory (which is lost when the server restarts), the database persists.

The backend reads from and writes to the database. The frontend never talks to the database directly. Ever.

### Two Types of Databases You Must Know

**Relational databases (SQL):**
- Data is stored in tables (like spreadsheets) with rows and columns
- Tables relate to each other (a User table and an Orders table, linked by user ID)
- Queried using SQL (Structured Query Language)
- Examples: PostgreSQL, MySQL, SQLite
- Use when: your data has clear structure and relationships

**Non-relational databases (NoSQL):**
- Data is stored as documents (like JSON objects), or key-value pairs
- More flexible structure — each record can have different fields
- Examples: MongoDB, Firebase Firestore, Redis
- Use when: your data is variable in structure, or you need extreme speed for simple lookups

For most web apps: **start with a relational database**. It forces structure, which is a feature.

---

## Part 6 — Servers and Hosting

### What is a Web Server?

A web server is software that listens for incoming HTTP requests and responds to them. It's running on a machine that's always on and connected to the internet.

When you host a website, you are putting your code on a machine running a web server, giving that machine a public IP address, and pointing your domain at that IP.

### Types of Hosting

| Type | What it means | When to use |
|------|---------------|-------------|
| **Shared hosting** | Your app shares a machine with others | Simple static sites only |
| **VPS (Virtual Private Server)** | Your own slice of a physical server, you manage it | Full control, moderate traffic |
| **Cloud platform** | AWS, Google Cloud, Azure — infinite machines on demand | Scalable production apps |
| **PaaS (Platform as a Service)** | Heroku, Render, Railway — they manage the server, you deploy code | Fastest path to production |
| **Static hosting** | Vercel, Netlify, GitHub Pages — serves static files globally | Frontend-only deployments |

Most beginners should use a **PaaS or static host**. You push code, they run it. No server management.

### What is a CDN? (Content Delivery Network)

A CDN is a network of servers distributed geographically around the world. It stores copies of your static files (images, CSS, JavaScript) and serves them from the server **closest to the user.**

**Why it matters:**
- A user in Tokyo hitting a server in New York = slow
- A user in Tokyo hitting a CDN node in Tokyo = fast

**What gets put on a CDN:** static, unchanging files — images, fonts, CSS, JavaScript bundles, videos.

**What does NOT go on a CDN:** dynamic responses that depend on the user, the database, or real-time logic.

**Mental model:** A CDN is like a chain of convenience stores. The main warehouse (your origin server) has everything. Convenience stores (CDN nodes) stock the popular items locally so people don't have to travel to the warehouse for every small thing.

Popular CDNs: Cloudflare, AWS CloudFront, Fastly.

---

## Part 7 — Architecture and MVC

### What is Software Architecture?

Architecture is the decision about **how to organise your code** — what goes where, and how the pieces talk to each other.

Bad architecture = spaghetti. Everything is tangled. Changing one thing breaks another. New features become nightmares.

Good architecture = clean separation. Each piece has one clear job. You know exactly where to look for any given behaviour.

### MVC — Model, View, Controller

MVC is the most foundational architecture pattern in web development. Almost every web framework is built around it, even when they don't say so explicitly.

**Three roles:**

**Model**
- Represents your data and business rules
- Talks to the database
- Has no knowledge of what the user sees
- Example: a `User` model that can find a user by ID, create a new user, validate a password

**View**
- Presents data to the user
- Has no business logic
- Takes data from the Controller and renders HTML/JSON
- Example: a user profile page template

**Controller**
- The traffic cop between Model and View
- Receives a request, asks the Model for data, passes it to the View, returns the response
- Example: receives `GET /users/42`, asks User model for user #42, passes result to profile template, returns HTML

**The flow:**
```
Request → Controller → Model (data) → Controller → View → Response
```

**Why this works:** each piece has one job. You can change the database (Model) without touching the View. You can redesign the UI (View) without touching the Model. The Controller is the only thing that coordinates them.

### Beyond MVC — Terms You'll Encounter

As apps grow, people layer more structure on top of MVC. You don't need these on day one, but you should recognise them:

- **Service layer:** business logic too complex for a Controller, extracted into service objects
- **Repository pattern:** abstracts database queries behind an interface (swappable databases)
- **Middleware:** code that runs between the request arriving and the Controller processing it — used for authentication, logging, rate limiting
- **Microservices vs Monolith:**
  - Monolith = one codebase, one deployment, everything together. Start here.
  - Microservices = many small independent services talking to each other. Only worth it at scale.

---

## Part 8 — Frontend Architecture and the Modern Stack

### How Modern Frontend Works

In older websites, the server generated full HTML pages for every request. Every click reloaded the page.

Modern apps work differently:

1. Server sends one minimal HTML file on first load
2. That file loads a JavaScript bundle
3. JavaScript takes over — it handles routing, renders components, fetches data from the API
4. Navigating feels instant because only data changes, not the whole page

This is called a **Single Page Application (SPA)**.

### Component-Based UI

Modern frontends are built from **components** — reusable, self-contained pieces of UI.

A button is a component. A navigation bar is a component made of smaller components. A whole page is a component made of sections made of components.

Components make UI predictable: each component manages its own appearance and behaviour. You compose them to build screens.

### What is a Framework?

A framework is pre-written code that gives you structure, conventions, and tools so you don't rebuild the same things from scratch.

Frontend frameworks (React, Vue, Angular, Svelte) all solve the same problems:
- Managing UI state (what does the app currently look like, what data is loaded)
- Efficiently updating the DOM when data changes
- Routing (changing what's displayed when the URL changes)

Backend frameworks (Express, Django, Rails, Laravel, Spring) solve:
- Routing HTTP requests to the right Controller
- Middleware pipelines
- Database connections and query building
- Session management

**A framework is a set of rules and tools, not magic.** Understanding the concepts comes first. The framework is just an implementation of those concepts.

### What is a Build Tool / Bundler?

You write code in many separate files. The browser needs one (or a few) optimised files. A bundler takes your many files, combines them, minifies them (removes spaces, shortens variable names), and produces optimised output for production.

Examples: Vite, Webpack, esbuild.

You mostly don't configure these manually at first — frameworks set them up for you.

---

## Part 9 — Progressive Web Apps (PWA)

### What is a PWA?

A Progressive Web App is a website that has been enhanced to behave like a native mobile/desktop app.

It is still a website — built with HTML, CSS, JavaScript. But it gains extra capabilities:

| Capability | What it means |
|------------|---------------|
| **Installable** | Users can add it to their home screen, it opens without a browser chrome |
| **Works offline** | Loads and functions even with no internet connection |
| **Push notifications** | Can send notifications like a native app |
| **Fast loading** | Aggressively caches assets for instant loads |
| **Responsive** | Works on any screen size |

### The Three Requirements for a PWA

To be recognised as a PWA (and be installable), your web app needs exactly three things:

**1. HTTPS**
PWAs require a secure context. No exceptions.

**2. A Web App Manifest**
A JSON file (`manifest.json`) that describes your app:
```json
{
  "name": "My App",
  "short_name": "MyApp",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "icons": [...]
}
```
This tells the browser: what to call the app, what icon to use, how to display it when installed.

**3. A Service Worker**
A Service Worker is a JavaScript file that runs in the background, **separate from the web page**, even when the page is closed.

It sits between your app and the network. It can:
- Cache files so the app loads offline
- Intercept network requests and serve cached responses
- Listen for push notifications

**Mental model:** A Service Worker is a proxy that lives on the user's device. Every network request from your app goes through it first. It decides: "Do I have this cached? Serve it immediately. Don't have it? Go fetch it from the network."

### PWA vs Native App

| Aspect | PWA | Native App |
|--------|-----|------------|
| Distribution | URL, no app store needed | App Store / Play Store |
| Installation | One tap from browser | Download and install |
| Access to device hardware | Limited (improving fast) | Full access |
| Development | One codebase for all platforms | Separate per platform (or use React Native etc.) |
| Updates | Instant — deploy to server, everyone gets it | Requires app store approval |

For most use cases today, a PWA is a serious and practical alternative to a native app.

---

## Part 10 — Security Fundamentals

You don't need to be a security expert. But you must not be ignorant of these.

### HTTPS Everywhere
Already covered. Non-negotiable.

### Never Trust Input
Every piece of data coming from the user is potentially malicious. Validate and sanitise everything on the server, not just in the browser.

### SQL Injection
If you construct database queries by concatenating user input as strings, an attacker can manipulate your query to access or destroy data. Use **parameterised queries** (your framework does this). Never concatenate user input into SQL strings.

### XSS (Cross-Site Scripting)
If you render user-submitted content directly into your HTML, an attacker can inject scripts that run in other users' browsers. Escape user content before rendering it. Again, frameworks handle this if you use them correctly.

### CORS (Cross-Origin Resource Sharing)
Browsers block frontend code from making API requests to a **different domain** unless the server explicitly allows it. If your frontend is on `myapp.com` and your API is on `api.myapp.com`, you must configure CORS headers on your API to allow requests from `myapp.com`. This is a server configuration, not something you fix in the browser.

### Environment Variables
Never put secret keys, database passwords, or API credentials in your code. Store them in **environment variables** — configuration that lives on the server, outside your codebase. If your code goes public (GitHub), secrets in code are immediately compromised.

---

## Part 11 — The Full Journey: Request to Response

Now we put it all together. Here is what happens, step by step, when a user opens your web app:

```
1. User types https://myapp.com in browser

2. DNS lookup
   Browser asks: "Who is myapp.com?"
   DNS responds: "It's at IP 203.45.12.8"

3. TCP connection + TLS handshake
   Browser connects to the server at that IP
   They negotiate encryption (HTTPS)

4. HTTP Request sent
   Browser: "GET / HTTP/1.1 Host: myapp.com"

5. CDN intercepts (if configured)
   CDN: "I have the homepage cached. Here it is."
   (or: "I don't have it, let me ask the origin server")

6. Origin server receives request
   Web server software (Nginx, Apache, etc.) receives it
   Routes it to your application

7. Your application handles it (MVC)
   Controller receives the request
   Maybe checks authentication (middleware)
   Asks Model for any needed data
   Model queries the database
   Database returns results
   Controller passes data to View
   View renders the HTML (or JSON for an API)

8. Response sent back
   200 OK
   HTML/JSON payload

9. Browser receives response
   Parses HTML → builds DOM
   Loads CSS → applies styles
   Loads JavaScript bundle (from CDN, fast)
   JavaScript runs → app becomes interactive

10. Service Worker activates (PWA)
    Caches key assets for next visit / offline use
    Registers for push notifications if permitted

11. User is now using your app
    Clicks trigger JavaScript
    JavaScript calls your API (backend)
    API queries database, returns JSON
    JavaScript updates the DOM
    User sees the result — no full page reload
```

This is the complete picture. Every concept in this document is one of these steps.

---

## Part 12 — The Build Checklist

When you start building a web app or PWA, here is the order of decisions:

### Phase 1 — Define
- [ ] What does this app do? (one sentence)
- [ ] Does it need user accounts? (if yes, you need a backend and database)
- [ ] Does it need persistent data? (if yes, you need a database)
- [ ] Is it content-only or interactive? (static vs dynamic)

### Phase 2 — Choose Your Stack
- [ ] Frontend: choose a framework (React, Vue, Svelte — or plain HTML/JS for simple sites)
- [ ] Backend: choose a framework (Express/Node, Django/Python, Rails/Ruby, Laravel/PHP — language is less important than consistency)
- [ ] Database: relational (PostgreSQL) for structured data; document (MongoDB/Firestore) for flexible data
- [ ] Hosting: PaaS like Render or Railway for backend; Vercel or Netlify for frontend

### Phase 3 — Build in This Order
1. Set up your project structure and version control (Git) first
2. Build the database schema (what data you need, how it's structured)
3. Build the backend API (endpoints the frontend will call)
4. Test the API directly (without a frontend yet — use a tool like Postman or curl)
5. Build the frontend (connects to the API you already know works)
6. Add authentication last (it's easier once the rest works)

### Phase 4 — Make It a PWA
- [ ] Ensure HTTPS (your host provides this)
- [ ] Create `manifest.json` with app name, icons, display mode
- [ ] Write (or generate) a Service Worker for caching strategy
- [ ] Test with browser dev tools → Application tab → Manifest + Service Workers
- [ ] Lighthouse audit in browser → score 90+ on PWA checklist

### Phase 5 — Before You Ship
- [ ] Environment variables for all secrets
- [ ] CORS configured correctly
- [ ] Input validation on all API endpoints
- [ ] HTTPS enforced (redirect HTTP → HTTPS)
- [ ] Error handling (your app doesn't crash and expose internals on bad input)

---

## Glossary — Terms Defined Once

| Term | What it is |
|------|-----------|
| **DOM** | The browser's live, in-memory tree of your HTML elements. JavaScript reads and modifies it. |
| **API** | A set of URLs your backend exposes for the frontend to call |
| **REST** | A convention for structuring those URLs and HTTP methods |
| **JSON** | The text format used to send data between frontend and backend |
| **CDN** | A global network of servers that serves your static files from the closest location |
| **DNS** | The system that translates domain names to IP addresses |
| **HTTPS** | HTTP with encryption. Required for everything. |
| **MVC** | Model (data), View (display), Controller (coordinator) — a code organisation pattern |
| **SPA** | Single Page Application — one HTML page, JavaScript handles all navigation |
| **Component** | A reusable piece of UI with its own structure, style, and behaviour |
| **Framework** | Pre-built structure and tools so you don't rebuild common patterns |
| **Bundler** | Tool that combines your many files into optimised output for the browser |
| **Service Worker** | JavaScript that runs in the background, enabling offline capability and caching |
| **Manifest** | A JSON file describing your PWA (name, icon, display mode) |
| **PWA** | A website enhanced to install and work like a native app |
| **CORS** | Browser security rule requiring servers to explicitly permit cross-origin requests |
| **Environment variable** | Server-side configuration for secrets (never in code) |
| **Token** | A string issued after login, included in future requests to prove identity |
| **Middleware** | Code that runs between a request arriving and the controller handling it |
| **PaaS** | Platform as a Service — hosting where you deploy code, they manage the server |
| **VPS** | Virtual Private Server — a machine you manage entirely |
| **SQL** | Language for querying relational databases |
| **ORM** | Object Relational Mapper — lets you query the database using your programming language instead of SQL |

---

*This document covers the complete foundation. It does not need to be updated — these are not trends, they are the underlying mechanics of the web. Frameworks change. These do not.*

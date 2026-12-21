# Hi, I'm Dmitrii 👋

I'm a **Senior Software Engineer** with 6+ years of experience building web applications, specializing in frontend architecture, performance engineering, and reliable client-server interactions.

My strongest expertise is in React and TypeScript. I also design and implement backend services with Node.js, NestJS, and PostgreSQL.

At T-Bank (Tinkoff), I built the frontend of a fintech platform from scratch and took responsibility for its architecture, performance, and continued development.

I'm particularly interested in how applications behave under concurrent updates, network failures, and increasing complexity. I explore these problems through implementation, automated testing, performance measurements, and technical writing.

[Portfolio](https://dmitriilobanov.com/) · [LinkedIn](https://www.linkedin.com/in/dmitrii-lobanov/) · [Medium](https://medium.com/@dmitriilobanov3) · [Email](mailto:dmitriilobanov3@gmail.com)

---

## Engineering experience

I spent four and a half years at T-Bank, progressing from Frontend Developer to Senior Frontend Developer and working on a fintech platform for partner marketing.

My responsibilities included architectural decisions, API design, implementation, production monitoring, and coordination with backend engineers, product managers, designers, and QA.

Some of the problems I worked on:

- **Application architecture** — designed and developed a React and TypeScript application supporting partner dashboards, analytics, document workflows, approval processes, and role-based access.
- **Performance engineering** — investigated production bottlenecks, optimized React rendering, improved state management, and reduced the cost of loading and displaying content.
- **Data reliability** — led the technical implementation of an in-house onboarding system that replaced a third-party service responsible for losing approximately 10% of submitted forms.
- **Full-stack development** — maintained and extended a Node.js service, including its data model, business logic, API integrations, automated tests, and CI/CD configuration.
- **Technical leadership** — championed a shared component library adopted by two engineering teams, mentored students, and delivered a technical frontend talk.

### Selected production results

| Metric | Before | After |
|---|---:|---:|
| Largest Contentful Paint (p75) | 6 s | 2 s |
| Interaction to Next Paint (p75) | 500 ms | 150 ms |
| Cumulative Layout Shift (p75) | 0.3 | 0.1 |
| Onboarding submissions affected by data loss | ~10% | 0% |
| Manual regression testing per release | 90 min | 20 min |

---

## Selected engineering projects

I use independent projects to investigate engineering problems across the frontend, backend, and database layers, with particular attention to failure scenarios, consistency guarantees, and architectural trade-offs.

### Kanban Board

**How do you keep a collaborative application consistent when users edit data concurrently or network requests fail?**

A full-stack Kanban application exploring real-time synchronization, optimistic updates, concurrent editing, and recovery from uncertain operation outcomes.

The application handles scenarios such as two users editing the same task, a server response being lost after a successful operation, and a disconnected client missing updates.

**Engineering highlights**

- Optimistic UI with rollback and per-task pending state.
- Real-time synchronization through Server-Sent Events (SSE).
- Automatic reconnection and state recovery after missed updates.
- Idempotent move requests to prevent duplicate operations during retries.
- Field-level optimistic concurrency control.
- Preservation of unsaved drafts during concurrent edits.
- Transactional persistence and workspace-scoped authorization.
- Automated tests covering concurrency, failure recovery, and data consistency.

**Stack:** React, TypeScript, Node.js, NestJS, PostgreSQL, Prisma, SSE, automated testing, GitHub Actions.

[Source code](https://github.com/Dmitrii-Lobanov/kanban-board) · [Live demo](https://kanban-board-psi-taupe.vercel.app/) · [Video demo](https://youtu.be/aviKU0_KtLk) · [Technical article](https://medium.com/@dmitriilobanov3/frontend-system-design-in-practice-building-a-reliable-kanban-board-in-react-9dc9f488a69f)

### SignalDesk

**How do you protect user changes, enforce access boundaries, and maintain a consistent audit history?**

A full-stack feedback management application covering the entire workflow from feedback collection to search, classification, editing, and audit history.

I designed and implemented the frontend, backend API, database schema, authorization rules, and automated verification.

**Engineering highlights**

- Role-based authorization and workspace isolation.
- Database constraints enforcing data integrity.
- Conflict-aware editing and stale-write prevention.
- Idempotent record creation.
- Transactional audit logging.
- PostgreSQL query optimization through indexing.
- API integration tests and Playwright E2E tests.
- Reproducible development environments with Docker Compose.
- Automated migrations, tests, and builds through GitHub Actions.

**Performance investigation**

Reduced median PostgreSQL query execution time by **99.3%** through indexing in a local benchmark using 10,000 synthetic records.

| Metric | Before | After |
|---|---:|---:|
| Median query execution time | 4.682 ms | 0.034 ms |

**Stack:** Next.js, TypeScript, Node.js, NestJS, PostgreSQL, Docker Compose, Vitest, Playwright, GitHub Actions.

[Source code and engineering documentation](https://github.com/Dmitrii-Lobanov/signaldesk)

---

## Technical skills

| Area | Technologies and practices |
|---|---|
| Frontend | React, Next.js, TypeScript, JavaScript, HTML, CSS |
| State management | Redux Toolkit, RTK Query, TanStack Query, Zustand |
| Backend | Node.js, NestJS, REST APIs |
| Databases | PostgreSQL, SQL, Prisma, indexing, transactions |
| API integration | REST, GraphQL, Apollo Client |
| Real-time communication | WebSockets, Server-Sent Events |
| Testing | Jest, Vitest, React Testing Library, Cypress, Playwright |
| Performance | Core Web Vitals, React Profiler, bundle optimization |
| Observability | Sentry, Grafana, Real User Monitoring |
| Infrastructure & delivery | Docker, Docker Compose, GitHub Actions, CI/CD |
| Development tooling | Git, Vite, Webpack, Rollup, Storybook |

---

## Technical writing

I write about engineering problems I've encountered, the decisions behind their solutions, and the trade-offs involved.

### [Optimizing a Large React/Redux App: From Render Chaos to a 3× Faster UI](https://medium.com/@dmitriilobanov3/optimizing-a-large-react-redux-app-from-render-chaos-to-a-3x-faster-ui-9d6b2038eb05)

A production case study covering rendering bottlenecks, selector stability, state subscriptions, WebSocket update batching, and browser rendering performance.

### [Frontend System Design in Practice: Building a Reliable Kanban Board in React](https://medium.com/@dmitriilobanov3/frontend-system-design-in-practice-building-a-reliable-kanban-board-in-react-9dc9f488a69f)

An exploration of optimistic updates, asynchronous operations, concurrency, and state consistency in React applications.

[Read more articles on Medium →](https://medium.com/@dmitriilobanov3)

---

## Mentoring & knowledge sharing

### Technical Meetup Speaker — T-Bank

October 2025

Delivered a technical talk on frontend architecture, state management, build tooling, performance optimization, and lessons learned from developing large React and TypeScript applications.

### Graduate Project Mentor — T-Bank

November 2024 – May 2025

Mentored students developing a full-stack parking reservation application. Guided them through frontend architecture, API integration, state management, debugging, and technical decision-making.

---

## Current engineering interests

I'm currently deepening my knowledge of:

- Distributed systems and consistency models.
- Concurrency control and transactional guarantees.
- Reliable synchronization between clients and servers.
- Failure recovery and idempotent operations.
- Database performance and query optimization.
- Software architecture and system design.

My preferred way of learning is to build working implementations, reproduce failure scenarios, measure outcomes, and document the engineering decisions behind them.

---

## Let's connect

I'm open to remote software engineering opportunities where I can contribute my frontend expertise, full-stack capabilities, and experience designing reliable web applications.

I'm particularly interested in fintech, B2B SaaS, collaborative applications, and data-intensive products.

- **Portfolio:** [dmitriilobanov.com](https://dmitriilobanov.com/)
- **LinkedIn:** [Dmitrii Lobanov](https://www.linkedin.com/in/dmitrii-lobanov/)
- **Medium:** [@dmitriilobanov3](https://medium.com/@dmitriilobanov3)
- **GitHub:** [Dmitrii-Lobanov](https://github.com/Dmitrii-Lobanov)
- **Email:** [dmitriilobanov3@gmail.com](mailto:dmitriilobanov3@gmail.com)

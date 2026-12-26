# Khaled Yassin

**Backend engineer: Node.js, TypeScript, MySQL. DevOps on the side: Docker, Kubernetes, Terraform, AWS.**

Civil engineering graduate, now building backend services and the pipelines that ship them. Based in Egypt, open to remote work.

---

## Featured project: ecommerce-api-node

A store API in Node.js, TypeScript, Express and Sequelize on MySQL, deployed on Vercel against a hosted database.

- **Live API:** https://ecommerce-api-node-five.vercel.app
- **API docs (Swagger):** https://ecommerce-api-node-five.vercel.app/api-docs/
- **Source:** https://github.com/khaled308/ecommerce-api-node

What is actually in it:

- An integration test suite (Supertest + Vitest) that runs against a real MySQL database on every push, and a GitHub Actions pipeline that deploys only when the suite passes.
- Orders that compute their total on the server (a total sent by the client is ignored), decrement stock inside a transaction with the product row locked, and move through an explicit status machine instead of free-text updates.
- Product image uploads to Cloudinary with file type and size limits enforced by the app before anything leaves it.
- An admin API behind JWT authentication and role checks.
- Mail as a swappable module (Resend or plain SMTP) with order-confirmation and password-reset templates.

## Other work

| Project | What it is |
| --- | --- |
| [three-tier-devops-project](https://github.com/khaled308/three-tier-devops-project) | Nginx gateway, Node.js API and PostgreSQL, packaged with Docker Compose and deployed with Kubernetes manifests, Helm and Terraform |
| [chat-app](https://github.com/khaled308/chat-app) | Real-time chat built on Next.js, WebSockets and Redis pub/sub |
| [go-shell](https://github.com/khaled308/go-shell) · [http-server-go](https://github.com/khaled308/http-server-go) · [go-ws](https://github.com/khaled308/go-ws) | A shell, an HTTP server and a WebSocket server written in Go while learning the language properly |
| [job-navigator](https://github.com/khaled308/job-navigator) | Job board built in native PHP |

## Skills

Only the things I have built something with.

- **Languages:** TypeScript, JavaScript, Go, SQL, PHP
- **Backend:** Node.js, Express, Sequelize, REST APIs, JWT authentication, MySQL, MongoDB, Redis
- **DevOps:** Docker, Kubernetes, Helm, Terraform, Ansible, Nginx, GitHub Actions, AWS
- **Frontend, working knowledge:** React, Next.js

## Certifications

- AWS Certified Solutions Architect – Associate
- KCNA: Kubernetes and Cloud Native Associate

## Contact

- Email: khaledgaballa4@gmail.com
- LinkedIn: https://www.linkedin.com/in/khaled-yassin-0503b61b3/
- Portfolio: https://khaled-yassin-portfolio-new.vercel.app/

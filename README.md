# 💬 Social Media Management System (SMMS)

> A modern, secure and scalable **Social Media Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Share posts, follow people, start conversations, build communities and keep the platform safe, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-Real--time-010101?logo=socketdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [⚡ Feed & Engagement Design](#-feed--engagement-design)
10. [🔐 Security & Safety](#-security--safety)
11. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
12. [📚 API Documentation](#-api-documentation)
13. [🧪 Testing](#-testing)
14. [🐳 Docker](#-docker)
15. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
16. [🩹 Troubleshooting](#-troubleshooting)
17. [🗺️ Roadmap](#️-roadmap)
18. [👨‍💻 Author](#-author)
19. [📄 License](#-license)

---

## 📖 Overview

SMMS connects people through posts, conversations and communities. **Members** share text, photos and videos, follow each other, react and comment, and chat in real time. **Community managers** organise groups and pages, schedule content and read analytics. **Moderators** keep the platform safe by reviewing reports and acting on abuse. Safety, privacy and performance are built into every step, so the feed stays fast and people stay in control of what they share and who sees it.

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, roles, limits, providers and feature flags |
| 🏢 **Platform Admin** | Manages users, content policies, announcements and system settings |
| 🧹 **Moderator** | Reviews reports, hides content, warns, suspends and bans accounts, handles appeals |
| 🎨 **Creator / Community Manager** | Publishes and schedules posts, manages pages and groups, reads analytics |
| 🙋 **Member (User)** | Posts, follows, reacts, comments, messages, joins groups and manages privacy |
| 📊 **Analyst** | Reads platform and engagement reports (read-only, aggregated data) |
| 🎧 **Support Agent** | Helps users and investigates complaints (limited, masked view) |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password registration with email verification (email via Resend) 📧
- [ ] **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵
- [ ] Forgot / reset password flow
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `ADMIN`, `MODERATOR`, `CREATOR`, `MEMBER`, `ANALYST`, `SUPPORT_AGENT`
- [ ] Method-level security (`@PreAuthorize`) and ownership rules (you edit and delete **only your own** posts, comments and messages)
- [ ] Account lock after repeated failed logins, logout and token revocation
- [ ] Session and device management (see where you are logged in, revoke a device)
- [ ] Optional 2FA (recommended for staff and creators)

### 👤 2. Profiles & Accounts
- [ ] Public profile: display name, unique handle, avatar, cover image, bio, links, location 🪪
- [ ] Follower, following and post counts
- [ ] **Privacy settings**: public or private account, who can message me, who can tag or mention me
- [ ] **Verified badge** for confirmed people and organisations ✅
- [ ] Block and mute users
- [ ] Deactivate or permanently delete an account (data-subject request)
- [ ] Suspend, ban and reinstate accounts with a recorded reason

### 📝 3. Posts & Content
- [ ] Create a post with text, images, video and links (up to the configured limits)
- [ ] **Visibility**: `PUBLIC`, `FOLLOWERS`, `PRIVATE`
- [ ] Edit a post (with an "edited" marker and history) and delete it (soft delete)
- [ ] **Hashtags**, **mentions** (`@handle`) and link previews #️⃣
- [ ] Polls with expiry and one vote per user
- [ ] Reposts / shares and quote posts 🔁
- [ ] Save (bookmark) posts
- [ ] **Stories** that disappear after 24 hours ⏳
- [ ] Draft posts and **scheduled posts** published at a chosen time 🗓️

### ❤️ 4. Engagement: Reactions, Comments & Follows
- [ ] Follow / unfollow; follow requests for private accounts
- [ ] **Reactions** on posts and comments (like, love, laugh, etc.), one per user per item
- [ ] **Comments and nested replies** with edit, delete and moderation tools 💬
- [ ] Mention notifications and tagging
- [ ] Share links and social previews (Open Graph)
- [ ] Report a post, comment, profile or message 🚩
- [ ] Rules are enforced on the server: blocked users cannot see, react to or comment on your content

### 📰 5. Feed, Discovery & Search
- [ ] **Home feed** from people you follow, newest first with smart ranking 📰
- [ ] Explore page with **trending** posts and hashtags 🔥
- [ ] Full-text search for people, posts, hashtags and groups
- [ ] **Recommended** accounts and groups ("people you may know")
- [ ] **Cursor-based pagination** so infinite scroll stays fast and stable
- [ ] Filter by hashtag, topic, media type and date

### ✉️ 6. Messaging
- [ ] One-to-one and **group chats** in real time ⚡
- [ ] Text, images, files and emoji reactions
- [ ] Typing indicators, online presence, delivered and read receipts
- [ ] Message requests from people you do not follow
- [ ] Mute, archive and leave conversations
- [ ] Delete a message for yourself or for everyone (within a time window)
- [ ] Reporting and blocking inside chats

### 👥 7. Groups, Pages & Communities
- [ ] Create **groups** (public, private, hidden) with rules and a description
- [ ] Group roles: `OWNER`, `ADMIN`, `MODERATOR`, `MEMBER`
- [ ] Join requests, invitations and member approval
- [ ] Group posts, announcements and pinned posts 📌
- [ ] **Pages** for brands, creators and organisations with multiple managers
- [ ] Events with RSVP *(future)*

### 🔔 8. Notifications
- [ ] **Real-time in-app notifications** (new follower, reaction, comment, mention, message) 🔔
- [ ] Transactional emails via **Resend** (welcome, verify email, password reset, security alerts) 📧
- [ ] Push notifications through Firebase Cloud Messaging 📱
- [ ] Per-user notification preferences (what, how and when)
- [ ] Digest emails ("what you missed")
- [ ] Platform announcements

### 🗓️ 9. Content Management & Scheduling
- [ ] Content calendar for creators and community managers
- [ ] Schedule, reschedule and cancel posts 🗓️
- [ ] Draft collaboration on pages (author, reviewer, publisher)
- [ ] Reusable media library per user, page or group 🖼️
- [ ] Bulk actions (delete, hide, move to draft)
- [ ] Optional cross-posting to external networks *(future)*

### 📈 10. Analytics & Insights
- [ ] Per-post metrics: impressions, reach, reactions, comments, shares, saves
- [ ] Creator dashboard: follower growth, best posting times, top posts
- [ ] Audience insights (aggregated, never personal data)
- [ ] Admin dashboard: daily/monthly active users, new sign-ups, content volume, reports
- [ ] Trend reports for hashtags and topics
- [ ] Export to CSV / Excel / PDF

### 🛡️ 11. Trust, Safety & Moderation
- [ ] **Report queue** with review, warn, hide, remove and suspend actions
- [ ] Prohibited-content rules (hate, harassment, violence, spam, adult content)
- [ ] **Spam and bot detection**: link flooding, duplicate content, fake follower rings, rapid-fire actions 🕵️
- [ ] Sensitive-media warnings and blurring
- [ ] Keyword and word filters (platform level and per-group level)
- [ ] **Appeals process** for moderation decisions
- [ ] Strike system and escalating penalties
- [ ] Trusted-reporter and priority handling for urgent cases
- [ ] Transparency log of moderation actions

### 🛠️ 12. System Administration
- [ ] Manage roles, permissions, categories and system settings
- [ ] Configurable limits: post length, media size, media per post, rate limits
- [ ] **Audit logs** of every sensitive action: who, what, when and why 📜
- [ ] Content management: help centre, banners, legal pages
- [ ] Data backup, disaster recovery and retention policies
- [ ] Feature flags and maintenance mode
- [ ] Terms of service, privacy policy and community guidelines acceptance tracked per user

### 🧱 13. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy**: private content is never leaked through feeds, search, counts, notifications or caches
- [ ] **Consistency**: a user can react to an item only once; counters always match reality
- [ ] **Performance**: caching, cursor pagination, indexed queries, fast search, lazy-loaded media
- [ ] **Scalability**: stateless API, horizontally scalable via Docker; handles viral traffic spikes
- [ ] **Reliability**: transactional writes, idempotent operations, safe retries, graceful degradation
- [ ] **Real-time**: WebSocket delivery for chat, notifications and live counters
- [ ] **Compliance & privacy**: encryption of sensitive fields, least-privilege access and alignment with applicable law (e.g. GDPR, child-safety and local content regulation); confirm requirements for your jurisdiction before going live
- [ ] **Observability**: structured logging, Actuator health and metrics (posts per minute, active connections, report backlog)
- [ ] **Quality**: ≥ 80 % unit-test coverage on services

### ➕ 14. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements (live streaming, short videos, events, marketplace, ads manager, creator monetisation…)_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login & push | **Firebase** | Google sign-in (optional) and push notifications (FCM) |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Feed and profile caching, rate limits, counters, presence |
| 🔌 Real-time | **Spring WebSocket (STOMP)** | Chat, live notifications, typing and presence |
| 🗂️ Storage | **MinIO** (S3-compatible) | Avatars, post images and videos, chat attachments |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Writing assistant, moderation assist, summaries |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Public site, member app, creator dashboard and admin console |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────────┐
                    │        Angular 22 SPA       │
                    │  (Member / Creator / Admin  │
                    │       / Moderator)          │
                    └───────┬───────────┬─────────┘
                  HTTPS + JWT│           │ WebSocket (STOMP)
                    ┌───────▼───────────▼─────────┐
                    │     Spring Boot 4.2 API     │
                    │ Controller → Service →      │
                    │ Repository  (+ DTO/Mapper)  │
                    │ Feed · Chat · Jobs          │
                    └───┬─────┬─────┬─────┬───────┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │   (cache)   │ │  (media)   │   │ Resend·Firebase│
 └────────────┘  └─────────────┘ └────────────┘   │ AI LLM         │
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

**Scheduled jobs** publish scheduled posts, expire stories and polls, rebuild trending lists, send digest emails, clean up orphaned media and verify denormalised counters.

---

## 📂 Project Structure

```
socialMedia/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohMedia/socialMedia/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MinIO, WebSocket, OpenAPI, Firebase, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, visibility, report/post status, reaction types)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, slug/handle generator, hashtag parser, cursor codec…)
│   │   │   └── 📄 SocialMediaApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Developer machine / shared dev
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 .gitattributes
├── 📄 .gitignore
├── 📄 HELP.md
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `social-media-ui/`) and talks to this API over REST and WebSocket.
> 📌 As the project grows, consider adding `scheduler/`, `websocket/` and `feed/` packages. Adjust names to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd socialMedia

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "dev" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| WebSocket endpoint | ws://localhost:8080/ws |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd social-media-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → SocialMediaApplication**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **synthetic or test data only** in dev. Never copy production users, messages or media to a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop or the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=social_media
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=socialmedia-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key for sensitive data (phone numbers, private messages if encrypted)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 💬 Platform rules (defaults, can be overridden in system settings)
SM_MAX_POST_LENGTH=2000
SM_MAX_MEDIA_PER_POST=10
SM_MAX_IMAGE_SIZE_MB=10
SM_MAX_VIDEO_SIZE_MB=100
SM_STORY_TTL_HOURS=24
SM_EDIT_WINDOW_MINUTES=30
SM_DEFAULT_PAGE_SIZE=20

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (Google sign-in + push, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx

# 🌐 CORS
ALLOWED_ORIGINS=http://localhost:4200
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_users_posts_follows_and_reactions.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how the schema protects the platform: **a user can follow or react only once**, nobody can follow themselves, visibility is restricted to known values, and a retried request cannot create a duplicate post.

```sql
-- V1__create_users_posts_follows_and_reactions.sql
CREATE TABLE users (
    id             BIGSERIAL PRIMARY KEY,
    email          VARCHAR(255) NOT NULL UNIQUE,
    handle         VARCHAR(30)  NOT NULL UNIQUE,
    password_hash  VARCHAR(255) NOT NULL,
    display_name   VARCHAR(100) NOT NULL,
    bio            VARCHAR(300),
    avatar_key     VARCHAR(255),                                  -- MinIO object key only
    role           VARCHAR(30)  NOT NULL DEFAULT 'MEMBER',
    is_private     BOOLEAN      NOT NULL DEFAULT FALSE,
    is_verified    BOOLEAN      NOT NULL DEFAULT FALSE,
    status         VARCHAR(30)  NOT NULL DEFAULT 'ACTIVE',        -- ACTIVE, SUSPENDED, BANNED, DEACTIVATED
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE posts (
    id               BIGSERIAL PRIMARY KEY,
    author_id        BIGINT       NOT NULL REFERENCES users(id),
    content          VARCHAR(2000),
    visibility       VARCHAR(20)  NOT NULL DEFAULT 'PUBLIC' CHECK (visibility IN ('PUBLIC','FOLLOWERS','PRIVATE')),
    status           VARCHAR(20)  NOT NULL DEFAULT 'PUBLISHED',   -- DRAFT, SCHEDULED, PUBLISHED, HIDDEN, DELETED
    scheduled_at     TIMESTAMPTZ,
    published_at     TIMESTAMPTZ,
    like_count       INTEGER      NOT NULL DEFAULT 0 CHECK (like_count >= 0),     -- denormalised for fast reads
    comment_count    INTEGER      NOT NULL DEFAULT 0 CHECK (comment_count >= 0),
    idempotency_key  VARCHAR(100) NOT NULL,
    version          BIGINT       NOT NULL DEFAULT 0,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    deleted_at       TIMESTAMPTZ,                                                 -- soft delete
    -- a retried request returns the original post instead of creating a duplicate
    UNIQUE (author_id, idempotency_key)
);

CREATE TABLE follows (
    follower_id  BIGINT      NOT NULL REFERENCES users(id),
    followee_id  BIGINT      NOT NULL REFERENCES users(id),
    status       VARCHAR(20) NOT NULL DEFAULT 'ACCEPTED',          -- PENDING for private accounts
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id),                        -- one follow per pair
    CHECK (follower_id <> followee_id)                             -- nobody follows themselves
);

CREATE TABLE reactions (
    user_id    BIGINT      NOT NULL REFERENCES users(id),
    post_id    BIGINT      NOT NULL REFERENCES posts(id),
    type       VARCHAR(20) NOT NULL DEFAULT 'LIKE',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, post_id)                                 -- one reaction per user per post
);

CREATE TABLE comments (
    id          BIGSERIAL PRIMARY KEY,
    post_id     BIGINT       NOT NULL REFERENCES posts(id),
    author_id   BIGINT       NOT NULL REFERENCES users(id),
    parent_id   BIGINT       REFERENCES comments(id),              -- NULL = top-level comment
    content     VARCHAR(1000) NOT NULL,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    deleted_at  TIMESTAMPTZ
);

CREATE INDEX idx_posts_author_published ON posts (author_id, published_at DESC);
CREATE INDEX idx_posts_status_scheduled ON posts (status, scheduled_at) WHERE status = 'SCHEDULED';
CREATE INDEX idx_follows_followee       ON follows (followee_id, status);
CREATE INDEX idx_comments_post          ON comments (post_id, created_at);
```

---

## ⚡ Feed & Engagement Design

A social platform feels good when it is fast, fair and respectful of privacy. These rules keep it that way:

- 🔒 **Visibility is checked on the server, every time.** Every query that returns a post applies the same rules: the author is not blocked, the account is not suspended, and the viewer is allowed by `visibility` (public, an accepted follower, or the author). Never rely on the frontend to hide content.
- 🔁 **Idempotent writes.** Creating a post carries an `Idempotency-Key`. The unique `(author_id, idempotency_key)` constraint guarantees one post, and a retry returns the stored result. Follows and reactions are naturally idempotent through their composite primary keys.
- ❤️ **One reaction per user per item.** Toggle a reaction by inserting or deleting the row, and update the counter in the same transaction with an atomic statement, for example `UPDATE posts SET like_count = like_count + 1 WHERE id = ?`. Never read, add in Java and write back.
- 📈 **Fast counters, honest totals.** `like_count` and `comment_count` are denormalised for quick reads, and a scheduled job verifies them against the real rows and repairs any drift.
- 📰 **Feed strategy.** Start with **fan-out on read** (query posts from the accounts you follow, newest first) with a Redis-cached page. Move heavy accounts to **fan-out on write** or a hybrid only when measurements show the need.
- 📜 **Cursor pagination.** Feeds use a cursor such as `(published_at, id)` instead of page numbers, so new posts never cause duplicates or gaps while scrolling.
- 🗓️ **Scheduled posts.** A scheduled job selects posts with `status = SCHEDULED AND scheduled_at <= now()` using `FOR UPDATE SKIP LOCKED`, publishes them and is **safe to run twice or on several instances**.
- ⏳ **Expiry jobs.** Stories and polls expire by server time, never by the client's clock.
- 🗑️ **Soft delete first.** Deleted posts and comments are marked, removed from feeds and caches immediately, and purged later according to the retention policy.
- 🚫 **Blocks and mutes apply everywhere.** Feeds, search, comments, mentions, notifications and messages all respect them.
- 🖼️ **Media pipeline.** Validate type and size, store in MinIO under opaque keys, generate thumbnails asynchronously and strip EXIF location data from images.
- 🔌 **Real-time delivery.** Chat, notifications and live counters are pushed over WebSocket. The database remains the source of truth, and clients can always catch up with a normal REST call after a reconnect.
- 🔔 **Notify after commit.** Emails, push messages, WebSocket broadcasts and cache evictions go out only after the transaction commits.
- 🧮 **Rate limits protect everyone.** Posting, following, commenting and messaging have per-user limits (Redis counters) to stop spam bursts.

Post lifecycle:

```
 DRAFT ──► SCHEDULED ──► PUBLISHED ─┬─ edited ────────────► PUBLISHED (marked "edited")
   │                                ├─ reported + hidden ─► HIDDEN ──► restored / removed
   └──────── publish now ──►        └─ author deletes ────► DELETED (soft) ──► purged later
```

---

## 🔐 Security & Safety

People share their lives here. 🛡️ The platform must protect their privacy and protect them from abuse.

- 🔑 **JWT**: short-lived access token + refresh token with rotation; revoke on logout and on password change
- 🛡️ **RBAC + ownership checks**: roles enforced with `@PreAuthorize`, plus "is this your post / comment / message?" checks in every service method
- 🔒 **Privacy by default in code**: private accounts, blocked users and hidden content are filtered in the query layer, not after loading
- 🧂 Passwords hashed with **BCrypt**; breached or weak passwords rejected
- 🌐 CORS restricted to known frontend origins; WebSocket connections authenticated and origin-checked
- ✅ Bean Validation on every request DTO; length, media count and size limits enforced on the server
- 🧯 **Rate limiting** on login, registration, post, follow, comment, message, report and password-reset endpoints (Redis counters)
- 🧹 **XSS protection**: posts, comments, bios and messages are untrusted content and are sanitised before display; links get `rel="noopener nofollow"`
- 🖼️ **Upload safety**: check real content type (not just the extension), size limits, virus scanning where available, and strip metadata
- 🕵️ **Spam and abuse checks**: duplicate content, link flooding, mass-follow patterns, fake-account rings
- 🙈 **Data minimisation**: never expose emails, phone numbers, IP addresses or private account data through the API
- 💌 **Message privacy**: only participants can read a conversation; moderators see a message only when it has been reported
- 📜 **Audit trail** for moderation decisions, role changes, bans and admin actions (who, what, when, why)
- 🚫 Never log tokens, passwords, private message contents or personal data
- 🔗 Private media is served via **short-lived pre-signed URLs** after an access check
- 👶 Apply age rules and child-safety protections required in your jurisdiction
- 🗑️ Respect retention periods and data-subject requests (export and deletion)
- 🧪 Use synthetic data outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ✍️ **Writing assistant**: suggest captions, rewrites, tone changes and hashtags; the user always reviews and edits before posting
- 🏷️ **Hashtag and topic suggestions** for new posts
- 🛡️ **Moderation assist**: flag likely hate, harassment, spam or scam content for a human moderator *(a human decides)*
- 📝 **Summaries** of long threads, group discussions and "what you missed" digests
- 🌍 **Translation** of posts and comments *(future)*
- ♿ **Alt-text suggestions** for images to improve accessibility *(future)*
- ⚠️ **AI never bans users, removes content, or reverses a moderation decision on its own**
- ⚠️ **Do not send private messages or personal data to an external model.** Send only the minimum text needed, to a provider your organisation has approved with a data-processing agreement
- Label AI-generated content clearly in the UI
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block posting or messaging

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

Example create-post request (content-creating endpoints **require** the `Idempotency-Key` header):

```http
POST /api/v1/posts
Authorization: Bearer <jwt>
Idempotency-Key: 3b2f7c1e-5d9a-4e61-8c04-7a1d2e9f6b33
```

```json
{
  "content": "Launching our new open-source project today! #opensource #springboot",
  "visibility": "PUBLIC",
  "mediaKeys": ["posts/18/media/5f1c2a9e-77b3-4c0d-9e2a-0a6b3c1d4e55.jpg"],
  "scheduledAt": null
}
```

```json
{
  "id": 1204,
  "status": "PUBLISHED",
  "content": "Launching our new open-source project today! #opensource #springboot",
  "visibility": "PUBLIC",
  "hashtags": ["opensource", "springboot"],
  "author": { "id": 18, "handle": "asohyannick", "displayName": "Asoh Yannick", "verified": true },
  "likeCount": 0,
  "commentCount": 0,
  "publishedAt": "2026-12-12T17:00:00Z"
}
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=PostServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldRejectComment_whenAuthorIsBlockedByPostOwner()`
- 📐 Follow **Arrange → Act → Assert**
- 🔁 **Test idempotency**: the same `Idempotency-Key` sent twice (even concurrently) creates one post
- ❤️ **Test reactions**: many threads reacting at once give the correct counter, and one user can never react twice
- 🔒 **Test visibility**: private accounts, follower-only posts, blocked and muted users, suspended authors, deleted and hidden content
- 📰 **Test the feed**: ordering, cursor pagination with new posts arriving, empty feed, and users who follow nobody
- 🗓️ **Test scheduling**: publish exactly at `scheduled_at`, one second early and one second late, and run the job twice
- ⏳ Test expiry of stories and polls at the boundary
- 🛡️ Test moderation: report → review → hide → appeal, strikes and escalation
- 🔐 Test access rules: you cannot edit another user's post, read another user's chat or see private media without permission
- 🔌 Test WebSocket authentication and that users receive only their own notifications
- 🚫 No real network calls (Resend, Firebase and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services, and full coverage of visibility and permission code
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: social_media
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t social-media-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Firebase service account, AI key…)
- [ ] 🔏 Read the security and data-privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 🙋 Register two test users, follow one from the other, publish a post and react to it
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and [Feed & Engagement Design](#-feed--engagement-design)
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/SMMS-21-post-reactions` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(post): add idempotent post creation
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(feed): cover cursor pagination with new posts
refactor(reaction): extract atomic counter update
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals** (feed, privacy and moderation code needs a reviewer who knows the flow), resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on every service method that changes posts, follows, reactions, comments or counters
- 🔒 Apply **visibility and block rules** in the query, not after loading the data
- 🕒 Decide schedules, expiry and status changes with **server time**, stored in UTC
- 🔁 Every content-creating endpoint and every scheduled job must be **idempotent**
- 🗑️ Prefer **soft delete** for user content, and keep an audit trail for moderation actions
- 🔔 Send notifications, emails and WebSocket events only **after** the transaction commits
- 📜 Never use offset pagination on feeds; use **cursors**
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/posts`, `/api/v1/posts/{id}/comments`, `/api/v1/users/{id}/follow`
- Content-creating requests require an `Idempotency-Key` header
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `403` for forbidden, `404`, `409` for conflicts such as an already-followed user, `422` for business-rule failures such as a post that is too long, `429` for rate limits)
- Paginate lists: offset style `?page=0&size=20&sort=createdAt,desc` for admin tables, and **cursor style** `?cursor=<opaque>&size=20` for feeds, comments and search
- Consistent error body:

```json
{
  "timestamp": "2026-12-12T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "You already follow this user",
  "path": "/api/v1/users/42/follow"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (public profiles, trending hashtags, explore lists, system settings, first feed page)
- Always set a **TTL**; keep feed and counter TTLs short, or evict on change
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`), for example when a post is deleted, hidden or its visibility changes
- **PostgreSQL is the source of truth**; Redis counters and feed pages are only accelerators
- **Never cache personal or private data** without a user-scoped key and a short TTL, and never share a cached feed between different viewers

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload (images, video and PDF only)
- Store files under structured keys: `users/{userId}/avatar/{uuid}.jpg`, `posts/{postId}/media/{uuid}.jpg`, `chats/{conversationId}/{uuid}.bin`
- Use opaque keys: no real names or personal details in file paths
- Save only the object key in the database
- Serve private media through **pre-signed URLs** with short expiry, after an access check
- Remove orphaned files with a scheduled cleanup job

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated (visibility, permission and counter changes need edge-case tests)
- [ ] No secrets, debug prints or commented-out code
- [ ] No private messages, tokens or personal data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules (roles, ownership, blocks, privacy) and audit logging reviewed for new endpoints
- [ ] Counters and feed changes checked for **atomicity, idempotency and concurrency**
- [ ] Scheduled jobs are safe to run twice
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| `409 Conflict` when following or reacting | The relationship or reaction already exists, or the `Idempotency-Key` was reused with different content; refresh the state |
| `422 Unprocessable Entity` on a post | The text is too long, too many media files, a scheduled time is in the past, or the content breaks a platform rule |
| Same post returned instead of a new one | Expected: the client reused an `Idempotency-Key`; generate a new UUID per new action |
| Scheduled post was not published | The scheduler did not run or failed; check scheduler logs and that the job is safe to re-run |
| Like or comment count looks wrong | Run the counter verification job; look for a code path that changed rows without updating the counters |
| User sees a post they should not | A query skipped the visibility or block filter; fix it in the repository query and add a test |
| Feed shows stale posts after a delete | The cache was not evicted; check `@CacheEvict` on delete, hide and visibility changes |
| WebSocket disconnects immediately | Missing or expired JWT in the handshake, or the frontend origin is not in `ALLOWED_ORIGINS` |
| Images fail to upload | File too large, wrong content type, or the MinIO bucket does not exist; check `MINIO_*` values |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling, audit logs
- [ ] 👤 Profiles, privacy settings, blocking and muting
- [ ] 📝 Posts, media upload, hashtags and mentions
- [ ] ❤️ Follows, reactions, comments and replies
- [ ] 📰 Home feed with cursor pagination and Redis caching
- [ ] 🔔 Real-time notifications, email and push
- [ ] ✉️ Direct and group messaging over WebSocket
- [ ] 👥 Groups and pages
- [ ] 🗓️ Drafts, scheduled posts and content calendar
- [ ] 🔎 Search, trending and recommendations
- [ ] 🛡️ Reports, moderation queue, strikes and appeals
- [ ] 📈 Creator and admin analytics dashboards
- [ ] 🤖 AI writing assistant and moderation assist
- [ ] ⏳ Stories and polls
- [ ] 📱 Mobile app (Flutter)
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Connect people, build communities! 💬</p>
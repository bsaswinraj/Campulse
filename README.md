<div align="center">

# CAMPULSE

### UNITE THE SEPARATED.

**One Campus. Every Community. Every Opportunity.**

A centralized college event discovery and management platform that connects students, communities, and campus activities through one unified digital experience.

<br/>

<a href="https://github.com/bsaswinraj/campulse">
  <img src="https://img.shields.io/badge/EXPLORE_REPOSITORY-111827?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
</a>
&nbsp;
<a href="https://campulsecep.netlify.app/">
  <img src="https://img.shields.io/badge/LIVE_PLATFORM-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Platform"/>
</a>

<br/><br/>

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)

<br/>

**DISCOVER · CONNECT · PARTICIPATE · GROW**

<br/>

<img src="https://img.shields.io/badge/BUILT_FOR-CAMPUS_COMMUNITIES-111827?style=flat-square"/>
<img src="https://img.shields.io/badge/POWERED_BY-OPEN_WEB_TECHNOLOGIES-2563EB?style=flat-square"/>

</div>

---

## ◈ 01. THE BIG PICTURE

College campuses are full of opportunities.

Technical workshops, hackathons, seminars, competitions, cultural festivals, community meetups, and countless other events happen throughout the academic year.

But there is one problem.

**There is no single place where students can discover everything happening around their campus.**

Information is scattered across WhatsApp groups, Instagram pages, posters, individual community announcements, and external registration platforms.

CAMPULSE addresses this fragmentation by bringing the entire campus event ecosystem into one centralized platform.

<blockquote>
  <strong>CAMPULSE is built around one simple belief:</strong>

  Every student should have access to every opportunity happening on their campus, regardless of which community organizes it.
</blockquote>

---

## ◈ 02. THE PROBLEM

### A fragmented campus ecosystem

Different student communities independently organize events and distribute information through different channels.

| Existing Challenge | Its Impact |
|:---|:---|
| Scattered announcements | Students miss events happening around campus. |
| Multiple communication channels | Discovering opportunities becomes time-consuming. |
| Untracked registration links | Students struggle to revisit events they registered for. |
| Fragmented event information | Important details are difficult to locate. |
| Disconnected certificate links | Students struggle to find certificates after events. |
| Independent community promotion | Communities cannot easily reach the wider student population. |

### The underlying problem

The issue is not a lack of events.

It is a lack of connectivity between the people organizing events and the students who could benefit from them.

---

## ◈ 03. THE CAMPULSE SOLUTION

CAMPULSE introduces a centralized digital environment where communities publish events and students discover, explore, and track opportunities.

<div align="center">

### COMMUNITIES → CAMPULSE → STUDENTS

*One connected ecosystem. Multiple opportunities. Zero fragmented discovery.*

</div>

| For Students | For Communities |
|:---|:---|
| Discover campus events | Publish events |
| Explore event details | Manage event information |
| Browse through a calendar | Upload event posters |
| Access official registration links | Add registration links |
| Track registered events | Manage coordinators |
| Separate upcoming and past events | Update and delete upcoming events |
| Access available certificates | Provide certificate access links |

CAMPULSE does not replace official event registration systems.

Instead, it provides a unified discovery and tracking layer that connects students to the official registration and information sources provided by event organizers.

---

## ◈ 04. PLATFORM FEATURES

### 🎓 STUDENT EXPERIENCE

Everything a student needs to stay connected with campus activities.

| Feature | Description |
|:---|:---|
| Account Authentication | Secure student account creation and login. |
| Student Profile | A dedicated profile for individual students. |
| Event Discovery | Browse events published by different communities. |
| Calendar View | Explore events through a calendar-based interface. |
| Event Details | View descriptions, venues, dates, timings, and other information. |
| Official Registration | Navigate to organizer-provided registration links. |
| Registered Events | Keep track of events saved through the platform. |
| Upcoming & Past Events | Organize registered events based on their timeline. |
| Certificate Access | Access certificate links provided by communities. |

### 🏢 COMMUNITY EXPERIENCE

A dedicated environment for student communities to manage their activities.

| Feature | Description |
|:---|:---|
| Community Authentication | Dedicated community account access. |
| Community Profile | Present community information. |
| Dashboard | Manage community event information. |
| Event Creation | Publish new campus events. |
| Poster Upload | Upload and manage event posters. |
| Event Editing | Update upcoming event information. |
| Event Deletion | Remove upcoming events when necessary. |
| Coordinator Management | Add event coordinator information. |
| Registration Links | Provide official registration destinations. |
| Certificate Links | Provide certificate access destinations. |

### 📅 EVENT INFORMATION MANAGEMENT

Every event follows a structured information model.

| Event Attribute | Purpose |
|:---|:---|
| Event Name | Identifies the event. |
| Description | Explains the event and its purpose. |
| Venue | Specifies the event location. |
| Resource Person | Identifies the speaker or resource person. |
| Date | Defines the event date. |
| Time | Specifies the event schedule. |
| Event Poster | Provides visual event information. |
| Registration Link | Connects students to official registration. |
| Coordinators | Provides organizer contact information. |
| Certificate Link | Provides access to available certificates. |

---

## ◈ 05. HOW CAMPULSE WORKS

The platform connects two primary user groups through a shared event ecosystem.

### Event publishing and discovery workflow

```mermaid
flowchart TD
    A["COMMUNITY"] --> B["Create Event"]
    B --> C["Add Event Information"]
    C --> D["Upload Event Poster"]
    D --> E["Add Registration & Certificate Links"]
    E --> F["Publish Event"]

    F --> G[("CAMPULSE EVENT HUB")]

    G --> H["STUDENT DISCOVERS EVENT"]
    H --> I["Explore Event Details"]
    I --> J["Open Official Registration"]
    J --> K["Track Registered Event"]
    K --> L["Attend Event"]
    L --> M["Access Certificate Link"]

    style A fill:#172554,color:#fff,stroke:#3b82f6
    style G fill:#1d4ed8,color:#fff,stroke:#60a5fa
    style H fill:#172554,color:#fff,stroke:#3b82f6
    style M fill:#064e3b,color:#fff,stroke:#34d399
```

### User journey

**Community Journey**

`Login → Dashboard → Create Event → Add Details → Publish`

**Student Journey**

`Login → Discover Events → Explore Details → Register → Track → Attend`

---

## ◈ 06. SYSTEM ARCHITECTURE

CAMPULSE follows a role-based application architecture with Supabase providing backend infrastructure.

```mermaid
flowchart TB
    U["CAMPULSE PLATFORM"]

    U --> S["STUDENT"]
    U --> C["COMMUNITY"]

    S --> SP["Student Interface"]
    SP --> SD["Event Discovery"]
    SP --> SC["Calendar & Event Tracking"]
    SP --> SR["Profile & Certificates"]

    C --> CP["Community Dashboard"]
    CP --> CE["Create / Edit Events"]
    CP --> CM["Poster & Link Management"]
    CP --> CC["Coordinator Management"]

    SD --> DB[("SUPABASE BACKEND")]
    SC --> DB
    SR --> DB
    CE --> DB
    CM --> DB
    CC --> DB

    DB --> AUTH["Supabase Authentication"]
    DB --> PG[("PostgreSQL Database")]
    DB --> ST["Supabase Storage"]

    style U fill:#1d4ed8,color:#fff,stroke:#60a5fa
    style DB fill:#064e3b,color:#fff,stroke:#34d399
    style PG fill:#172554,color:#fff,stroke:#60a5fa
```

### Architectural components

| Component | Responsibility |
|:---|:---|
| Frontend | User interfaces and application interactions. |
| Authentication | Manages student and community account access. |
| Database | Stores structured application information. |
| Storage | Stores event poster images. |
| Application Logic | Handles event discovery and management workflows. |
| Deployment | Makes the application accessible through the web. |

---

## ◈ 07. TECHNOLOGY STACK

CAMPULSE uses a modern full-stack web development architecture.

<div align="center">

### FRONTEND

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind" alt="Frontend technologies"/>

### BACKEND & DATABASE

<img src="https://skillicons.dev/icons?i=supabase,postgres" alt="Backend technologies"/>

### DEVELOPMENT & DEPLOYMENT

<img src="https://skillicons.dev/icons?i=git,github,netlify" alt="Development technologies"/>

</div>

| Technology | Application |
|:---|:---|
| **Next.js** | Application framework and routing. |
| **React** | Component-based user interface development. |
| **TypeScript** | Type-safe application development. |
| **Tailwind CSS** | Utility-first styling and responsive layouts. |
| **Supabase** | Backend infrastructure and application services. |
| **Supabase Auth** | Authentication and account management. |
| **PostgreSQL** | Relational database management. |
| **Supabase Storage** | Event poster image storage. |
| **Git & GitHub** | Version control and source code management. |
| **Netlify** | Application deployment and hosting. |

---

## ◈ 08. DATABASE & DATA MANAGEMENT

CAMPULSE uses a relational database architecture powered by PostgreSQL through Supabase.

The platform organizes information around its primary entities.

| Data Entity | Description |
|:---|:---|
| Students | Student account and profile information. |
| Communities | Community account and profile information. |
| Events | Event descriptions, schedules, venues, and metadata. |
| Event Registrations | Student-to-event tracking relationships. |

### Storage architecture

**Supabase Storage** is used to manage event poster images.

This separates image assets from structured relational data while allowing event records to reference their corresponding media.

---

## ◈ 09. AUTHENTICATION & ACCESS CONTROL

CAMPULSE uses Supabase Authentication to provide account access for its two primary user roles.

### Role-based functionality

| Capability | Student | Community |
|:---|:---:|:---:|
| Account Login | ✓ | ✓ |
| Dedicated Profile | ✓ | ✓ |
| Browse Events | ✓ | ✓ |
| View Event Details | ✓ | ✓ |
| Track Registered Events | ✓ | — |
| Create Events | — | ✓ |
| Edit Own Events | — | ✓ |
| Delete Own Events | — | ✓ |
| Upload Event Posters | — | ✓ |
| Provide Certificate Links | — | ✓ |

The intended access model separates student-facing discovery functionality from community-facing event management functionality.

---

## ◈ 10. PROJECT STRUCTURE

The application follows a Next.js App Router structure with reusable components and shared application utilities.

```text
CAMPULSE/
│
├── app/
│   ├── (application routes and pages)
│   │
│   ├── student/
│   │   └── Student-facing functionality
│   │
│   ├── community/
│   │   └── Community-facing functionality
│   │
│   └── ...
│
├── components/
│   └── Reusable UI components
│
├── lib/
│   ├── Supabase configuration
│   ├── Application utilities
│   └── Shared functionality
│
├── public/
│   └── Static assets
│
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
```

*This is a conceptual overview of the application structure, not an exhaustive listing of every implementation file.*

---

## ◈ 11. WHY CAMPULSE?

CAMPULSE creates value for the entire campus ecosystem.

| Stakeholder | Benefits |
|:---|:---|
| **Students** | Centralized event discovery, easier tracking, and accessible certificate links. |
| **Communities** | Structured event publishing, wider visibility, and simplified management. |
| **Institution** | Better communication, reduced information fragmentation, and a connected campus ecosystem. |

### What makes the concept meaningful?

- **Centralization:** Events from multiple communities are brought together.
- **Accessibility:** Students can discover opportunities without following every individual community channel.
- **Organization:** Event information follows a structured format.
- **Connectivity:** Students and organizers interact through a shared platform.
- **Scalability:** The concept can expand across communities and institutions.

---

## ◈ 12. FUTURE ROADMAP

CAMPULSE is designed with room for further development.

The following features represent potential future enhancements.

| Proposed Enhancement | Expected Value |
|:---|:---|
| Event Notifications | Notify students about newly published events. |
| Smart Reminders | Reduce missed events through timely reminders. |
| Event Clash Detection | Identify overlapping event schedules. |
| Personalized Recommendations | Suggest relevant opportunities based on student interests. |
| Community Analytics | Provide insights into event engagement. |
| Attendance Tracking | Support event participation management. |
| Automated Certificates | Simplify certificate distribution. |
| Push Notifications | Improve communication beyond the website. |
| Mobile Application | Extend accessibility to mobile devices. |
| AI-based Recommendations | Introduce intelligent event discovery. |
| Institutional Analytics | Provide a broader view of campus activities. |

### Long-term vision

To evolve CAMPULSE from an event discovery platform into a connected digital ecosystem for campus communities, student engagement, and institutional activities.

---

## ◈ 13. GETTING STARTED

Want to explore the project locally or contribute to its development?

<details>
<summary><strong>01 — Prerequisites</strong></summary>

Make sure the following are installed:

- Node.js
- npm
- Git
- Visual Studio Code or another code editor

Verify your installation:

```bash
node -v
npm -v
git --version
```

</details>

<details>
<summary><strong>02 — Clone the repository</strong></summary>

```bash
git clone https://github.com/bsaswinraj/campulse.git

cd campulse
```

</details>

<details>
<summary><strong>03 — Install dependencies</strong></summary>

```bash
npm install
```

</details>

<details>
<summary><strong>04 — Configure environment variables</strong></summary>

Create a `.env.local` file in the project root.

Add the Supabase configuration:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url

NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Replace the placeholders with your Supabase project credentials.

**Important:** Never commit private credentials, service-role keys, or other secrets to a public repository.

</details>

<details>
<summary><strong>05 — Start the development server</strong></summary>

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

</details>

<details>
<summary><strong>06 — Build for production</strong></summary>

```bash
npm run build
```

To run the production build locally:

```bash
npm run start
```

</details>

---

## ◈ 14. DEPLOYMENT

CAMPULSE uses **Netlify** for deployment and hosting.

The source code is maintained through GitHub, while Netlify handles the deployed application.

```mermaid
flowchart LR
    A["Developer"] --> B["GitHub Repository"]
    B --> C["Netlify Build"]
    C --> D["Production Deployment"]
    D --> E["CAMPULSE Platform"]

    style A fill:#172554,color:#fff,stroke:#3b82f6
    style B fill:#111827,color:#fff,stroke:#fff
    style C fill:#064e3b,color:#fff,stroke:#34d399
    style E fill:#1d4ed8,color:#fff,stroke:#60a5fa
```

---

## ◈ 15. PROJECT INFORMATION

| Attribute | Details |
|:---|:---|
| Project Name | CAMPULSE |
| Tagline | Unite the Separated |
| Category | Campus Event Discovery & Management |
| Application Type | Full-stack Web Application |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Supabase |
| Database | PostgreSQL |
| Storage | Supabase Storage |
| Deployment | Netlify |
| Repository | [bsaswinraj/campulse](https://github.com/bsaswinraj/campulse) |

---

## ◈ 16. THE TEAM & CREATOR

<div align="center">

### B. S. ASWIN RAJ

**Computer Science & Engineering Student**

College of Engineering Perumon · Kerala, India

</div>

CAMPULSE is part of my journey in building practical software solutions that address real-world problems.

As a Computer Science and Engineering student, I am interested in full-stack development, artificial intelligence, software engineering, and building technology that connects people.

This project reflects an important idea: technology becomes more valuable when it solves problems that people experience every day.

### Connect with the developer

<div align="center">

<a href="https://github.com/bsaswinraj">
  <img src="https://img.shields.io/badge/GitHub-bsaswinraj-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

</div>

---

<div align="center">

# CAMPULSE

### UNITE THE SEPARATED.

**One Campus. Every Community. Every Opportunity.**

<br/>

*Because no student should miss an opportunity simply because they didn't know it existed.*

<br/>

<img src="https://img.shields.io/badge/BUILT_TO-CONNECT-2563EB?style=flat-square"/>
<img src="https://img.shields.io/badge/DESIGNED_TO-UNIFY-0D9488?style=flat-square"/>
<img src="https://img.shields.io/badge/POWERED_BY-TECHNOLOGY-111827?style=flat-square"/>

<br/><br/>

**© 2027 CAMPULSE · Built by B. S. Aswin Raj**

</div>

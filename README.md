# CAMPULSE

### Unite the Separated

CAMPULSE is a centralized college event discovery and management platform designed to bring events from different college communities into one place.

Instead of students searching through WhatsApp groups, Instagram pages, posters, and separate registration links, CAMPULSE provides a single platform where students can discover events, view event details, register through official links, and keep track of their registered events.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [Workflow](#-workflow)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Advantages](#-advantages)
- [Future Scope](#-future-scope)
- [Getting Started](#-getting-started)
- [Project Contents](#-project-contents)

---

## 🚀 Overview

College events are often organized by different communities such as:

- CSI
- IEEE
- GDG
- IIC
- IEDC
- Other student communities

However, information about these events is usually distributed across different platforms.

CAMPULSE brings these events together into a centralized platform.

### CAMPULSE provides:

- Centralized event discovery
- Calendar-based event browsing
- Student profiles
- Community dashboards
- Event management
- External event registration
- Registered-event tracking
- Certificate access
- Event poster management

---

## ❗ Problem Statement

Students often miss or forget college events because event information is scattered across multiple communication channels.

### Problems faced by students

- Events are announced across different platforms
- Registration links are difficult to track
- Students may forget events they registered for
- Event information becomes fragmented
- Certificates can be difficult to locate later

### Problems faced by communities

- Difficult to reach the entire student population
- Event promotion depends on multiple platforms
- Information becomes fragmented
- Managing event information repeatedly is inefficient

---

## 💡 Our Solution

CAMPULSE acts as a centralized event hub for the entire college.

Communities can publish their events on CAMPULSE, while students can discover and track those events from a single platform.

The platform connects:

**Communities → Events → Students**

This creates a structured flow of information instead of scattered announcements.

---

## ✨ Key Features

### 👨‍🎓 Student Features

- Student account creation and login
- Student profile
- Browse college events
- Calendar-based event discovery
- View complete event details
- Access official registration links
- Track registered events
- Separate upcoming and past events
- Access certificates through community-provided links

### 🏢 Community Features

- Community account
- Community profile
- Community dashboard
- Create events
- Upload event posters
- Edit upcoming events
- Delete upcoming events
- Add event coordinators
- Add registration links
- Add certificate access links

### 📅 Event Management

Each event can contain:

- Event name
- Description
- Venue
- Resource person
- Date
- Time
- Event poster
- Registration link
- Coordinators
- Certificate link

---

## 🔄 Workflow

'''text 

                    ┌─────────────────┐
                    │     COMMUNITY   │
                    └────────┬────────┘
                             │
                             ▼
                    Create Event
                             │
                             ▼
                    Add Event Details
                             │
                             ▼
                    Upload Event Poster
                             │
                             ▼
                    Publish Event
                             │
                             ▼
              ┌──────────────────────────┐
              │        CAMPULSE          │
              │   Central Event Hub      │
              └────────────┬─────────────┘
                           │
                           ▼
                    Students Discover
                           │
                           ▼
                    View Event Details
                           │
                           ▼
                 Official Registration
                           │
                           ▼
                 Event Saved in Profile
                           │
                           ▼
                   Attend the Event
                           │
                           ▼
                 Certificate Available
'''

---

🛠️ Technology Stack
Frontend
Next.js
React
TypeScript
Tailwind CSS
Backend
Supabase
Supabase Authentication
Supabase Database
Supabase Storage
Database

CAMPULSE uses a relational database to manage:

Student profiles
Community profiles
Events
Event registrations
Storage

Supabase Storage is used for event poster images.

Deployment
GitHub – Source code management
Netlify – Deployment and hosting

---


🏗️ Project Architecture

                CAMPULSE
                   │
        ┌──────────┴──────────┐
        │                     │
     STUDENT              COMMUNITY
        │                     │
        ▼                     ▼
 Student Profile       Community Dashboard
        │                     │
        │                     ▼
        │                Create / Edit
        │                   Events
        │                     │
        └──────────┬──────────┘
                   ▼
              SUPABASE
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
     Auth       Database    Storage


---


🔐 Authentication & Authorization

CAMPULSE uses Supabase Authentication.

The application supports two primary roles:

Student

Students can:

Discover events
Register through official links
Track registered events
Access available certificates
Community

Communities can:

Create events
Manage their events
Upload posters
Update event information
Provide certificate access

---
⭐ Advantages
For Students
One place for college events
Easier event discovery
Less dependence on scattered announcements
Better tracking of registered events
Easier certificate access
For Communities
Centralized event publishing
Better visibility among students
Easier event management
Less dependency on multiple announcement channels
Structured event information
For the Institution
Organized event ecosystem
Better communication
Reduced information fragmentation
Scalable platform for multiple communities
🔮 Future Scope

CAMPULSE can be expanded with:

Event notifications
Event reminders
Event clash detection
Personalized event recommendations
Community analytics
Attendance tracking
Automated certificate generation
Push notifications
Mobile application
AI-based event recommendations
Institution-wide event analytics


| Section       | Description                        |
| ------------- | ---------------------------------- |
| `/app`        | Application pages and routes       |
| `/components` | Reusable UI components             |
| `/lib`        | Supabase and utility configuration |
| `/public`     | Static assets                      |
| `README.md`   | Project documentation              |

---

🌐 Deployment

CAMPULSE is deployed using Netlify.


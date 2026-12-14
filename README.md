<div align="center">

<img src="assets/banner.png" alt="Storio: School Website CMS & Admin App" width="100%" />

<br/>

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.10-0175C2?logo=dart&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVVM-6C63FF)
![State](https://img.shields.io/badge/State-Provider-FF7043)
![Tests](https://img.shields.io/badge/Test%20files-247%2B-2EA44F)
![Theme](https://img.shields.io/badge/Theme-Light%20%26%20Dark-1E3A6E)
![OTA](https://img.shields.io/badge/OTA-Shorebird-8A2BE2)

**[▶ Demo videos](#-demo-videos)** · **[Screenshots](#-screenshots)** · **[Features](#-features)** · **[Architecture](#-architecture)** · **[Testing](#-testing)** · **[Contact](#-contact)**

</div>

---

> [!NOTE]
> **Storio is a commercial product, so its source code is in a private repository.**
> This repository is a public showcase: it explains what the app does and how it is built, with demo videos and screenshots.
> Recruiters and reviewers can **ask for read access** to the code, or for a live code walkthrough ([contact](#-contact)).

---

## 📑 Table of contents

1. [What is Storio?](#-what-is-storio)
2. [Highlights](#-highlights)
3. [Demo videos](#-demo-videos)
4. [Screenshots](#-screenshots)
5. [Features](#-features)
6. [Role-based access](#-role-based-access)
7. [Tech stack](#-tech-stack)
8. [Architecture](#-architecture)
9. [Engineering deep dive](#-engineering-deep-dive)
10. [Testing](#-testing)
11. [Project structure](#-project-structure)
12. [My role](#-my-role)
13. [Challenges & what I learned](#-challenges--what-i-learned)
14. [Roadmap](#-roadmap)
15. [Contact](#-contact)

---

## 🏫 What is Storio?

### The problem
Every school needs a website with fresh notices, results, events, admissions, staff, galleries and the information the government requires. Most schools have no web team, so updating the site means waiting for a developer or fighting a complicated desktop panel.

### The solution
**Storio** is a multi-tenant website platform for schools and colleges. Each institution gets its own website on its own subdomain. This **Flutter admin app** lets the school's staff run that website from their phone:

| | |
|---|---|
| 📝 **Publish** | Notices, blogs, events, activities, exam results, job circulars, FAQs |
| 🖼 **Showcase** | Hero slider, gallery albums, videos and reels, testimonials, promotions |
| 🎓 **Academics** | Class routines, student statistics, syllabuses |
| 🏢 **Organization** | Staff, departments, team, leadership messages, education board notices |
| ⚖️ **Compliance** | Complaint officer (GRS), hotlines, information service, MPO information |
| 👥 **People** | Users, roles and fine-grained permissions |
| ⚙️ **Website settings** | Custom domain, SEO, theme, analytics, marketing pixels, SMS gateway, billing |

**One app, one login screen, many schools:** the user signs in with email and password, and the app finds their school by itself.

---

## ✨ Highlights

| | |
|---|---|
| 🏫 **Multi-tenant login** | One build serves many schools. No school picker: the app detects the user's school at login. |
| 🔐 **Secure auth** | JWT access and refresh tokens in secure storage, silent token refresh, password reset with a 6-digit OTP. |
| 🛡️ **Role-based UI** | Menus, dashboard cards, screens and buttons follow the user's permissions. Blocked pages show *Access Denied* with *Retry*. |
| 🧩 **40+ features** | Content, Organization, Academics, Compliance, User Management, Institute Profile and Settings. |
| 🌗 **Light & dark theme** | One tap on the dashboard switches the theme. |
| 📶 **Offline-aware** | Connectivity banner, friendly error states and Retry everywhere. |
| ⚡ **Polished UX** | Skeleton loaders, pull-to-refresh, refresh on app resume, rich text editor, live previews, bulk actions. |
| 🧪 **Heavily tested** | 247+ test files: unit, widget, contract and end-to-end integration tests. |
| 🚀 **OTA updates** | Shorebird code push ships fixes without a store release. |

---

## 🎬 Demo videos

> Eight short videos (about 1–2 minutes each), one for each part of the app. Click a card to jump to its video.
> All demos use test data.

<table>
<tr>
<td width="50%" align="center">
<a href="#video-01"><img src="assets/video_login.jpg" alt="Login & school detection" width="100%"/></a><br/>
<b>01 · Login & school detection</b> · 1:23
</td>
<td width="50%" align="center">
<a href="#video-02"><img src="assets/video_forgot_password.jpg" alt="Forgot password with OTP" width="100%"/></a><br/>
<b>02 · Forgot password with OTP</b> · 1:36
</td>
</tr>
<tr>
<td width="50%" align="center">
<a href="#video-03"><img src="assets/video_app_tour.jpg" alt="App tour" width="100%"/></a><br/>
<b>03 · App tour</b> · 1:37
</td>
<td width="50%" align="center">
<a href="#video-04"><img src="assets/video_content.jpg" alt="Content management" width="100%"/></a><br/>
<b>04 · Content management</b> · 2:19
</td>
</tr>
<tr>
<td width="50%" align="center">
<a href="#video-05"><img src="assets/video_organization.jpg" alt="Organization" width="100%"/></a><br/>
<b>05 · Organization</b> · 2:04
</td>
<td width="50%" align="center">
<a href="#video-06"><img src="assets/video_academics.jpg" alt="Academics" width="100%"/></a><br/>
<b>06 · Academics</b> · 1:56
</td>
</tr>
<tr>
<td width="50%" align="center">
<a href="#video-07"><img src="assets/video_roles.jpg" alt="Roles & permissions" width="100%"/></a><br/>
<b>07 · Roles & permissions</b> · 1:47
</td>
<td width="50%" align="center">
<a href="#video-08"><img src="assets/video_admin_vs_moderator.jpg" alt="Super Admin vs Moderator" width="100%"/></a><br/>
<b>08 · Super Admin vs Moderator</b> · 1:04
</td>
</tr>
</table>

<a id="video-01"></a>

### ▶ 01 · Login & school detection <sub>(1:23)</sub>

Two users from two different schools sign in on the same login screen. The app finds each user's school by itself, and **Visit Site** opens that school's live website.



https://github.com/user-attachments/assets/b5953182-9c9c-4f29-aba1-465f4ef554d2



<a id="video-02"></a>

### ▶ 02 · Forgot password with OTP <sub>(1:36)</sub>

Email → 6-digit OTP with a resend timer → set a new password → sign in with it.



https://github.com/user-attachments/assets/5c53f328-2aeb-40ff-9977-976e30cca7f2



<a id="video-03"></a>

### ▶ 03 · App tour <sub>(1:37)</sub>

Dashboard, bottom navigation, every module, settings and the public website.



https://github.com/user-attachments/assets/657472a0-33ea-4751-8b16-6ee26373531f



<a id="video-04"></a>

### ▶ 04 · Content management <sub>(2:19)</sub>

Notices with bulk actions and archive, blog, FAQ, exam result edit.



https://github.com/user-attachments/assets/358d3744-1f65-4213-ba25-6b9fd8520324



<a id="video-05"></a>

### ▶ 05 · Organization <sub>(2:04)</sub>

Staff with a photo from the media library, departments, team, education board notices.



https://github.com/user-attachments/assets/6248d065-21cf-423e-9f37-eb586f653ed1



<a id="video-06"></a>

### ▶ 06 · Academics <sub>(1:56)</sub>

Class routine with days and periods, timetable view, student statistics, syllabus.



https://github.com/user-attachments/assets/c4ce382b-610d-48c8-9516-996d459a66ea



<a id="video-07"></a>

### ▶ 07 · Roles & permissions <sub>(1:47)</sub>

Create and edit a role, choose permissions module by module, create a user with that role.



https://github.com/user-attachments/assets/e567a5a4-d429-42bf-87df-d4e5bebd8b83



<a id="video-08"></a>

### ▶ 08 · Super Admin vs Moderator <sub>(1:04)</sub>

Log in as two users with different roles and see how the app changes.



https://github.com/user-attachments/assets/42749f22-d6c0-4c5f-b7c3-5310d166a325



---

## 📸 Screenshots

### At a glance

<div align="center">

| Dashboard | Hero slider | Gallery | Promotions |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/dashboard.jpg" width="200"/> | <img src="screenshots/hero.jpg" width="200"/> | <img src="screenshots/gallery.jpg" width="200"/> | <img src="screenshots/promotion.jpg" width="200"/> |

| Roles | Staff | Academic calendar | Settings |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/role.jpg" width="200"/> | <img src="screenshots/staff.jpg" width="200"/> | <img src="screenshots/calendar.jpg" width="200"/> | <img src="screenshots/settings.jpg" width="200"/> |

</div>

### All screens by module

<details>
<summary><b>📝 Content & dashboard (17 screens)</b></summary>
<br/>

| Notice | Blog | Event | Activity |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/notice.jpg" width="200"/> | <img src="screenshots/blog.jpg" width="200"/> | <img src="screenshots/event.jpg" width="200"/> | <img src="screenshots/activity.jpg" width="200"/> |

| Admission | Exam results | Career | Calendar |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/admission.jpg" width="200"/> | <img src="screenshots/exam_results.jpg" width="200"/> | <img src="screenshots/career.jpg" width="200"/> | <img src="screenshots/calendar.jpg" width="200"/> |

| Gallery | Video & reels | Hero slider | Promotions |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/gallery.jpg" width="200"/> | <img src="screenshots/video.jpg" width="200"/> | <img src="screenshots/hero.jpg" width="200"/> | <img src="screenshots/promotion.jpg" width="200"/> |

| Testimonials | FAQ | Contact inbox | Media library |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/testimonials.jpg" width="200"/> | <img src="screenshots/faq.jpg" width="200"/> | <img src="screenshots/contact.jpg" width="200"/> | <img src="screenshots/media.jpg" width="200"/> |

| Dashboard |
|:---:|
| <img src="screenshots/dashboard.jpg" width="200"/> |

</details>

<details>
<summary><b>🏢 Organization (5 screens)</b></summary>
<br/>

| Cards | Staff | Team | Leadership messages | Education board notices |
|:---:|:---:|:---:|:---:|:---:|
| <img src="screenshots/card.jpg" width="160"/> | <img src="screenshots/staff.jpg" width="160"/> | <img src="screenshots/team.jpg" width="160"/> | <img src="screenshots/leadership_message.jpg" width="160"/> | <img src="screenshots/education_board_notices.jpg" width="160"/> |

</details>

<details>
<summary><b>🎓 Academics (3 screens)</b></summary>
<br/>

| Class routines | Student statistics | Syllabuses |
|:---:|:---:|:---:|
| <img src="screenshots/class_routine.jpg" width="200"/> | <img src="screenshots/student_statistics.jpg" width="200"/> | <img src="screenshots/syllabus.jpg" width="200"/> |

</details>

<details>
<summary><b>⚖️ Compliance (4 screens)</b></summary>
<br/>

| Complaint officer (GRS) | Hotlines & emergency | Information service | MPO information |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/complaint_officer.jpg" width="200"/> | <img src="screenshots/hotline.jpg" width="200"/> | <img src="screenshots/information_service.jpg" width="200"/> | <img src="screenshots/mpo.jpg" width="200"/> |

</details>

<details>
<summary><b>👥 Users & roles (2 screens)</b></summary>
<br/>

| Roles & permissions | Users |
|:---:|:---:|
| <img src="screenshots/role.jpg" width="200"/> | <img src="screenshots/user.jpg" width="200"/> |

</details>

<details>
<summary><b>⚙️ Settings & institute profile (7 screens)</b></summary>
<br/>

| Settings | Integrations | Analytics & tracking | Marketing & ads |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/settings.jpg" width="200"/> | <img src="screenshots/integrations.jpg" width="200"/> | <img src="screenshots/analytics_tracking.jpg" width="200"/> | <img src="screenshots/marketing.jpg" width="200"/> |

| SMS gateway | Institute profile | Institute profile (full page) |
|:---:|:---:|:---:|
| <img src="screenshots/sms_gateway.jpg" width="200"/> | <img src="screenshots/institute_profile.jpg" width="200"/> | <a href="screenshots/institute_profile_full.jpg">Open the full page ↗</a> |

</details>

---

## 🧩 Features

### 🔐 Authentication & session
- **Email and password login with automatic school detection.** The app tries the last-used school first, then the others, and remembers the one that matches.
- **Forgot password:** email → 6-digit OTP (with a resend timer) → verify → new password.
- Users change their own password; admins can reset another user's password.
- **JWT** access and refresh tokens stored with `flutter_secure_storage`.
- **Silent token refresh:** when many requests get a 401 at once, only **one** refresh request is sent. If it fails, the user is logged out and taken to the login screen.
- **Safe logout:** a confirmation dialog, the refresh token is revoked on the server, and every cached screen is cleared, so the next user (maybe from another school) never sees the previous user's data.
- **"Create a Website"** link on the login screen for new schools.

### 📊 Dashboard
- Stat cards (users, blog posts, events, notices), shown according to the user's permissions
- Most visited pages with a chart, and an analytics details screen
- Quick actions grid, latest messages, latest notices, academic calendar, upcoming events
- **Visit Site** button opens the school's live public website
- Light / dark theme toggle
- Each section loads and fails on its own, so one slow section never blanks the screen

### 📝 Content management

| Module | What you can do |
|---|---|
| **Notice** | Rich text, PDF attachment, schedule, archive and bin, bulk actions |
| **Blog** | Categories, rich text editor, cover image, featured posts |
| **Event** | Categories, date and time, location, featured events |
| **Activity** | Categories, image gallery, detail view |
| **Admission** | Applications with status flow, **custom form builder**, deadline, CSV export |
| **Exam Result** | Publish results with participants, pass / fail counts and a PDF |
| **Career** | Job circulars with job type, location, vacancies, deadline |
| **Academic Calendar** | Month view, event types (exam, holiday, festival...), weekend settings |
| **Gallery** | Nested albums, image title, caption and alt text, visibility |
| **Video & Reels** | YouTube link, embed code or uploaded video; long-form and reels; featured |
| **Hero Slider** | Image or solid-color slides, button text and link, **desktop / tablet / mobile preview** |
| **Promotion** | Schedule, CTA, priority, publish / archive / draft, view and click counts, **bin and restore** |
| **Testimonial** | Photo, rating, status, bulk actions |
| **FAQ** | Question and answer, visibility |
| **Contact** | Inbox with read / replied / archived states |
| **Media Library** | Upload images, documents and videos, filter by type, reuse a file anywhere in the app |

### 🏢 Organization
- **Cards:** icon or image display mode
- **Staff:** profile photo, contact details, position, qualification, join date, bio, status (active / inactive / on leave), **departments**
- **Team:** members grouped into sections
- **Leadership messages:** messages from the chairman and other leaders, published or draft
- **Education board notices:** pick a board (Dhaka, Chittagong, Rajshahi...) and fetch its latest official notices

### 🎓 Academics
- **Class routine:** class, section, shift, academic year, days and periods with subject, teacher, time and room, printable PDF, timetable view
- **Student statistics:** enrolled, male, female and active classes by year and program
- **Syllabus:** by year, class and exam, with PDF preview

### ⚖️ Compliance
- **Complaint officer (GRS):** grievance focal point, office hours and working days
- **Hotlines & emergency:** categories (anti-corruption, health, government services...) with status
- **Information service:** information officer and desk details
- **MPO information:** accreditation status, EIIN, gazette details, MPO and non-MPO teacher counts

> Compliance pages open in a **view-only mode**; tapping the pencil unlocks the form, so information is not changed by accident.

### 👥 User management
- **Roles:** create and edit roles and pick permissions **module by module** (search, select all per module)
- **Users:** create users, assign a role, activate or deactivate, view details, reset passwords, bulk actions

### 🏫 Institute profile
Visual identity · General information (EIIN, school code, type, division, district...) · Key metrics · Infrastructure · About, mission and vision

### ⚙️ Settings
Profile · General settings · Billing & subscription · Referral program · **Custom domain** · Integrations (**Google Analytics 4, Google Tag Manager, Meta Pixel, Conversions API, SMS gateway**) · SEO & social sharing · Security · Appearance & themes

---

## 🛡 Role-based access

The same app looks different for each role. Below, the **Super Admin** sees every module, the *Total Users* card and the *Institution* tab. The **Moderator** sees only the modules their role allows, and fewer settings.

<div align="center">
<img src="assets/roles_compare.png" alt="Super Admin and Moderator views side by side" width="100%"/>
</div>

How it works:
- The server sends the menu and settings each role may see.
- A `403` response marks that action as denied (`DeniedActions`). The screen shows **Access Denied** with **Retry**, and the matching buttons show a clear "You do not have permission" message instead of failing silently.
- Permissions come back by themselves when the server allows the action again.

---

## 🛠 Tech stack

| Area | Tools |
|---|---|
| Framework | Flutter, Dart 3 |
| State management | Provider (`ChangeNotifier`), MVVM |
| Networking | `http` with a custom `NetworkApiServices` layer (timeouts, 401 refresh, offline check, multipart upload) |
| Storage | `flutter_secure_storage` (tokens), `shared_preferences` (tenant, cache) |
| Auth | JWT (`jwt_decoder`), refresh-token rotation |
| UI | `sizer`, `shimmer`, `google_fonts`, `fl_chart`, `table_calendar`, `dropdown_button2` |
| Rich text | `flutter_quill`, Quill Delta ↔ HTML |
| Media | `image_picker`, `file_picker`, `video_player`, `video_thumbnail`, `file_saver`, `share_plus`, `url_launcher` |
| Connectivity | `connectivity_plus` |
| Delivery | Shorebird (over-the-air code push) |
| Testing | `flutter_test`, `integration_test`, `mocktail`, HTTP mock client, JSON fixtures |

---

## 🏗 Architecture

The app follows **MVVM** with data moving in one direction:

```mermaid
flowchart LR
    UI["🖼 Screen<br/>(View)"] -->|user action| VM["🧠 ViewModel<br/>(ChangeNotifier)"]
    VM -->|calls| REPO["📦 Repository"]
    REPO -->|HTTP| NET["🌐 NetworkApiServices"]
    NET -->|JSON| API[("☁️ Storio REST API<br/>one subdomain per school")]
    API --> NET --> REPO -->|typed models| VM -->|notifyListeners| UI
```

| Layer | Responsibility |
|---|---|
| **View** | Draws state and starts actions. Handles loading skeleton, data, empty, error and Access Denied states |
| **ViewModel** | Holds screen state. Keeps **list errors and action errors separate**, so a failed save never turns the list into an error page |
| **Repository** | One per feature. Builds URLs and request bodies, and turns JSON into typed models. Tolerates small differences in server responses |
| **NetworkApiServices** | One place for headers, the school's base URL, timeouts, token refresh, offline detection and error mapping (`ApiException`) |

Repositories are passed into view models through the constructor, so each layer can be tested on its own with a fake.

---

## 🔬 Engineering deep dive

### 1. Multi-tenant login without a school picker

```mermaid
sequenceDiagram
    participant U as User
    participant App
    participant S1 as Last-used school
    participant S2 as Other schools
    U->>App: email + password
    App->>S1: try login
    alt credentials match
        S1-->>App: access + refresh token
    else no match
        App->>S2: try the next school
        S2-->>App: access + refresh token
    end
    App->>App: save the school, clear the old school's cache, store tokens
    App-->>U: Dashboard
```

- While trying, the school is changed **only in memory**. It is **saved to disk only after a successful login**.
- When the user's school changes, the previous school's cached data is cleared first.

### 2. Token refresh that holds up under load
- On a 401, a request first checks whether another request **already refreshed** the token, and if so simply retries.
- Otherwise a **single shared refresh** runs and every waiting request uses its result: ten failed requests never trigger ten refreshes.
- A failed refresh logs the user out **once**. Late 401 responses are ignored, so the login screen is never pushed twice.

### 3. Reliability details
- 20-second request timeout, longer for uploads
- Offline requests fail fast with a friendly message and an offline banner
- Dates are shown in local time with a fixed locale, so they read back correctly on phones set to Bangla
- No double submits: Save is disabled while saving, and tapping the current tab or status sends nothing
- Edit forms send only the fields the user changed, so data the form cannot show is never overwritten
- Lists refresh quietly when the app returns to the foreground
- Layout overflows on small phones count as failing tests

---

## 🧪 Testing

Testing is a core part of this project, not an afterthought.

| Layer | Files | What it proves |
|---|---:|---|
| **Widget tests** | 102 | Every screen: loading skeleton, data, empty, error, **403 Access Denied + Retry**, guarded buttons, form validation, correct request body, no double submit, Cancel |
| **Repository tests** | 41 | HTTP method, URL, query, body and parsing; headers and Bearer token; error mapping; offline; refresh-token flow |
| **ViewModel tests** | 41 | Initial state, loading flags and the **exact order of notifications**, success and failure of every action, permission handling |
| **Model tests** | 41 | `fromJson` / `toJson` with a different value in every field, so a swapped mapping fails |
| **Contract tests** | 14 | **Real server responses** parse completely and no server field is silently dropped |
| **Logic, services, utils** | 8 | Helpers, connectivity, session cleanup |
| **Integration tests** | 9 flows | The real app on a device: CRUD flows for Content, Organization, Academics and Users; Compliance; Institute profile; Settings; Profile; edit flows |

**247+ test files in total.**

Key ideas:
- **Fake repositories** backed by a shared in-memory `FakeCrudStore`: widget tests are fast and never touch the network
- **One reusable CRUD runner** (`CrudSpec`): a new feature joins the integration suite with a few lines of config
- **Stable test keys** (`AppKeys`), so tests do not depend on visible text
- Known bugs are written as the **correct** expectation and marked `skip: 'BUG: …'`, so they stay tracked until fixed

```bash
flutter test                       # unit, widget and contract tests
flutter test integration_test/     # end-to-end flows on a device or emulator
```

---

## 📁 Project structure

```text
lib/
├── core/
│   ├── network/        # NetworkApiServices, ApiException, connectivity, navigation
│   ├── storage/        # secure token storage, local cache
│   └── tenant/         # multi-tenant school selection
├── data/
│   ├── model/          # typed models per module
│   └── repository/     # one repository per feature
├── viewModel/          # ChangeNotifier view models per module
├── view/               # screens: content, organization, academics, compliance,
│                       #          user_manage, settings, dashboard, institute profile
├── widget/             # reusable UI: cards, pickers, skeletons, dialogs, editors
├── routes/             # named routes and route arguments
├── utils/              # permissions, theme, keys, date helpers, session cleaner
└── main.dart

test/
├── models/  repositories/  viewmodels/  widget/  contract/
├── fixtures/           # real API responses
└── helpers/            # test harness, fake repositories, matchers

integration_test/
├── crud/               # shared CRUD flow runner
└── *_flow_test.dart    # one file per module
```

---

## 👨‍💻 My role

<!-- Edit this section so it matches exactly what you did. -->

**Flutter Developer @ Brainicon Tech** · *June 2026 – December 2026*

- Built the Flutter admin app: **40+ features across 7 modules**
- Designed the **MVVM architecture** and the shared network layer (token refresh, offline handling, error mapping)
- Built **multi-tenant login** with automatic school detection
- Built the **role-based UI** (Access Denied, guarded actions, role-aware menus and dashboard)
- Wrote the test suite: **247+ test files** and end-to-end integration flows
- Found and fixed production bugs through testing: error-state mix-ups, date locale problems, double submits, layout overflows
- Set up **Shorebird** for over-the-air updates

---

## 🧠 Challenges & what I learned

| Challenge | How I solved it |
|---|---|
| One app for many schools, without asking the user to pick a school | Try schools in a smart order, save only on success, clear the old school's cache on a switch |
| Many requests expiring at the same moment | A single-flight token refresh that every waiting request shares |
| Different permissions for different roles | Treat 403 as data: deny the key, guard the actions, show Access Denied with Retry |
| A failed action wiping out a list | Separate list errors from action errors in every view model |
| Dates breaking on phones set to Bangla | Fixed locale for display, UTC for sending, strict parsing |
| Keeping 40+ features reliable | Layered tests with fakes, contract tests on real responses, one reusable CRUD runner |

---

## 🗺 Roadmap

- [ ] Push notifications for new contact messages and admission applications
- [ ] Bangla language support
- [ ] CI pipeline that runs the full test suite on every push

---

## 📬 Contact

**MD. Taufiqul Islam Shrabon** · Flutter Developer

📧 shrabonewmc009@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/md-taufiqul-islam-shrabon) · 🐙 [GitHub](https://github.com/Shrabonnn)

> 🔒 **Want to see the code?** Email me and I will give you temporary read access to the private repository, or walk you through it live.

---

<div align="center">
<sub>Storio is proprietary software by Brainicon Tech. This repository contains documentation and media only.</sub>
</div>

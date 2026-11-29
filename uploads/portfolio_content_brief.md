# Portfolio Content & Information Architecture Brief

> **Purpose:** This document is the complete content and asset-placement
> brief for an AI agent building Ashutosh Sahu's personal portfolio
> website.
>
> **Important:** This is a content specification, not a visual-design
> brief. Do not infer colors, typography, animations, layouts, or visual
> effects from this document. The implementing agent is responsible for
> the UI, while preserving the information hierarchy and factual
> accuracy below.

------------------------------------------------------------------------

## 1. Portfolio goal and positioning

The portfolio should communicate, within the first few seconds, that
Ashutosh is:

-   A third-year B.Tech Computer Science and Engineering student.
-   A hands-on Android and AI engineer who builds usable software, not
    just demos.
-   Particularly interested in practical GenAI, retrieval-augmented
    generation (RAG), on-device AI, and mobile application engineering.
-   Comfortable connecting AI systems to real applications, backend
    services, cloud infrastructure, and data stores.
-   A co-founder at ViaSpaze, where he works on client software and AI
    products.

### Primary positioning

Use a clear, specific positioning statement such as:

**AI Engineer & Android Developer building practical AI-powered
products.**

Supporting sentence:

**I build mobile applications, RAG systems, and AI-powered software that
connect models, data, and real-world workflows.**

The wording may be refined, but do not replace it with vague phrases
such as "tech enthusiast," "future innovator," or "aspiring developer."

### Intended audiences

The portfolio should make sense to:

1.  AI Engineer / GenAI internship recruiters.
2.  Android / Kotlin developer recruiters.
3.  Engineering managers evaluating practical project experience.
4.  Startup founders and potential clients interested in AI and app
    development.
5.  Hackathon teams and technical collaborators.

Prioritize engineering roles and technical credibility. Client-facing
work at ViaSpaze should support that story without making the portfolio
look like only an agency sales website.

------------------------------------------------------------------------

## 2. Hero section --- what belongs here

The hero section is the first and most important content area. It should
answer four questions immediately:

1.  Who is this person?
2.  What does he do?
3.  What is he strongest at?
4.  What should a visitor do next?

### Required content

-   **Name:** Ashutosh Sahu
-   **Role/title:** AI Engineer & Android Developer
-   **Primary statement:** Builds practical AI-powered products, mobile
    applications, and RAG systems.
-   **Specialization keywords:** Generative AI, RAG, Kotlin, Android,
    Python, on-device AI.
-   **Short supporting summary:** Mention the ability to work across
    mobile frontend, AI integration, backend services, retrieval
    pipelines, and cloud-connected applications.
-   **Primary action:** View projects.
-   **Secondary action:** Contact / Get in touch.
-   **Resume action:** Download resume, only when a current PDF resume
    is available.
-   **Social links:** GitHub and LinkedIn. Add other professional links
    only when verified.

### Hero photo

Use a real, professional photograph of Ashutosh. The user has supplied
personal photos in the conversation for professional portfolio-headshot
preparation.

**Recommended asset location:**

``` text
public/
  images/
    profile/
      ashutosh-sahu-portfolio.jpg
```

If the final edited headshot is supplied under a different filename, use
that actual filename and update the reference. Do not fabricate a file
or assume an image exists.

### Photo handling requirements

-   Use the professional headshot as the main personal image in the
    hero.
-   Keep the original full-resolution image in an assets/source folder
    outside the public build directory if the project supports it.
-   Use an optimized web copy in `public/images/profile/`.
-   Add meaningful alt text: `Portrait of Ashutosh Sahu`.
-   Do not use a random stock developer photo, avatar, generated face,
    or unrelated image.
-   Do not stretch, distort, or crop the face awkwardly.
-   If the image is not present, leave a clearly documented image
    placeholder and ask for the file. Do not silently substitute a stock
    image.

### Do not put in the hero

-   A long biography.
-   Every technology or tool ever used.
-   Full project descriptions.
-   Unverified experience claims, client counts, user counts, revenue,
    or performance statistics.
-   Generic claims such as "world-class," "expert in everything," or
    "10x developer."

------------------------------------------------------------------------

## 3. About section

The About section should explain the person's engineering focus and how
the different areas connect.

### Include

-   Third-year B.Tech CSE student at Guru Ghasidas Vishwavidyalaya
    (GGV), Bilaspur.
-   Interest in building practical AI products and mobile applications.
-   Strong working focus on Kotlin and Android development.
-   Experience integrating AI models and retrieval systems into
    applications.
-   Backend and cloud exposure through Python services and platforms
    such as Firebase, Google Cloud, AWS, and Cloudflare.
-   Co-founder work at ViaSpaze, including client projects and the
    Pragya chatbot product.
-   Preference for building complete working systems: application
    interface, backend, AI pipeline, storage, and deployment.

### Suggested About copy

"I'm Ashutosh Sahu, a Computer Science and Engineering student at Guru
Ghasidas Vishwavidyalaya. I work across Android development and applied
AI, with a focus on turning models and engineering ideas into useful
products.

My work includes Kotlin-based Android applications, retrieval-augmented
generation systems, on-device AI experiments, and Python backend
services. I'm especially interested in how AI can work reliably inside
real applications --- with useful retrieval, grounded responses,
privacy-aware data handling, and practical deployment.

Alongside my academic work, I co-founded ViaSpaze, where I contribute to
mobile, web, and AI-powered software projects."

The agent may edit for flow, but must preserve the meaning and avoid
inventing personal details.

------------------------------------------------------------------------

## 4. Skills section --- organize by capability

Do not show one undifferentiated wall of technology logos. Group skills
by what Ashutosh uses them to build.

### A. Programming languages

-   Kotlin
-   Python
-   C++

Only label a language "advanced" or "expert" if the portfolio owner
confirms that level. Kotlin is a particularly strong working skill; do
not automatically assign proficiency labels to every other language.

### B. Android and mobile engineering

-   Android development
-   Jetpack Compose
-   MVVM
-   Kotlin Coroutines
-   Firebase integration
-   Android application architecture

### C. Generative AI and retrieval systems

-   Retrieval-Augmented Generation (RAG)
-   Embeddings and semantic search
-   Hybrid retrieval concepts
-   Vector search
-   RAG evaluation
-   Grounded answers and citations
-   Prompting and model integration
-   Multimodal RAG (project/research exposure; describe accurately)

### D. Machine learning and on-device AI

-   Gemma 2B integration
-   MediaPipe
-   TensorFlow / TensorFlow Lite
-   OpenCV
-   ML Kit OCR
-   On-device inference experiments
-   Sentence Transformers / Universal Sentence Encoder (USE)

### E. Backend and APIs

-   Python backend services
-   FastAPI
-   REST API integration
-   Streamlit

### F. Data, search, and storage

-   Pinecone
-   ObjectBox
-   Firebase / Firestore
-   Full-text search concepts, including FTS5
-   HNSW vector indexing

### G. Cloud and deployment

-   Firebase
-   Google Cloud Platform
-   AWS
-   Cloudflare / R2
-   Vercel
-   Netlify
-   Docker (learning and implementation experience; do not imply
    production-scale expertise without evidence)

### Skill presentation rules

-   Show skills that are supported by actual projects or work.
-   Distinguish hands-on experience from tools currently being learned.
-   Avoid listing every library ever installed.
-   Do not claim Kubernetes, production MLOps, large-scale distributed
    systems, or advanced cloud architecture as professional expertise
    unless independently verified.
-   Link a skill to a relevant project where possible.

------------------------------------------------------------------------

## 5. Featured projects --- the core of the portfolio

Projects should be the strongest evidence of engineering ability. Each
project entry should answer:

1.  What problem does it solve?
2.  What did Ashutosh personally build?
3.  What is the technical approach?
4.  What technologies were used?
5.  What is the current status?
6.  Where can someone inspect or try it?

Every project should have a dedicated detail page or a sufficiently
complete project section.

### Standard project information template

For each project, store:

-   Project name
-   One-line description
-   Problem / motivation
-   Solution
-   Ashutosh's role and exact contribution
-   Architecture overview
-   Key engineering decisions
-   Technology stack
-   Important features
-   Results / measurable outcomes (only verified figures)
-   Current status
-   GitHub repository URL
-   Live demo URL, if available
-   Screenshots / diagrams / videos
-   Date or period
-   Team members and attribution, where relevant

Do not invent repository URLs, live demos, metrics, user counts, or
screenshots.

### Project 1 --- VitalVault

**Positioning:** Offline-first AI healthcare information application /
privacy-conscious on-device AI project.

**Problem to explain:** Healthcare information may be difficult to
search and understand, while sending personal information to remote AI
services can create privacy and connectivity concerns.

**What to explain:** - The application explores on-device AI and local
retrieval for healthcare-related information. - Gemma 1.1 2B INT4 was
integrated for local language-model inference using llama.cpp /
MediaPipe-related tooling as applicable to the final implementation. -
ObjectBox was used for local vector storage and HNSW search. - FTS5 was
used for full-text search. - ML Kit OCR was used to extract text from
document images. - Android Keystore was part of the security approach. -
The project was tested on a Motorola Edge 60 Pro.

**Technology keywords:** Kotlin, Android, Gemma 1.1 2B, INT4, llama.cpp,
MediaPipe, ObjectBox, HNSW, FTS5, ML Kit OCR, Android Keystore.

**Important accuracy rules:** - Confirm which inference runtime was used
in the final build before presenting llama.cpp and MediaPipe as
simultaneous production components. - Do not claim medical diagnosis,
clinical validation, regulatory approval, or replacement of a doctor. -
Describe it as an informational / experimental application unless the
project owner confirms otherwise. - Add a system architecture diagram
showing document input, OCR, local indexing/retrieval, model inference,
and response flow if an accurate diagram is available. - Credit
collaborators and faculty appropriately in the detailed project page.

**Repository known from prior project context:**
`https://github.com/bluedorsey/VitalVault`

### Project 2 --- Pragya (ViaSpaze)

**Positioning:** Multi-tenant RAG chatbot product for businesses and
domain-specific knowledge.

**Product context:** Pragya is a ViaSpaze product / SaaS project. It
lets an owner add knowledge sources, test a chatbot, publish it, and let
visitors ask questions with source citations.

**Features to explain:** - Knowledge ingestion from uploaded documents,
pasted text, and URLs. - Retrieval-augmented question answering. -
Hybrid retrieval approach, where implemented. - Source-grounded answers
and citations. - Abstention / guardrails for questions the knowledge
base cannot answer. - Tenant separation using Pinecone namespaces and
metadata filters such as tenant and chatbot identifiers. - Owner
workflow for adding sources, testing, and publishing a chatbot. -
Visitor-facing chat experience. - Basic conversation analytics, if still
accurate.

**Technology keywords:** Python, Gemini API, embeddings, Pinecone, RAG,
vector search, Firestore, Vercel, FastAPI / Python runtime (confirm
exact deployment architecture), Cloudflare R2, semantic caching (only if
implemented).

**What the detailed page should explain:** - Ingestion pipeline. -
Chunking and embedding. - Indexing and tenant isolation. - Retrieval and
context assembly. - Answer generation. - Citation generation. -
Abstention and evaluation. - Deployment and cost/performance
considerations.

**Accuracy rules:** - Do not claim OAuth/token-vault integrations are
implemented unless they have since been completed. - Do not describe
planned CRM, booking, POS, Google Sheets, or other integrations as
current features. - Separate implemented features, in-progress work, and
roadmap. - Do not claim enterprise-grade security or compliance
certification without evidence. - Include a product demo only if a
working, shareable demo exists.

**Suggested attribution:** "Built as part of ViaSpaze."

### Project 3 --- VISHWAKARMA

**Positioning:** Kotlin-based training application for mason skills /
construction learning.

**Context:** A mobile application project associated with PMAY-G /
VISHWAKARMA work. It is not to be represented as a college academic
project unless that is factually correct.

**What to explain:** - Android application development using Kotlin. -
Jetpack Compose / Android UI implementation where applicable. - Firebase
Authentication with OTP. - Firestore integration. - Hindi-language user
experience. - Training content involving 3D models and videos. - Cloud
asset delivery / Cloudflare R2 where applicable. - Application packaging
and performance considerations.

**Technology keywords:** Kotlin, Android, Jetpack Compose, Firebase
Authentication, Firestore, Cloudflare R2, 3D assets, video delivery.

**Accuracy rules:** - State Ashutosh's exact contribution, not the whole
team's work. - Do not claim 10--15 lakh downloads as achieved; this was
a target, not a verified result. - Do not claim a public launch or
download count unless confirmed. - Do not expose private project
infrastructure, credentials, internal endpoints, or confidential client
information. - Clarify the relationship to the organization/client and
obtain permission before publishing confidential details.

### Project 4 --- ViaSpaze client engineering

**Positioning:** Real-world software delivery through a software and AI
services venture.

**Role:** Co-founder; AI engineering and application development
contributions.

**Services context:** - Websites - Mobile applications - AI agents -
Custom software - Intelligent automation - Management systems

**How to present it:** Use a concise experience entry and select a few
representative projects as case studies. Avoid turning the portfolio
into a long list of unverified client claims.

**Known business achievement context:** ViaSpaze has reported completing
six projects in a three-month period and revenue figures have been
discussed. Before publishing any financial figure, confirm the exact
period, amount, whether it is gross revenue or personal income, and
whether it is appropriate to disclose publicly. If not confirmed, omit
revenue and use verified delivery metrics instead.

**Suggested experience title:** "Co-founder --- ViaSpaze"

**Describe the work as:** "Contribute to the engineering and delivery of
mobile applications, AI-powered products, websites, and custom software
for real-world use cases."

### Additional projects

Add additional projects only when there is enough evidence to explain
the problem, implementation, and Ashutosh's contribution. Do not pad the
portfolio with tutorial clones or incomplete experiments just to
increase project count.

------------------------------------------------------------------------

## 6. Experience section

Use a chronological experience section separate from the projects
section.

### ViaSpaze

-   **Organization:** ViaSpaze
-   **Role:** Co-founder
-   **Focus:** AI engineering, application development, and software
    delivery.
-   **Description:** Building and delivering mobile, web, AI, and custom
    software solutions.
-   **Website:** `https://viaspaze.in`
-   **Start date:** Confirm exact month and year before publishing.

### NIT Raipur internship / project experience

Prior context includes a draft title of "App Developer & Project Intern"
for NIT Raipur VISHWAKARMA work, involving Kotlin frontend and Python
backend services across cloud platforms.

**Before publishing, verify:** - Whether the internship was formally
confirmed and completed. - Exact organization / department name. - Exact
title. - Start and end dates. - Whether the work was internship work, a
project engagement, or an offer. - Which cloud services were actually
used.

Do not present an expected offer or delayed start as completed
employment. If confirmed, describe the work accurately, including Kotlin
frontend and Python backend contributions.

### Student leadership --- GDGC GGV

Prior context identifies an AI/ML and Data Science Co-Lead role in the
Google Developer Groups on Campus community at GGV.

**Potential details to include, after confirmation:** - Role: AI/ML &
Data Science Co-Lead. - Activities: workshops, peer learning, and
technical community initiatives. - Reported impact: 5+ workshops and
200+ community members reached / engaged. Confirm the measurement before
publication.

Keep the description focused on technical leadership, organizing,
teaching, and community contribution.

------------------------------------------------------------------------

## 7. Education section

Include:

-   **Degree:** Bachelor of Technology (B.Tech)
-   **Branch:** Computer Science and Engineering
-   **Institution:** Guru Ghasidas Vishwavidyalaya (GGV), Bilaspur,
    Chhattisgarh
-   **Current status:** Third-year student (verify current year/semester
    before publishing)
-   **CGPA:** Previously reported around 7.44 / 7.5. Confirm the latest
    official CGPA and the institution's grading format before displaying
    it.

School education can be included in a compact subsection if useful:

-   Sri Sankara Vidyalaya, Sector 10, Bhilai.

Do not let school details take more space than university, engineering
work, or projects.

------------------------------------------------------------------------

## 8. Achievements and leadership

Potential entries from prior information:

-   CGPET examination: 67th rank. Confirm the exact exam name, year,
    category, and rank wording before publication.
-   AITHON hackathon finalist. Confirm event name, year, category, and
    whether this was an individual or team result.
-   GDGC-GGV AI/ML & Data Science Co-Lead.
-   ViaSpaze co-founder and project delivery experience.

For every achievement, include the event/organization, year, result, and
a short explanation. Do not publish an achievement if the exact wording
cannot be verified.

------------------------------------------------------------------------

## 9. Resume section

Provide a clear resume access point.

### Required asset

``` text
public/
  documents/
    Ashutosh_Sahu_Resume.pdf
```

Use the actual current resume file. If the file does not exist, do not
create a fake download link or a placeholder PDF.

### Resume rules

-   Resume should be consistent with the portfolio.
-   Dates, titles, CGPA, and achievement wording must match.
-   Use a current, ATS-readable PDF.
-   Keep the resume link separate from the GitHub and LinkedIn links.
-   Do not embed private phone numbers or email addresses in public
    source files if the owner has not approved them for publication.

------------------------------------------------------------------------

## 10. Contact section

The contact section should make it easy for recruiters and collaborators
to reach Ashutosh.

### Include

-   Professional email address --- ask the owner to confirm the address
    to publish.
-   LinkedIn profile --- use the verified profile URL.
-   GitHub profile --- `https://github.com/bluedorsey`
-   ViaSpaze website --- `https://viaspaze.in`, where relevant.
-   Optional contact form, only if it has a working backend and privacy
    handling.

### Do not

-   Invent an email address.
-   Invent LinkedIn URLs.
-   Publish personal phone numbers without explicit approval.
-   Add non-working contact forms or fake success states.

------------------------------------------------------------------------

## 11. External links and proof

The portfolio should prioritize verifiable evidence.

### Recommended links

-   GitHub profile: `https://github.com/bluedorsey`
-   VitalVault repository: `https://github.com/bluedorsey/VitalVault`
-   ViaSpaze website: `https://viaspaze.in`

### Add after verification

-   LinkedIn profile.
-   Pragya demo / product URL.
-   Individual project repositories.
-   App store listing, if publicly released.
-   Hackathon result page.
-   Resume PDF.
-   Technical articles, talks, or presentations.

Every external link must be tested. Do not create links based on guessed
repository names or assumed deployment URLs.

------------------------------------------------------------------------

## 12. Image, media, and document asset structure

Use a predictable folder structure so that the website and future edits
are maintainable.

``` text
portfolio/
├── public/
│   ├── images/
│   │   ├── profile/
│   │   │   └── ashutosh-sahu-portfolio.jpg
│   │   ├── projects/
│   │   │   ├── vitalvault/
│   │   │   │   ├── overview.png
│   │   │   │   ├── architecture.png
│   │   │   │   └── app-screen-01.png
│   │   │   ├── pragya/
│   │   │   │   ├── overview.png
│   │   │   │   ├── ingestion-flow.png
│   │   │   │   └── chat-demo.png
│   │   │   └── vishwakarma/
│   │   │       ├── overview.png
│   │   │       └── app-screen-01.png
│   │   └── achievements/
│   │       └── [verified-event-proof].jpg
│   ├── documents/
│   │   └── Ashutosh_Sahu_Resume.pdf
│   └── videos/
│       └── [project-demo-video]
├── src/
│   └── [application source]
└── PORTFOLIO_CONTENT.md
```

### Asset rules

-   `profile/`: only approved personal profile photos.
-   `projects/`: screenshots and diagrams belonging to the named
    project.
-   `achievements/`: certificates or event proof that can legally and
    appropriately be shared.
-   `documents/`: public resume and other approved documents.
-   `videos/`: short demos that are owned by the portfolio owner or
    approved for public use.
-   Use descriptive, lowercase filenames.
-   Keep original editable diagrams outside the public folder if they
    contain private information.
-   Compress images for web delivery without making text in screenshots
    unreadable.
-   Add alt text for meaningful images.
-   Do not place API keys, `.env` files, credentials, private client
    documents, or unredacted user data in `public/`.

------------------------------------------------------------------------

## 13. Suggested website information architecture

This is the recommended content order. The implementing agent may choose
the actual navigation and page composition.

1.  **Hero** --- name, role, strongest capabilities, concise value
    statement, photo, primary actions.
2.  **About** --- background, engineering approach, and current focus.
3.  **Skills** --- grouped by engineering capability.
4.  **Featured Projects** --- strongest 3--4 projects, with detailed
    case studies.
5.  **Experience** --- ViaSpaze, verified internship/project roles, and
    leadership.
6.  **Achievements** --- verified competition results, ranks, and
    community impact.
7.  **Education** --- degree, institution, and verified academic
    information.
8.  **Resume** --- downloadable current PDF.
9.  **Contact** --- verified professional links and contact method.

Projects and evidence should receive more attention than generic
personal biography.

------------------------------------------------------------------------

## 14. Project case-study content checklist

Every detailed project page should use this order:

### 1. Overview

Explain the product in two or three sentences.

### 2. Problem

Describe the real user or engineering problem.

### 3. Goals and constraints

Mention platform, connectivity, privacy, latency, cost, scale, or
usability constraints only when relevant and factual.

### 4. My role

Be precise about what Ashutosh personally implemented and what teammates
or other contributors implemented.

### 5. Architecture

Explain the system from input to output. Include a diagram only if it
accurately represents the implementation.

### 6. Implementation

Describe the most important engineering work, not every small task.

### 7. Technical decisions

Explain why a particular model, database, framework, or architecture was
selected.

### 8. Results

Use measurable outcomes only when supported by evidence. If no verified
metric exists, explain the working result qualitatively.

### 9. Challenges and lessons

Show engineering judgment: what failed, what changed, and what was
learned.

### 10. Links

Provide repository, demo, documentation, or video links that have been
tested and approved for public access.

------------------------------------------------------------------------

## 15. Content accuracy and privacy rules for the AI agent

These rules are mandatory.

1.  Never invent job titles, internships, employers, clients, dates,
    achievements, metrics, downloads, revenue, user counts, or
    performance improvements.
2.  Treat targets as targets, not achieved outcomes.
3.  Treat planned features as roadmap, not shipped features.
4.  Distinguish personal contributions from team contributions.
5.  Do not claim expert-level proficiency based only on a technology
    appearing in a project.
6.  Do not expose credentials, API keys, tokens, private endpoints,
    private client data, or personal records.
7.  Do not publish private project details without permission.
8.  Do not claim medical, financial, legal, or security certifications
    that do not exist.
9.  Do not add fabricated testimonials, client logos, company
    endorsements, or recruiter quotes.
10. If a fact is uncertain, mark it as `[OWNER TO CONFIRM]` in the
    content source and do not publish it until confirmed.
11. If an asset is missing, mark it as `[ASSET REQUIRED]`; do not
    substitute unrelated imagery.
12. Keep dates and metrics consistent across the portfolio, resume,
    GitHub, and LinkedIn.
13. Do not describe Ashutosh as a senior engineer. Present him as a
    student and hands-on builder with practical project and co-founder
    experience.
14. Do not use "aspiring" or "enthusiast" as the main professional
    identity.

------------------------------------------------------------------------

## 16. Items the portfolio owner must confirm before launch

The implementing agent should maintain a short content-verification
checklist and not publish uncertain fields.

-   [ ] Final professional headshot file supplied and approved.
-   [ ] Current resume PDF supplied.
-   [ ] Public email address confirmed.
-   [ ] LinkedIn URL confirmed.
-   [ ] Current CGPA confirmed.
-   [ ] Current academic year / semester confirmed.
-   [ ] ViaSpaze start date and public role wording confirmed.
-   [ ] ViaSpaze project/revenue metrics confirmed or omitted.
-   [ ] NIT Raipur internship status, title, dates, and contribution
    confirmed.
-   [ ] GDGC role, workshop count, and community impact confirmed.
-   [ ] CGPET rank wording and year confirmed.
-   [ ] AITHON finalist details confirmed.
-   [ ] VitalVault technology/runtime details and collaborator credits
    confirmed.
-   [ ] Pragya feature status and public demo URL confirmed.
-   [ ] VISHWAKARMA role, permission to disclose, and public screenshots
    confirmed.
-   [ ] All GitHub, demo, and social links tested.
-   [ ] All project screenshots checked for secrets and private
    information.

------------------------------------------------------------------------

## 17. Final instructions to the website-building AI agent

Use this file as the source of truth for portfolio content and
information placement.

-   Build the site around the professional identity **AI Engineer &
    Android Developer**.
-   Make the hero immediately communicate what Ashutosh builds and what
    he is strongest at.
-   Use the supplied professional photo at
    `public/images/profile/ashutosh-sahu-portfolio.jpg`, or update the
    path to match the real supplied asset.
-   Give featured projects enough detail to demonstrate actual
    engineering ability.
-   Keep skills grouped by capability and connect them to project
    evidence.
-   Separate work experience, project work, education, and achievements.
-   Provide a working resume link only if the PDF exists.
-   Use only verified contact and external links.
-   Keep uncertain facts out of the published website.
-   Preserve the distinction between shipped, in-progress, and planned
    work.
-   Do not invent content to fill empty sections. Ask the owner for
    missing facts or omit the section until it can be completed.
-   This document intentionally contains no visual design system. Make
    independent UI decisions without changing the factual content or
    information hierarchy.

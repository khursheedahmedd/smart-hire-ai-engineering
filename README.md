# Smart Hire AI

**An AI recruitment platform that takes a role from job description to a ranked shortlist and a first-round interview report.**
 
Built by **Khursheed Ahmed**, AI Engineer and Full Stack Developer, Founder of Smart Hire AI.
Open to remote AI Engineer and Full Stack roles: [khursheed6577@gmail.com](mailto:khursheed6577@gmail.com)
 
▶ **[Watch the 90-second demo](https://youtu.be/MvpT-2aDRUQ)** · 🌐 **[smarthireai.online](https://www.smarthireai.online/)**
 
> This is a showcase repository. The product source code is private. I'm happy to walk through the architecture and code decisions in an interview.
 
## The problem
 
One role can draw hundreds of applications. Reading them all and phone-screening the good ones takes days, and the shortlist still depends on who got read first.
 
## What I built
 
| Area | What it does |
|---|---|
| **Job setup** | Turns a pasted or uploaded job description into a filled-in campaign |
| **Custom rubrics** | Weighted criteria, sub-criteria, deal-breakers and reusable templates |
| **Resume screening** | 0–100% match score with reasoning for every criterion |
| **Human feedback loop** | A recruiter corrects a score and the whole campaign is re-evaluated |
| **Semantic search** | Natural-language search across the candidate database |
| **AI voice interviews** | Real-time interviews in 13 languages that adapt to the resume and answers |
| **Proctoring** | Face, tab-switch, fullscreen and multi-monitor detection, with recording |
| **Interview reports** | Competency scores backed by quotes from the transcript |
| **Outreach** | AI screening conversations over WhatsApp and voice calls |
| **Hiring workflow** | Career page embed, team permissions, Zoom scheduling and email templates |
 
## Architecture
 
```mermaid
flowchart LR
    R[Recruiter] --> W[Next.js web app]
    C[Candidate] --> W
    W --> A[Backend API]
    A --> S[Resume RAG service]
    A --> D[(Neon Postgres)]
    A --> Q[(Upstash Redis)]
    A --> V[Vapi voice AI]
    A --> M[WhatsApp and email]
    A --> Z[Zoom]
```
 
## Tech stack
 
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **AI:** resume parsing and RAG-based screening, rubric evaluation, semantic search
- **Voice:** Vapi, with ElevenLabs and Azure voices
- **Data:** Neon (Postgres), Upstash Redis
- **Infrastructure:** Railway
- **Integrations:** WhatsApp, Zoom, Resend and Gmail/SMTP, Google sign-in
## Who it is for

| Person | What they can do |
| --- | --- |
| Recruiter (HR) | Create campaigns, screen, interview, decide |
| Guest reviewer | Join one campaign, with only the permissions they were given |
| Candidate | Apply, track status, build a resume, practice an interview |
| University placement team | Run drives and see student progress |
| Platform admin | Manage customer accounts |

## The workflow

1. **Open a role.** Title, location, salary, skills, responsibilities, and a public or private apply page.
2. **Set the bar.** A weighted rubric (skills, experience, communication, or whatever the role actually needs), plus optional hard gates such as notice period or location.
3. **Take applications.** One resume at a time, a public apply form, or a bulk upload that is parsed and scored in the background.
4. **Screen the CV.** Every application gets a match score, per-criterion notes, and a written reason. Auto-reject is optional and threshold-based.
5. **Run the first interview.** A timed voice interview, with the recruiter's own questions when they want them. The session is recorded and transcribed.
6. **Score the interview separately.** Competency scores and a hiring signal come from what the candidate said, not from the resume score.
7. **Decide with other people.** Notes, status changes, guest access, and a report a hiring manager can read without opening the raw transcript.

CV score and interview score stay separate on purpose. They answer different questions.

## How it is put together

```text
Browser
  Recruiter app, candidate app, public apply page, voice interview
        |
        v
Next.js 14  (App Router, TypeScript)
  UI, sign-in, and a backend-for-frontend
  Redis cache in front of hot reads
        |
        v
Hiring API  (FastAPI, PostgreSQL)
  Campaigns, applications, interviews, outreach,
  credits, university placement, notifications
        |
        v
AI service  (FastAPI)
  Resume extraction, embeddings, rubric screening,
  interview analysis, candidate comparison
        |
        +-- Language models (Groq and OpenRouter, chosen per task)
        +-- Document extraction for messy PDFs and Word files
        +-- Voice interviews (Vapi)
```

The Next.js app does not talk to the models directly for scoring. It calls the hiring API. The hiring API calls the AI service. That split is what lets me change a model, re-run a score, or queue a bulk upload without rewriting the screens.

PostgreSQL holds the source of truth. Redis caches application lists and detail pages, with an explicit bypass when a recruiter needs the score that was just written. Long work (bulk parsing, re-scoring a campaign) runs on a background worker so a serverless timeout cannot cut it off halfway.

## Engineering I would walk through in an interview

**Rubrics are data, not a prompt I edit by hand.**  
A recruiter builds criteria, weights, sub-criteria, and pass thresholds. The screening service turns that structure into the evaluation, checks that weights still mean what they should, and writes a score per criterion plus an overall match. When a recruiter says the model got someone wrong, that feedback is stored and fed into the next run.

**A failed interview is a real state.**  
If the call drops or scoring does not finish, the product does not invent a score. It stores the transcript and shows the recruiter that this attempt has no hiring signal. Scoring can be run again from that transcript. A deadline on the candidate's invite link blocks a new attempt. It does not block saving a score for an interview that already happened.

**Two models, two jobs.**  
Resume extraction and interview reasoning do not want the same model. The AI service routes document work and reasoning work separately, and can switch providers without a frontend change.

**Bulk upload is a job, not a request.**  
Dozens of resumes means parse, embed, and score. That work is queued, tracked, and retried. The recruiter sees progress instead of a spinner that dies at 60 seconds.

**Permissions are per campaign.**  
Guest reviewers do not get the whole company. Collaboration is an invite to one role, with separate rights to view, comment, or change status.

**Search is semantic, then explained.**  
Parsed resumes are embedded so a recruiter can ask questions across a pool ("who has led outbound sales in a new market?"), compare a shortlist, and still land back on the structured rubric score rather than a vibe.

## What is actually in the product

- Campaign builder with drafts, public links, and an embeddable jobs page
- Custom evaluation rubrics and reusable templates
- Resume parsing and rubric screening, including hard-constraint rejects
- Bulk resume processing with background jobs
- Voice interviews with recruiter-written questions, transcripts, and recordings
- Interview reports: competency scores, communication, and a hiring recommendation
- Practice interviews on the candidate side
- Notes, status pipeline, and guest collaboration
- Outreach campaigns and conversation history
- Candidate profiles, resume builder, and application tracking
- Credits, packages, and subscriptions
- University placement views for drives and students
- A browser extension for saving candidates from external job boards into a campaign
- In-app notifications when an interview finishes or fails
- Email OTP, Google sign-in, and role-based sessions

## Stack

| Layer | Choice |
| --- | --- |
| Product UI | Next.js 14, React 18, TypeScript, Tailwind, Radix |
| Auth | NextAuth, OTP, Google OAuth, role checks on every protected route |
| Hiring API | FastAPI, SQLAlchemy, PostgreSQL |
| AI service | FastAPI, structured prompts, embeddings, background jobs |
| Models | Groq and OpenRouter, split by task |
| Voice | Vapi, in the browser |
| Documents | PDF and Word extraction, with a fallback parser when the primary extractor fails |
| Cache and limits | Redis |
| Data model | Campaigns, applications, interview reports, rubrics, outreach, credits, university placement |

## How I work, visible in this system

- I separate product state from model output. A score is a record with a status, not a blob the UI has to guess about.
- I keep the recruiter's rules in the database. Changing a rubric does not require a deploy.
- I design the failure path before the happy path. Unscored interviews, partial uploads, and expired links each have a defined outcome.
- I put a cache in front of slow reads, and I give the UI a way to ignore it when the underlying record just changed.
- I cut the system on service boundaries so the screen, the system of record, and the model can move independently.

## Scope

I designed the domain, built the recruiter and candidate applications, and built the APIs that screen resumes and score interviews. The production codebase is private because it contains customer data paths, keys, and hiring records. I can walk through architecture, data model, and scoring decisions on a call, or in a private code review.

---

If you are hiring for product engineering, applied AI, or a full-stack role that has to survive real users, this is the system I would use to show the work.

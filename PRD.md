# AI-Powered Placement Management Platform
## Product Requirement Document (PRD)

> **Version:** 1.0 | **Date:** June 4, 2026 | **Status:** Draft

---

## 1. Executive Summary

An intelligent, end-to-end placement management platform that leverages AI to automate resume screening, match candidates to opportunities, predict placement outcomes, and streamline the entire campus recruitment lifecycle for universities, students, and recruiters.

**Vision:** Eliminate manual inefficiencies in campus placements by delivering an AI-first platform that maximizes placement rates while minimizing administrative overhead.

---

## 2. Stakeholder Analysis

### 2.1 Stakeholder Map

| Stakeholder | Role | Interest Level | Influence | Key Needs |
|------------|------|---------------|-----------|-----------|
| **Students** | Primary User | 🔴 High | Medium | Job discovery, application tracking, AI resume feedback, interview prep |
| **Training & Placement Officer (TPO)** | Platform Admin | 🔴 High | 🔴 High | Dashboard analytics, drive management, bulk communications, compliance reports |
| **Company Recruiters** | Primary User | 🔴 High | 🔴 High | Talent pool access, ATS integration, shortlisting automation, scheduling |
| **University Administration** | Sponsor | Medium | 🔴 High | Placement statistics, ROI metrics, accreditation compliance data |
| **Department HODs** | Advisor | Medium | Medium | Department-wise analytics, student readiness reports |
| **Alumni** | Mentor/Referrer | Low | Low | Mentorship portal, referral pipelines |
| **IT Infrastructure Team** | Support | Medium | Medium | System uptime, security compliance, integration APIs |
| **Parents/Guardians** | Observer | Low | Low | Transparency in placement process, notification updates |

### 2.2 Stakeholder Communication Plan

| Stakeholder | Method | Frequency |
|------------|--------|-----------|
| Students | In-app notifications, Email, SMS | Real-time |
| TPO | Dashboard, Weekly digest email | Daily/Weekly |
| Recruiters | Portal notifications, Email | Per-drive basis |
| Administration | Monthly PDF reports | Monthly |

---

## 3. User Stories

### 3.1 Student Persona

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| US-01 | As a student, I want to upload my resume and get AI-powered feedback so I can improve before applying. | Must | Resume parsed within 10s; feedback covers formatting, keywords, and ATS compatibility score. |
| US-02 | As a student, I want to browse placement drives filtered by branch, CTC, and company type. | Must | Filters work correctly; results paginated; drives sorted by deadline. |
| US-03 | As a student, I want to track all my applications in one dashboard with real-time status updates. | Must | Status updates within 5 minutes of recruiter action; shows Applied → Shortlisted → Interview → Offer pipeline. |
| US-04 | As a student, I want AI-recommended jobs based on my skills and preferences. | Should | Recommendations refresh daily; minimum 80% relevance score based on skill matching. |
| US-05 | As a student, I want mock interview practice with AI-generated questions for my target role. | Could | Questions generated based on job description; covers technical + HR rounds. |

### 3.2 TPO Persona

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| US-06 | As a TPO, I want to create and manage placement drives with eligibility criteria. | Must | Drive creation under 5 min; auto-filters eligible students; sends bulk notifications. |
| US-07 | As a TPO, I want a real-time analytics dashboard showing placement statistics. | Must | Displays placed vs unplaced, branch-wise stats, CTC distribution, company-wise counts. |
| US-08 | As a TPO, I want to generate compliance reports for university accreditation (NAAC/NBA). | Should | One-click PDF/Excel export; covers all required placement metrics. |
| US-09 | As a TPO, I want to manage company relationships with a built-in CRM. | Should | Company profiles with history, contact persons, past hiring data, ratings. |
| US-10 | As a TPO, I want AI predictions for expected placement rates each semester. | Could | Prediction model with 85%+ accuracy; factors in historical data + market trends. |

### 3.3 Recruiter Persona

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| US-11 | As a recruiter, I want to post job openings with detailed role descriptions and eligibility. | Must | Form supports rich text, skill tags, CTC range, branch filters. |
| US-12 | As a recruiter, I want AI-ranked candidate shortlists based on job requirements. | Must | Ranking algorithm considers skills, CGPA, projects, certifications; explainable scores. |
| US-13 | As a recruiter, I want to schedule interviews with calendar integration. | Should | Google Calendar / Outlook sync; auto conflict detection; student notifications. |
| US-14 | As a recruiter, I want to conduct and evaluate online assessments through the platform. | Should | Supports MCQ, coding challenges, and subjective questions; auto-grading for MCQ/code. |
| US-15 | As a recruiter, I want analytics on my hiring funnel (views → applications → shortlist → offers). | Could | Visual funnel chart; export capability; comparison across drives. |

### 3.4 Admin Persona

| ID | User Story | Priority | Acceptance Criteria |
|----|-----------|----------|-------------------|
| US-16 | As an admin, I want role-based access control for all platform users. | Must | Four roles: Admin, TPO, Student, Recruiter; granular permissions per module. |
| US-17 | As an admin, I want audit logs for all critical actions on the platform. | Must | Logs capture user, action, timestamp, IP; searchable and exportable. |
| US-18 | As an admin, I want to configure platform settings (academic year, branches, policies). | Must | Settings applied globally; changes reflected immediately. |
| US-19 | As an admin, I want automated backup and disaster recovery mechanisms. | Should | Daily automated backups; recovery tested quarterly; RPO < 24 hours. |
| US-20 | As an admin, I want to monitor system health and performance metrics. | Could | Dashboard shows uptime, API latency, error rates, active users. |

---

## 4. Product Requirements

### 4.1 Functional Requirements

#### Module 1: Student Portal
- Profile management with academic details, skills, projects, certifications
- Resume builder with AI-powered ATS optimization
- Placement drive discovery with advanced filters and search
- Application tracker with real-time status pipeline
- AI job recommendations engine
- Notification center (email + in-app + SMS)

#### Module 2: TPO Dashboard
- Drive creation and lifecycle management
- Student eligibility engine (CGPA, backlogs, branch filters)
- Real-time analytics with interactive charts
- Bulk communication tools (email, SMS, WhatsApp)
- Company CRM with relationship history
- Report generator (NAAC/NBA compliance, annual reports)

#### Module 3: Recruiter Portal
- Company profile and branding page
- Job posting with rich descriptions and requirements
- AI-powered candidate ranking and shortlisting
- Interview scheduling with calendar sync
- Online assessment engine (MCQ + coding + subjective)
- Hiring funnel analytics

#### Module 4: AI/ML Engine
- **Resume Parser:** NLP-based extraction of skills, education, experience
- **Skill Matcher:** Cosine similarity on TF-IDF vectors for job-candidate matching
- **Placement Predictor:** XGBoost model predicting placement probability
- **Recommendation Engine:** Collaborative filtering for job suggestions
- **Chatbot:** NLU-powered assistant for student queries

#### Module 5: Admin Panel
- User management with RBAC
- Platform configuration (academic settings, policies)
- Audit logging and compliance
- System health monitoring
- Backup and recovery management

### 4.2 Non-Functional Requirements

| Requirement | Specification |
|------------|--------------|
| **Performance** | API response time < 200ms (p95); page load < 2s |
| **Scalability** | Support 10,000+ concurrent users; horizontal scaling via containerization |
| **Availability** | 99.9% uptime SLA; multi-AZ deployment |
| **Security** | JWT + OAuth 2.0; AES-256 encryption at rest; TLS 1.3 in transit; OWASP Top 10 compliance |
| **Accessibility** | WCAG 2.1 AA compliance |
| **Data Privacy** | GDPR/DPDP Act compliant; data retention policies; user consent management |
| **Browser Support** | Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ |
| **Mobile** | Responsive design; PWA support for mobile access |

### 4.3 Technical Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                          │
│  React.js 18 + Material UI + Chart.js + Redux Toolkit   │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS / WSS
┌──────────────────────▼──────────────────────────────────┐
│                  API GATEWAY (Kong/Nginx)                │
│              Rate Limiting, Auth, Routing                │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│              SPRING BOOT MICROSERVICES                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Auth     │ │ Student  │ │ Company  │ │ Drive    │   │
│  │ Service  │ │ Service  │ │ Service  │ │ Service  │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐    │
│  │ AI/ML    │ │Analytics │ │ Notification Service │    │
│  │ Service  │ │ Service  │ │ (Email/SMS/Push)     │    │
│  └──────────┘ └──────────┘ └──────────────────────┘    │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                   DATA LAYER                             │
│  PostgreSQL 15 │ Redis 7 │ Elasticsearch │ S3 (Files)   │
└─────────────────────────────────────────────────────────┘
```

### 4.4 API Design Reference

```java
// Example: Collection endpoints with pagination & sorting
@GetMapping("/type/{collectionType}")
@Operation(summary = "Get collections by type")
public ResponseEntity<ApiResponse<PagedResponseDTO<CollectionResponseDTO>>> 
    getCollectionsByType(
        @PathVariable CollectionType collectionType,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "createdAt") String sortBy,
        @RequestParam(defaultValue = "DESC") String sortDir) {
    
    Sort sort = sortDir.equalsIgnoreCase("ASC")
        ? Sort.by(sortBy).ascending()
        : Sort.by(sortBy).descending();
    Pageable pageable = PageRequest.of(page, size, sort);
    PagedResponseDTO<CollectionResponseDTO> response = 
        collectionService.getCollectionsByType(collectionType, pageable);
    return ResponseEntity.ok(ApiResponse.success(response));
}

@GetMapping("/status/{status}")
@Operation(summary = "Get collections by status")
public ResponseEntity<ApiResponse<PagedResponseDTO<CollectionResponseDTO>>> 
    getCollectionsByStatus(
        @PathVariable CollectionStatus status,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size) {
    
    Pageable pageable = PageRequest.of(page, size, 
        Sort.by("createdAt").descending());
    PagedResponseDTO<CollectionResponseDTO> response = 
        collectionService.getCollectionsByStatus(status, pageable);
    return ResponseEntity.ok(ApiResponse.success(response));
}
```

**API Conventions:**
- Base URL: `/api/v1/`
- Pagination: `page`, `size`, `sortBy`, `sortDir` query params
- Response wrapper: `ApiResponse<T>` with `success`, `message`, `data`, `timestamp`
- Error format: `ApiResponse.error(message, errorCode)`
- Swagger UI: `/swagger-ui/index.html`

---

## 5. Feature Prioritization (MoSCoW)

### 🔴 Must Have (P0) — MVP Launch

| Feature | Module | Justification |
|---------|--------|--------------|
| Student registration & profile | Student | Core identity; required for all flows |
| Resume upload & AI parsing | Student | Primary value proposition |
| Placement drive CRUD | TPO | Essential workflow |
| Eligibility-based auto-filtering | TPO | Reduces manual work by 80% |
| Job posting & management | Recruiter | Core recruiter workflow |
| AI candidate ranking | Recruiter | Key differentiator |
| Application tracking pipeline | Student | Transparency & engagement |
| Real-time analytics dashboard | TPO | Decision-making enablement |
| RBAC & authentication | Admin | Security baseline |
| Email notifications | All | Communication backbone |
| Audit logging | Admin | Compliance requirement |

### 🟡 Should Have (P1) — v1.1

| Feature | Module | Justification |
|---------|--------|--------------|
| AI job recommendations | Student | Improves engagement & placement rates |
| Interview scheduling + calendar sync | Recruiter | Reduces coordination overhead |
| Online assessment engine | Recruiter | End-to-end hiring on platform |
| NAAC/NBA report generator | TPO | Accreditation compliance |
| Company CRM | TPO | Relationship management |
| SMS + push notifications | All | Multi-channel communication |
| Bulk import/export (CSV/Excel) | Admin | Data migration support |

### 🟢 Could Have (P2) — v2.0

| Feature | Module | Justification |
|---------|--------|--------------|
| AI mock interview practice | Student | Career readiness |
| Placement outcome predictor | TPO | Strategic planning |
| Video interview integration | Recruiter | Remote hiring support |
| Alumni mentorship portal | Student | Network building |
| WhatsApp notifications | All | Higher open rates |
| Mobile app (PWA) | All | On-the-go access |
| System health monitoring | Admin | Operational excellence |

### ⚪ Won't Have (This Release)

| Feature | Reason |
|---------|--------|
| Blockchain-based credential verification | Emerging tech; not mature enough |
| AR/VR virtual campus tours | Out of scope for placement focus |
| Built-in video conferencing | Existing tools (Zoom/Meet) sufficient |
| Salary negotiation AI | Legal/ethical complexity |

---

## 6. Wireframe Descriptions

### 6.1 Student Dashboard
```
┌────────────────────────────────────────────────────────┐
│  🎓 PlaceAI          [Search]    🔔  👤 John Doe      │
├────────┬───────────────────────────────────────────────┤
│        │  Welcome back, John!                          │
│ 📊 Dash│  ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│ 💼 Jobs│  │ Applied  │ │Shortlist │ │ Offers   │     │
│ 📄 Resume│ │   12     │ │    4     │ │    2     │     │
│ 📅 Schedule│ └──────────┘ └──────────┘ └──────────┘     │
│ 🤖 AI Help│                                             │
│ ⚙ Settings│  Upcoming Drives                            │
│        │  ┌─────────────────────────────────────┐     │
│        │  │ Google | SDE-1 | Jun 15 | ₹18 LPA  │     │
│        │  │ Microsoft | PM | Jun 20 | ₹22 LPA  │     │
│        │  │ Amazon | SDE-2 | Jun 25 | ₹25 LPA  │     │
│        │  └─────────────────────────────────────┘     │
│        │                                               │
│        │  AI Recommendations          Resume Score     │
│        │  ┌───────────────────┐  ┌──────────────┐     │
│        │  │ 3 new matches     │  │  ████░ 78/100│     │
│        │  │ based on skills   │  │  "Add projects"│   │
│        │  └───────────────────┘  └──────────────┘     │
└────────┴───────────────────────────────────────────────┘
```

### 6.2 TPO Analytics Dashboard
```
┌────────────────────────────────────────────────────────┐
│  🎓 PlaceAI  [Admin]         🔔  👤 Dr. Sharma (TPO)  │
├────────┬───────────────────────────────────────────────┤
│        │  Placement Overview — 2025-26                 │
│ 📊 Dash│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐│
│ 🏢 Drives│ │Placed  │ │Unplaced│ │Avg CTC │ │Companies││
│ 👥 Students│ │  342   │ │   58   │ │₹12.4L  │ │   47   ││
│ 🏗 Companies│ │ 85.5%  │ │ 14.5%  │ │+18% YoY│ │ +12    ││
│ 📈 Reports│ └────────┘ └────────┘ └────────┘ └────────┘│
│ ⚙ Config│                                              │
│        │  ┌─────────────────┐ ┌──────────────────┐    │
│        │  │ Branch-wise     │ │  CTC Distribution│    │
│        │  │ [Bar Chart]     │ │  [Pie Chart]     │    │
│        │  │ CSE: 95%        │ │  <6L: 15%        │    │
│        │  │ ECE: 82%        │ │  6-12L: 45%      │    │
│        │  │ ME:  71%        │ │  12-20L: 30%     │    │
│        │  │ CE:  68%        │ │  >20L: 10%       │    │
│        │  └─────────────────┘ └──────────────────┘    │
│        │                                               │
│        │  Active Drives (3)        AI Predictions      │
│        │  ┌──────────────────┐ ┌──────────────────┐   │
│        │  │ TCS | In Progress│ │ Expected: 88%    │   │
│        │  │ Infosys | Upcoming│ │ Confidence: High │   │
│        │  └──────────────────┘ └──────────────────┘   │
└────────┴───────────────────────────────────────────────┘
```

### 6.3 Recruiter Portal
```
┌────────────────────────────────────────────────────────┐
│  🎓 PlaceAI  [Recruiter]    🔔  👤 HR @ Google        │
├────────┬───────────────────────────────────────────────┤
│        │  Hiring Dashboard                             │
│ 📊 Dash│  ┌────────┐ ┌────────┐ ┌────────┐           │
│ 📝 Post Job│ │Postings│ │Applicants│ │Shortlisted│     │
│ 👥 Candidates│ │   5    │ │  234   │ │   28   │        │
│ 📅 Schedule│ └────────┘ └────────┘ └────────┘          │
│ 📊 Analytics│                                           │
│        │  AI-Ranked Candidates (SDE-1 Role)            │
│        │  ┌─────────────────────────────────────┐     │
│        │  │ #1 Priya S. | 95% match | CSE 9.2  │     │
│        │  │ #2 Rahul M. | 91% match | CSE 8.8  │     │
│        │  │ #3 Anita K. | 88% match | IT  9.0  │     │
│        │  │ [View All] [Export] [Schedule Interviews]│  │
│        │  └─────────────────────────────────────┘     │
│        │                                               │
│        │  Hiring Funnel                                │
│        │  ┌─────────────────────────────────────┐     │
│        │  │ Views(500) → Applied(234) →          │     │
│        │  │ Shortlisted(28) → Interviewed(15) → │     │
│        │  │ Offered(8) → Accepted(6)             │     │
│        │  └─────────────────────────────────────┘     │
└────────┴───────────────────────────────────────────────┘
```

---

## 7. Risk Analysis

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| AI model bias in candidate ranking | Medium | High | Regular bias audits; explainable AI scores; human override capability |
| Low student adoption | Medium | High | Gamification; mandatory for placement registration; mobile-first UX |
| Data privacy breach | Low | Critical | Encryption at rest/transit; regular penetration testing; DPDP compliance |
| Recruiter platform fatigue | Medium | Medium | ATS integration APIs; minimal-click workflows; bulk operations |
| System downtime during peak drives | Low | High | Auto-scaling; load testing; CDN caching; circuit breakers |

---

## 8. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Placement rate improvement | +15% YoY | End-of-year comparison |
| TPO time savings | 60% reduction in admin tasks | Time-motion study pre/post |
| Student satisfaction (NPS) | > 50 | Quarterly NPS survey |
| Platform adoption rate | > 90% of eligible students | Active user / total eligible |
| Average time-to-hire | < 21 days | From drive creation to offer |
| AI matching accuracy | > 85% relevance | Recruiter feedback on shortlists |
| System uptime | 99.9% | Monitoring dashboard |

---

## 9. Timeline & Milestones

| Phase | Duration | Deliverables |
|-------|----------|-------------|
| **Phase 1: Foundation** | Weeks 1-4 | Auth, Student profiles, basic drive management |
| **Phase 2: Core AI** | Weeks 5-8 | Resume parser, skill matcher, candidate ranking |
| **Phase 3: Full Platform** | Weeks 9-12 | Recruiter portal, analytics, notifications |
| **Phase 4: Polish** | Weeks 13-14 | Testing, performance optimization, documentation |
| **Phase 5: Launch** | Week 15 | Production deployment, user training, go-live |

---

*Document authored as part of Day 4 Product Development Simulation.*  
*© 2026 AI Placement Management Platform Team. All rights reserved.*

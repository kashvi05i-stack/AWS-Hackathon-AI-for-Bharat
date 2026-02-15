# AI-Driven Government Exam Eligibility Engine
## System Design Document


## 1. Architecture Overview

The system follows a modular client-server architecture with AI integration.

### High-Level Components

1. Frontend (Web Application)
2. Backend Server (API Layer)
3. Groq API (AI Engine)
4. Private Exams Database

---

## 2. High-Level Architecture Flow

Student → Frontend Form → Backend API →  
→ (A) Groq API (Government Exams)  
→ (B) Private Exam Database (Filtering)  
→ Merge Results → Display to Student

---

## 3. Component Design

### 3.1 Frontend

Responsibilities:

- Collect student information.
- Validate basic input (age, qualification, year).
- Send structured JSON request to backend.
- Display:
  - Government Exams (AI-generated)
  - Private Exams (Database-filtered)
- Show mandatory disclaimer for government exams.
- Clearly separate Government and Private sections.

---

### 3.2 Backend Server

Responsibilities:

- Validate and sanitize user input.
- Prevent prompt injection attacks.
- Construct strict Groq system prompt.
- Send structured request to Groq API.
- Validate JSON response from Groq.
- Filter private exams from database.
- Merge government and private exam results.
- Return structured response to frontend.

The backend must reject:
- Invalid JSON responses
- Unexpected fields
- Empty responses

---

### 3.3 Groq AI Integration (Government Exams)

Groq API is responsible for:

- Analyzing student profile.
- Suggesting recognized government exams.
- Providing eligibility reasoning.
- Assigning confidence level.
- Adding mandatory verification note.

AI must:
- Avoid fabricating unknown exams.
- Avoid guessing unclear eligibility.
- Return only structured JSON.


---

### 3.4 Private Examination Database

Private exams are stored in a structured relational database.

#### Suggested Table: private_exams

Fields:

- id (Primary Key)
- university_name
- exam_name
- official_website
- min_qualification
- min_age
- max_age
- eligible_streams
- application_start_date
- application_end_date
- exam_date
- level (State / National)
- contact_email
- contact_mobile
- approval_status (Pending / Approved / Rejected)
- created_at
- updated_at

---

## 4. Data Flow Design

### 4.1 Government Exam Flow

1. Student submits form.
2. Backend validates input.
3. Backend constructs AI prompt.
4. Backend sends request to Groq API.
5. Groq returns structured JSON.
6. Backend validates JSON.
7. Government exams prepared for display.

---

### 4.2 Private Exam Flow

1. Backend queries database for:
   - approval_status = Approved
   - application_end_date ≥ current_date
2. Backend applies eligibility filters:
   - student qualification ≥ min_qualification
   - student age within min_age and max_age
   - stream matches (if required)
3. Eligible exams returned.

---

### 4.3 Final Response Assembly

Backend merges:

- AI-generated government exams
- Database-filtered private exams

Response structure:

{
  "government_exams": [...],
  "private_exams": [...]
}

---

## 5. Security Design

- Groq API key stored in environment variables.
- API calls executed only from backend.
- Input sanitization to prevent injection.
- Rate limiting per user.
- JSON schema validation for AI responses.
- HTTPS enforced.

---

## 6. Error Handling Strategy

The system must handle:

- Groq API timeout
- Invalid AI response format
- Database failure
- Empty eligibility result

Fallback message example:

"No eligible government exams found based on the provided details. Please verify your inputs."

---

## 7. Scalability Considerations

- Stateless backend APIs.
- Modular AI integration layer.
- Database indexing on:
  - approval_status
  - application_end_date
  - min_qualification
- Caching frequently requested profiles (optional).

---

## 8. Future Design Extensions

- Multilingual support.
- User login and dashboard.
- Exam bookmark feature.
- Application deadline reminders.
- Analytics dashboard for private universities.
- AI-powered preparation roadmap.

---

## 9. System Summary

The system uses:

- AI (Groq) for dynamic government exam generation.
- Structured database for private exam listing.
- Backend filtering for eligibility logic.
- Admin moderation for quality control.

This hybrid design ensures:
- Scalability
- Maintainability
- Transparency
- Reduced AI hallucination risk
- Clear separation of AI-driven and database-driven logic

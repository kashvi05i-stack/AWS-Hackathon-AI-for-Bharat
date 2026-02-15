# AI-Driven Government Exam Eligibility Engine
## Requirements Document


## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for the AI-Driven Government Exam Engine.  
The system uses the Groq API to dynamically generate a personalized list of Indian Government examinations based on user-provided academic and demographic details.

### 1.2 Product Goal
To provide students with an AI-generated list of government exams for which they are likely eligible, along with structured explanations and a mandatory verification disclaimer.

---

## 2. System Overview

The system will:

1. Collect structured student information.
2. Validate input data.
3. Send validated input to the Groq API.
4. Receive a strictly formatted JSON response.
5. Display eligible government exams with reasoning and confidence indicators.
6. Display a mandatory disclaimer advising users to verify official notifications.
---

## 3. Functional Requirements

### 3.1 User Input Collection

The system will collect the following fields:

- Age (mandatory)
- Current Qualification (8th / 10th / 12th / Diploma / Graduation / Postgraduate)
- Stream / Branch (if applicable)
- Status (Appearing / Completed)
- Year of Passing


All fields must be validated before being sent to the AI service.

---

### 3.2 AI Processing Requirements

The system must:

- Send structured student data to the Groq API.
- Enforce a strict system prompt instructing the AI to:
  - Suggest only recognized Indian Government exams.
  - Apply age and qualification filtering carefully.
  - Avoid speculative or uncertain eligibility assumptions.
  - Avoid fabricating exams.
  - Return only structured JSON output.
- Reject responses that are not valid JSON.

---

### 3.3 AI Output Format (Mandatory)

The Groq API must return a structured JSON response in the following format:

```json
[
  {
    "exam_name": "string",
    "conducting_body": "string",
    "eligibility_reason": "string",
    "confidence_level": "High | Medium | Low",
    "official_body": "string",
    "verification_note": "Verify from official notification before applying."
  }
]

```
---

## 4. Private Examination Module

### 4.1 Overview

The system will also support listing of private university or institution examinations. Private examinations will NOT be generated using AI.

Instead, private universities or institutions must register their examination details through a structured registration process.

---

### 4.2 Private University Registration

If a private university or institution wants its examination to be listed on the platform, it must:

1. Register on the platform.
2. Submit examination details through a structured form.
3. Provide official verification details.

---

### 4.3 Private Exam Data Structure

The system must store private examination details in a structured database with the following fields:

- University / Institution Name
- Exam Name
- Official Website Link
- Minimum Qualification Required
- Minimum Age (if applicable)
- Maximum Age (if applicable)
- Eligible Streams / Branches
- Application Start Date
- Application End Date
- Exam Date
- State / National Level
- Contact Email
- Contact Mobile Number

---

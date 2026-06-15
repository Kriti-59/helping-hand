# 🤝 Helping Hands: an AI-Integrated Volunteer Matching Platform

## About

Helping Hands is a full-stack web application that connects people who need help 
with volunteers and organizations ready to assist. Unlike traditional 
platforms that rely on rigid keyword or category matching, this platform uses 
semantic search to understand the actual meaning behind a 
request and match it with the most relevant helper.

When a user submits a request, AI classifies it by category, 
urgency, and routing type, then generates a semantic embedding that captures 
its meaning. This embedding is compared against volunteer and organization 
profiles using PostgreSQL with pgvector, finding matches based on contextual 
similarity rather than exact keyword overlap. Local requests are further 
filtered by distance to ensure volunteers are matched within their service 
area.

A request like "my elderly dog needs walks twice a day while I'm at work" can match a volunteer who wrote "I love spending time outdoors with animals", without any direct mention of "dog walking."


---

## ✨ Features

### For Requesters
- Submit help requests with a description and location
- AI automatically classifies category, urgency, and routing
- Track request status (Pending → Matched → In Progress → Completed)
- Edit or cancel requests
- View accepted helper's contact information once matched

### For Volunteers
- View incoming requests matched to their profile
- Matches ranked by semantic similarity and distance
- Accept requests within their service radius
- Manage profile, bio, and availability

### For Organizations
- Handle broad-scope requests (e.g., legal aid, immigration support)
- No distance restrictions, serve wider areas
- Accept and manage requests from their dashboard

---

## How It Works

1. **Registration** – Volunteers and organizations create profiles describing 
   their skills, bio, and availability. These are converted into semantic 
   embeddings and stored in the database.

2. **Request Submission** – A user describes what they need help with.

3. **AI Classification (Stage 1)** – Groq AI classifies the request:
   - Category (e.g., `technology_help`, `moving_help`)
   - Routing type (local volunteer vs. organization)
   - Urgency level

4. **Semantic Matching (Stage 2)** – The request description is converted 
   into a 3072-dimensional embedding via Gemini. PostgreSQL with `pgvector` 
   performs a cosine similarity search against volunteer/organization 
   embeddings, then filters local matches by distance using the Haversine 
   formula.

5. **Notification & Acceptance (Stage 3)** – Matched helpers see the request 
   on their dashboard. Once a helper accepts, the requester's contact 
   information is shared with them, and vice versa.

---

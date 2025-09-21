
# 📜 Product Requirements Document (PRD) — *Dune Diaries*  
*A fictional AI-powered newsletter demo by [Your Name]*  

## 1. Overview  
**Dune Diaries** is a lightweight, fictional newsletter set on the planet *Arrakis (Dune)*. It showcases the use of:  
- **RAG (Retrieval Augmented Generation):** contextual grounding in a synthetic “Arrakis wiki” knowledge base (events, culture, geography).  
- **Agentic AI (autonomous/role-based generation):** simulating an *AI journalist* who drafts and publishes daily dispatches.  

The app is intended as a **portfolio demo project** featured in my personal landing page, highlighting my ability to design, manage, and ship AI-enabled digital experiences.  

---

## 2. Goals & Success Criteria  

### Goals  
1. **Showcase Skills**: Demonstrate Product Management + AI integration (RAG + autonomous agent).  
2. **Immersive UX**: Engage readers with short, atmospheric in-universe “dispatches.”  
3. **Simplicity**: Keep technical stack light enough to implement quickly, but still real enough to impress.  

### Success Criteria  
- ✅ Publish 2–3 short fictional “articles” per run (e.g. daily edition).  
- ✅ Each article uses retrieved lore snippets (RAG on curated Arrakis KB).  
- ✅ Agent persona (“AI journalist”) formats content with structure (headline, dateline, quote, rumor).  
- ✅ Readable in a simple frontend (web / static page / email-like format).  
- ✅ Clear technical explanation in portfolio to highlight AI skills.  

---

## 3. Target Audience  
- **Primary:** Recruiters, hiring managers, and tech peers reviewing portfolio.  
- **Secondary:** AI/PM enthusiasts looking for creative demos.  

They should immediately grasp:  
1. The product demonstrates **RAG + Agent orchestration**.  
2. It’s fun (immersive content).  
3. You can design **both narrative + technical flows.**  

---

## 4. User Stories  

- **As a reader**, I want to receive a short, digestible "daily dispatch" so I can be entertained in under 2 minutes.  
- **As a recruiter**, I want to understand how this project demonstrates AI capabilities so I can evaluate the candidate’s PM + technical literacy.  
- **As the AI journalist agent**, I want to fetch contextual lore and generate creative outputs so I can keep content internally consistent.  

---

## 5. Features & Functional Requirements  

### Core Features  
1. **Arrakis Knowledge Base (KB)** (RAG)  
   - Curated JSON/Markdown/Vector DB with entries: Houses, desert geography, spice ecology, cultural rituals.  
   - Indexed for semantic search.  

2. **AI Journalist Agent**  
   - Persona: “Desert Correspondent, Arrakeen Bureau.”  
   - Abilities:  
     - Retrieve lore snippets (from KB).  
     - Generate structured article using template (headline + dateline + article + quote + rumor).  
     - Publish 2–3 per edition.  

3. **Newsletter Edition Generation**  
   - System compiles agent outputs into a single “issue.”  
   - Each issue titled *“Dune Diaries — [Date/Dispatch Number].”  

4. **Frontend/Output**  
   - Simple options:  
     - Static web page (Next.js / React / Astro).  
     - Or Markdown → published on personal site.  
     - (Optional) Email-style format.  

---

## 6. Technical Approach (Demo-Friendly)  

- **Stack Suggestion (Minimal Viable Demo)**:  
  - Backend: Python or Node.js (FastAPI/Express, lightweight).  
  - Retrieval: Simple embedding search (e.g., OpenAI, Pinecone, or even local FAISS).  
  - Agent Orchestration: LangChain or LlamaIndex with agentic “reporter persona.”  
  - Output:  
    - Stored as Markdown/HTML.  
    - Rendered as static page (Netlify/Vercel deploy).  

- **Flow (RAG + Agent)**:  
  1. Agent picks **edition theme** (e.g., “Sandstorm approaching Arrakeen”).  
  2. Retrieves **lore entries** via embeddings.  
  3. Writes **structured article** per the newsletter template.  
  4. Publishes multiple articles into a single daily issue.  
  5. Static page auto-updated (GitHub Actions/Vercel deploy).  

---

## 7. Non-Functional Requirements  
- Lightweight and low-cost (no heavy infra).  
- Code easily read by reviewers (demo clarity > scalability).  
- Must explain technical components clearly (for hiring audience).  

---

## 8. Future Enhancements (optional, not core to MVP)  
- “Subscriber” option to pick daily themes.  
- AI image generation to enrich dispatches.  
- Multi-agent newsroom (reporter + editor).  
- Timeline continuity (events evolve from previous days).  

---


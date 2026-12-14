## Vishal Pohar

> **Full-Stack Web Developer** building production web applications, resilient payment and caching backends, and retrieval-augmented AI systems.

---

### Selected Web Engineering

#### [EasyBuy](https://easybuyz.vercel.app) · [Source Code](https://github.com/vishalpohar/ecommerce-store)
Full-stack MERN e-commerce storefront and seller analytics dashboard built for transactional safety and low-latency catalog browsing.
- **Payments & Idempotency:** Engineered Stripe Checkout and webhook fulfillment with locked pricing metadata, unique session deduplication, and non-blocking order image snapshots.
- **Performance & Auth:** Cut catalog read latency with Upstash Redis caching, JWT access/refresh token rotation with role-based access control (`customer` / `seller`), and responsive `AVIF`/`WebP` asset delivery.
- **Seller Tooling:** Built `7d`/`30d`/`90d` Recharts revenue analytics and integrated Google Gemini API to generate product descriptions inside the listing workflow.
- **Stack:** `React` `Tailwind CSS` `Zustand` `Node.js` `Express` `MongoDB` `Upstash Redis` `Stripe` `Cloudinary` `Gemini API`

#### [AI Support Assistant](https://github.com/vishalpohar/ai-support-assistant)
Full-stack Retrieval-Augmented Generation (RAG) web application for uploading PDF documents and querying their contents with context-grounded answers.
- **Document Ingestion & Retrieval:** Built modular FastAPI endpoints to extract PDF text (`PyPDF`), split content into chunks, generate embeddings in ChromaDB, and retrieve relevant context via semantic search.
- **Grounded Generation & Persistence:** Integrated Google Gemini API to answer questions strictly from retrieved document chunks and used PostgreSQL to persist multi-session chat history across a responsive React chat UI.
- **Stack:** `Python` `FastAPI` `React` `JavaScript` `Tailwind CSS` `PostgreSQL` `ChromaDB` `Gemini API`

#### [SLV Group](https://www.slvgroup.co.in) *(Production Internship)*
Corporate web platform engineered in a 4-developer team at Cliquelog IT Solutions.
- **Implementation:** Built responsive page layouts, search workflows, relational database models, and structured Supabase queries for production deployment.
- **Stack:** `Next.js` `TypeScript` `Tailwind CSS` `Supabase`

---

### Core Web Stack
- **Frontend:** `React` · `Next.js` · `JavaScript (ES6+)` · `TypeScript` · `Tailwind CSS` · `Zustand` · `TanStack Query`
- **Backend & APIs:** `Node.js` · `Express.js` · `Python` · `FastAPI` · `REST APIs` · `JWT / RBAC` · `Webhooks`
- **Data & Infrastructure:** `PostgreSQL` · `MongoDB` · `Supabase` · `Upstash Redis` · `ChromaDB` · `Vercel` · `Render`

---

**Contact:** [LinkedIn](https://www.linkedin.com/in/your-handle) · [vishalpohar11@gmail.com](mailto:vishalpohar11@gmail.com)

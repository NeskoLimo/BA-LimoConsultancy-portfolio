# Limo Strategy & Insights: BA Consultancy & Learning Hub

A high-performance, scalable web platform built with **React** and **Vite**. This project integrates the strategic consultancy approach of **BA-Squared** with the educational and community-driven features of **The BA Guide**.

## 🎯 Project Vision
To bridge the gap between business analysis theory and project delivery reality by providing:
1.  **Strategic Consultancy:** High-level BA and Product Management advisory services.
2.  **Premium Learning:** A membership-based portal for advanced courses and resources.
3.  **Knowledge Base:** A category-driven blog focused on industry trends and certifications.

---

## 🏗️ Architecture & File Structure

The repository follows a modular, data-driven design to ensure maximum scalability.

```text
/src
 ├── /components
 │    ├── /auth         # Secure Login/Register & Protected Route logic
 │    ├── /blog         # Dynamic blog rendering (The BA Guide style)
 │    ├── /courses      # Course catalog & lesson view with access control
 │    ├── /consultancy  # Service sections (BA-Squared strategic content)
 │    └── /layout       # Global navigation with conditional Auth states
 ├── /context           # AuthContext for session & state management
 ├── /data              # Centralized data.js (The "Source of Truth")
 ├── /hooks             # useReveal (animations) and useAuth
 └── App.jsx            # React Router v6 implementation

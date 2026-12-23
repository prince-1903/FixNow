# ⚡ FixNow — Instant Nearby Home Repairs

**Rapido-style hyperlocal dispatch for everyday home repairs — Flat ₹5 Platform Fee, 0% Worker Commission.**

Built by **Team Koder (Kunwarjeet Singh)** for **OpenVerse '26** (Open Innovation Track).

🔗 **Live Working Prototype:** [https://fixnow-koder.netlify.app](https://fixnow-koder.netlify.app)  
🎥 **Demo Video:** *(Coming in Round 3)*

---

## 🚨 The Problem
When a small light or fan switch stops working at home, fixing a simple 10-minute issue becomes a major headache:
- **For Customers:** Local electricians often ignore calls or are busy elsewhere. Big home-service apps require waiting 2–4 hours for scheduled slots and charge ₹350–₹600+ even for tiny repairs.
- **For Local Workers:** Skilled neighborhood technicians either sit idle waiting for calls or lose 20%–35% of their earnings to heavy platform commissions.

## 💡 Our Solution
**FixNow** connects households directly with nearby, Aadhaar/KYC-verified electricians, plumbers, and locksmiths already active within 2 km—delivering 10–15 minute arrival at fair, transparent prices:
- **0% Worker Commission:** 100% of the service charge (e.g., ₹100–₹150) goes directly into the worker's pocket. FixNow only charges a flat **₹2–₹5** platform fee.
- **Multi-Service Booking Cart:** Add multiple issues across Electrician, Plumber, and Locksmith in one order; the radar automatically matches **Multi-Skill Pro** technicians when needed.
- **"Not Confirmed" On-Spot Flow:** Unsure about the exact fault? Book a ₹50 inspection visit—the technician diagnoses on-site and sends the transparent repair cost inside the app for customer approval.
- **AI Quick-Diagnose:** Type multiple issues in plain English (e.g., *"Fan switch is sparking and bathroom tap is leaking"*) to auto-add repairs, fair rates, and immediate safety tips.
- **4-Layer Safety:** Mandatory KYC badge, live GPS route tracking, 4-digit Job-Start OTP, and a 1-tap SOS Emergency modal.

---

## 🧪 How to Test the Live Demo (1-Click Dual Role)
To eliminate 2-device login friction during judging, FixNow includes a **1-Click Customer ↔ Worker View Switcher** in the top navbar:
1. **Select Issues:** Use the **AI Quick-Diagnose** bar (or try-chips) or manually add Electrician / Plumber / Locksmith issues (try including **"Not Confirmed"**).
2. **Review Cart:** Click **Go to Cart →** to inspect the transparent ₹5 flat fee breakdown and confirm your address.
3. **Nearby Radar:** Watch the live radar scan and view matching verified technicians alongside an interactive map. Click **Book Technician**.
4. **Switch to Worker View:** Click **Worker View** (top right) to receive the live job ping, **Accept Job**, watch the technician move live on the map, verify the **4-digit Start OTP**, send an on-spot inspection charge (approve it back in Customer View), and complete the job to see the **Zero-Commission Wallet** update live.

---

## 🛠️ Tech Stack
- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+ Single Page Application)
- **Maps & Tracking:** Leaflet.js + CartoDB Voyager Tiles + CSS Street-Grid Fallback
- **State & AI Engine:** Centralized client-side state sync (REST/WebSocket-ready) + multi-issue English NLP parser
- **Deployment:** Netlify
- **Production Roadmap:** Python FastAPI + Firebase/Supabase + LLM API + n8n automated dispatch alerts

---

## 🧩 Engineering Challenges Solved
1. **OpenStreetMap 403 Tile Blocking:** Default OSM tiles threw `403 Access Blocked` errors in embedded previews. Solved by migrating to **CartoDB Voyager** raster tiles paired with a custom CSS street-grid fallback so the map never breaks.
2. **Eliminating Demo Friction:** Built a shared state engine with a 1-click Customer/Worker switcher so judges can test the complete booking-to-payout lifecycle inside one browser tab.
3. **Guided Multi-Service UX:** Refactored the layout into a clean **5-Step Flow** (Select Issues → Review Cart → Radar Scan → Map & Technicians → Live Track) with live step-progress highlighting.

---

## 💻 Run Locally
No build step or dependencies required:
```bash
git clone [https://github.com/prince-1903/FixNow.git](https://github.com/prince-1903/FixNow.git)
cd FixNow
# Open index.html directly in any modern browser

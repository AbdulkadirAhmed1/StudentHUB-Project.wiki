# **📖 StudentHUB-Project Wiki**

## **Welcome to the StudentHUB-Project Wiki!**
Welcome to the **StudentHUB Project**, a **multi-generation software solution** evolving from a **mobile app → website → desktop application**. This wiki provides an organized overview of the **project structure, documentation, versioning, and setup process**.

---

## **📂 Repository Structure**

### **📌 Core Project Files & Documentation**
- 📂 **[backend](backend)** → Contains all backend files. 

- 📂 **[frontend](frontend)** → Contains all frontend files.  

- 📄 **.gitignore** → Defines files that should be excluded from Git commits. 

- 📄 **[BRAINSTORMING](BRAINSTORMING)** → **Early concept document** that shows how this project started with basic ideas and evolved into a structured plan.  

- 📄 **[INSTALLATION_GUIDE.md](INSTALLATION_GUIDE.md)** → Guide on how to **set up, run, and test** the StudentHUB app.  
  - 📌 Explains **project structure**, **versioning**, and **generational development**.  
  - 📌 Covers both **technical setup** and the **long-term roadmap** of the project.   

- 📄 **[Project Proposal.pdf](Project%20Proposal.pdf)** → **Official project Proposal document**.  

- 📄 **[Student-HUB Project ITR0(copy 1.1).pdf](Student-HUB%20Project%20ITR0(copy%201.1).pdf)**  
  - 📌 **Vision statement, big user stories, and system architecture** (Pages 6 - 9).  
  - 📌 Documents how the **project is structured** and **planned across multiple iterations**.   

- 📄 **[log.txt](log.txt)** → **Chronological log of meetings, discussions, and key decisions** throughout development.  

- 📄 **[FRONTEND_SETUP.md](frontend/FRONTEND_SETUP.md)** → Step-by-step **frontend setup guide** using **React Native & Expo** needed to test project as of Version 1 (also known as V1 or Generation 1). 

---

## **📂 Frontend (React Native & Expo)**
📌 **Location:** `frontend/`  
The **frontend** is developed using **React Native & Expo**, ensuring **cross-platform** compatibility for both **iOS and Android**.

### **🔹 Key Directories & Files**
- 📂 **`app/`** → Contains **all primary UI screens & navigation** (e.g., `calendar.tsx`, `advising.tsx`).  
- 📂 **`assets/`** → Holds **fonts (.ttf) & images (.png)** for UI branding.  
- 📂 **`components/`** → **Reusable UI components** & a **tests folder** for frontend unit tests.  
- 📂 **`components/__tests__`** → Contains all the frontend tests  
- 📂 **`constants/`** → Stores **color themes & global styles**.  
- 📂 **`data/`** → Advising **chatbot response dataset**.  
- 📂 **`hooks/`** → Custom React Native hooks for UI & theme management.  
- 📂 **`models/`** → Defines **Advising Response logic**, used by `advising.tsx`.  
- 📂 **`scripts/`** → Utility scripts like **reset-project.js** for configuration resets.  

📌 **Frontend Development Logs:**  
- 📄 **[DevLogsFrontEnd.md](frontend/DevLogsFrontEnd.md)** → Tracks frontend updates from **Log 1.x to Log x.x**.  

---

## **📂 Backend (Express.js & PostgreSQL and MongoDB)**
📌 **Location:** `backend/`  
The **backend** is built using **Express.js (Node.js), PostgreSQL and MongoDB**, providing a **RESTful API** for the StudentHUB app.  

### **🔹 Key Backend Files**
- 📄 **`server.js`** → **Core backend file** handling API requests, database connections, and business logic.  
- 📄 **`routes/`** → Contains **API routes** for handling user requests.  
- 📄 **`models/`** → Defines **PostgreSQL and MongoDB database schemas**.  

📌 **Backend Development Logs:**  
- 📄 **[DevLogsBackEnd.md](backend/DevLogsBackEnd.md)** → Tracks backend changes from **back v1.x to back v2.x**.  

---

## **🔖 Versioning & Generational Development Plan**
The **StudentHUB project** is structured into **generations**, each focusing on different phases of development.

### **📱 1st & 2nd Generation (Mobile App Focus)**
- **1st Generation (v1.1 - v.x.x)** → **Initial development phase**, setting up the **core app structure, UI, and backend integration**.  
  - This phase follows the **Big User Stories and Detailed User Stories standard** to ensure structured development.  
  - 📌 **Refer to:** [`Student-HUB Project ITR0(copy 1.1).pdf`](Student-HUB%20Project%20ITR0(copy%201.1).pdf) for detailed planning and breakdown of features.  
- **2nd Generation (v2.1 - v.x.x)** → **Advanced mobile app development**, focusing on making the app **production-ready** for **millions of users**.  
- 🚀 **Once the mobile app is complete (App Store-ready), development shifts to the website.**  

### **🌍 3rd Generation (Website Development Focus)**
- **3rd Generation (v3.1 - v.x.x)** → **Dedicated web version development** with a **fully functional online platform**.  
- 🔹 **Goal:** Ensure the website is **searchable**, user-friendly, and has **its own separate design & functionality**.  
- 📌 **The website will be hosted with a custom domain & optimized for search engines.**  

### **💻 4th Generation (Desktop Application Focus)**
- **4th Generation (v4.1 - v.x.x)** → Expanding **StudentHUB** into a **desktop application**.  
- 🔹 **Goal:** Provide a **native desktop experience** that integrates seamlessly with existing mobile & web platforms.  
- 📌 **The desktop version will be downloadable from the official website.**  

### **🚀 5th Generation & Beyond**
- **5th Generation+** → Continuous updates, security patches, AI/ML features, and future scalability.  

---

## **📱 Android APK for Testing**
- 📌 **APK Testing will be introduced in the 2nd Generation (Version 2.0+).**  
- 📌 **Current release (v1.3) had a Beta APK, but a stable version will come in v2.0.**  

For now, **testing requires running the frontend locally** using Expo.  

---

## **💡 Notes for Developers & Reviewers**
- The **backend is already deployed**, so **no local setup is required**.  
- The **APK file** is a **convenient alternative** for testing on Android.  
- If running locally, follow the **Frontend Setup Guide** for step-by-step installation.  
- Developer logs (`DevLogsFrontEnd.md` and `DevLogsBackEnd.md`) provide **detailed change tracking** per component.  

📌 **For any issues, refer to the project documentation or contact the project owner. 🚀**  

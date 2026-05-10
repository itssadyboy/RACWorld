🚀 HOW TO RUN THE R.A.C. WORLD & CARE WEBSITE (ZERO CODING KNOWLEDGE)

✅ REQUIREMENTS:
- Node.js installed (Download from https://nodejs.org, LTS version)
- Any code editor (optional, but Notepad works)

📁 STEP 1: EXTRACT FILES
Create a folder named "rac-website". Inside it, paste all the provided files with exact names:
- index.html, package.json, vite.config.js
- src folder (with all subfolders and .jsx files)
- backend folder (with server.js and its package.json)

📁 STEP 2: INSTALL FRONTEND DEPENDENCIES
- Open a terminal (Command Prompt or PowerShell) inside the "rac-website" folder.
- Run: npm install
- It will install React, Framer Motion, Vite.

📁 STEP 3: INSTALL BACKEND DEPENDENCIES
- Open a NEW terminal, navigate to the backend folder: cd backend
- Run: npm install
- This installs Express, Multer, CORS.

▶️ STEP 4: START THE BACKEND SERVER
- In the backend terminal, run: npm start
- You should see: "✅ Backend server running at http://localhost:5000"
- Keep this terminal open.

▶️ STEP 5: START THE FRONTEND (in main terminal, go back to root folder)
- Open another terminal (or use split) at rac-website root.
- Run: npm run dev
- You will see: VITE ready at http://localhost:3000

🌐 STEP 6: OPEN WEBSITE
- Open your browser and go to http://localhost:3000
- Enjoy the fully working AC service website!

🎯 FORM & FILE UPLOAD:
- Choose Service/Repair or New Installation, fill details, upload image/video.
- The backend receives files (saved in backend/uploads folder) and logs data.
- If you see "✅ Query submitted successfully" => Everything works.

📌 SEO:
- Meta tags, semantic HTML, and keywords are included. Search engines will love it.

💡 ALTERNATIVE (EmailJS):
- If you prefer EmailJS (no backend), replace fetch inside DynamicForm.jsx with EmailJS sendForm.
- But we provide Node.js backend – it's ready and simple.

🔧 TROUBLESHOOTING:
- "Network error": Ensure backend terminal says running on 5000.
- "Port 3000 busy": run "npx vite --port 4000" instead.
- Files too large: adjust multer limits in server.js.

✅ DONE! Now you have a professional, animated AC service website.
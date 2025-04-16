<html>
<body>
<!--StartFragment--><h1 data-start="231" data-end="291" class="">📘 GitHub Wiki — To-Do List App with Reminder &amp; Monitoring</h1>
<hr data-start="293" data-end="296" class="">
<h2 data-start="298" data-end="320" class="">🧩 Project Overview</h2>
<p data-start="322" data-end="386" class="">This project is a <strong data-start="340" data-end="369">Full Stack To-Do List App</strong> developed using:</p>
<ul data-start="387" data-end="637">
<li data-start="387" data-end="420" class="">
<p data-start="389" data-end="420" class=""><strong data-start="389" data-end="401">Frontend</strong>: React + Bootstrap</p>
</li>
<li data-start="421" data-end="463" class="">
<p data-start="423" data-end="463" class=""><strong data-start="423" data-end="434">Backend</strong>: Node.js + Express + MongoDB</p>
</li>
<li data-start="464" data-end="501" class="">
<p data-start="466" data-end="501" class=""><strong data-start="466" data-end="480">Monitoring</strong>: Elastic Stack (ELK)</p>
</li>
<li data-start="502" data-end="585" class="">
<p data-start="504" data-end="585" class=""><strong data-start="504" data-end="523">Agile Framework</strong>: Scrum with XP practices (TDD, Refactoring, Pair Programming)</p>
</li>
<li data-start="586" data-end="637" class="">
<p data-start="588" data-end="637" class=""><strong data-start="588" data-end="602">Deployment</strong>: GitHub + Localhost (Docker ready)</p>
</li>
</ul>
<hr data-start="639" data-end="642" class="">
<h2 data-start="644" data-end="666" class="">📁 Folder Structure</h2>
<pre class="overflow-visible!" data-start="668" data-end="835"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/todo-app
│
├── /frontend       → React UI
├── /backend        → Express API with MongoDB
└── /monitoring     → Elastic Stack (Logstash, Kibana, Elasticsearch)
</span></span></code></div></div></pre>
<hr data-start="837" data-end="840" class="">
<h2 data-start="842" data-end="858" class="">🚀 How to Run</h2>
<h3 data-start="860" data-end="875" class="">🖥️ Backend</h3>
<pre class="overflow-visible!" data-start="876" data-end="952"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> backend
npm install
npm start
</span><span><span class="hljs-comment"># Runs on http://localhost:5000</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="954" data-end="969" class="">💻 Frontend</h3>
<pre class="overflow-visible!" data-start="970" data-end="1047"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> frontend
npm install
npm start
</span><span><span class="hljs-comment"># Runs on http://localhost:3000</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1049" data-end="1052" class="">
<h2 data-start="1054" data-end="1079" class="">🔧 Monitoring with ELK</h2>
<p data-start="1081" data-end="1136" class="">To enable logging &amp; monitoring using <strong data-start="1118" data-end="1135">Elastic Stack</strong>:</p>
<pre class="overflow-visible!" data-start="1138" data-end="1184"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> monitoring
docker-compose up -d
</span></span></code></div></div></pre>
<ul data-start="1186" data-end="1297">
<li data-start="1186" data-end="1226" class="">
<p data-start="1188" data-end="1226" class="">Elasticsearch: <a data-start="1203" data-end="1224" rel="noopener" target="_new" class="" href="http://localhost:9200">http://localhost:9200</a></p>
</li>
<li data-start="1227" data-end="1260" class="">
<p data-start="1229" data-end="1260" class="">Kibana: <a data-start="1237" data-end="1258" rel="noopener" target="_new" class="" href="http://localhost:5601">http://localhost:5601</a></p>
</li>
<li data-start="1261" data-end="1297" class="">
<p data-start="1263" data-end="1297" class="">View logs under <code data-start="1279" data-end="1290">todo-logs</code> index.</p>
</li>
</ul>
<hr data-start="1299" data-end="1302" class="">
<h2 data-start="1304" data-end="1343" class="">📋 Agile Implementation (Scrum + XP)</h2>
<h3 data-start="1345" data-end="1371" class="">✅ Team Size: 3 Members</h3>
<ul data-start="1372" data-end="1438">
<li data-start="1372" data-end="1387" class="">
<p data-start="1374" data-end="1387" class="">Product Owner</p>
</li>
<li data-start="1388" data-end="1402" class="">
<p data-start="1390" data-end="1402" class="">Scrum Master</p>
</li>
<li data-start="1403" data-end="1438" class="">
<p data-start="1405" data-end="1438" class="">Developer/Tester Roles (rotating)</p>
</li>
</ul>
<h3 data-start="1440" data-end="1459" class="">🚦 Scrum Events</h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Event | Frequency
-- | --
Daily Standup | Daily
Sprint Planning | Before Sprint
Review | End of Sprint
Retrospective | After Review

</div></div>
<hr data-start="3738" data-end="3741" class="">
<h2 data-start="3743" data-end="3766" class="">📦 Technologies Used</h2>
<ul data-start="3768" data-end="3877">
<li data-start="3768" data-end="3793" class="">
<p data-start="3770" data-end="3793" class="">React, Axios, Bootstrap</p>
</li>
<li data-start="3794" data-end="3822" class="">
<p data-start="3796" data-end="3822" class="">Node.js, Express, Mongoose</p>
</li>
<li data-start="3823" data-end="3842" class="">
<p data-start="3825" data-end="3842" class="">Docker, ELK Stack</p>
</li>
<li data-start="3843" data-end="3877" class="">
<p data-start="3845" data-end="3877" class="">GitHub, VS Code, MongoDB Compass</p></li></ul><!--EndFragment-->
</body>
</html>📘 GitHub Wiki — To-Do List App with Reminder & Monitoring
🧩 Project Overview
This project is a Full Stack To-Do List App developed using:

Frontend: React + Bootstrap

Backend: Node.js + Express + MongoDB

Monitoring: Elastic Stack (ELK)

Agile Framework: Scrum with XP practices (TDD, Refactoring, Pair Programming)

Deployment: GitHub + Localhost (Docker ready)

📁 Folder Structure
bash
Copy
Edit
/todo-app
│
├── /frontend       → React UI
├── /backend        → Express API with MongoDB
└── /monitoring     → Elastic Stack (Logstash, Kibana, Elasticsearch)
🚀 How to Run
🖥️ Backend
bash
Copy
Edit
cd backend
npm install
npm start
# Runs on http://localhost:5000
💻 Frontend
bash
Copy
Edit
cd frontend
npm install
npm start
# Runs on http://localhost:3000
🔧 Monitoring with ELK
To enable logging & monitoring using Elastic Stack:

bash
Copy
Edit
cd monitoring
docker-compose up -d
Elasticsearch: http://localhost:9200/

Kibana: http://localhost:5601/

View logs under todo-logs index.

📋 Agile Implementation (Scrum + XP)
✅ Team Size: 3 Members
Product Owner

Scrum Master

Developer/Tester Roles (rotating)

🚦 Scrum Events
Event	Frequency
Daily Standup	Daily
Sprint Planning	Before Sprint
Review	End of Sprint
Retrospective	After Review
📈 Sprints Summary
Sprint 1
✅ Task Creation UI

✅ Basic CRUD API

🔁 Retrospective: Improve test coverage

Sprint 2
✅ Reminder Feature

✅ MongoDB Integration

🔁 Retrospective: Improve component structure

Sprint 3
✅ Dockerized Monitoring

✅ Elastic Logging Integration

🔁 Retrospective: Setup alerts in Kibana

🔍 XP Practices
👥 Pair Programming
Used VS Code Live Share

Alternated roles: Driver/Navigator

📦 TDD
Jest used for frontend logic testing

Mongoose model validation tests in backend

🧹 Refactoring
Each sprint included cleanup: component splitting, modular code, reusable hooks

✅ User Stories
As a user...	I want to...	So that...
I want to create tasks	So I can track my work	I can stay organized
I want to set reminders	So I don’t forget due tasks	I stay productive
I want notifications for reminders	To be notified of upcoming tasks	I complete work on time
🧪 Acceptance Criteria
Tasks can be added, edited, and deleted

Reminders are saved in MongoDB

One-time alert popup appears when reminder time is due

Logs sent to Elastic and shown in Kibana

🐳 Docker Monitoring Setup
Navigate to /monitoring

Run docker-compose up -d

Access Kibana → Setup Index Pattern → View Logs

📄 Useful Commands
Task	Command
Start Backend	npm start (in /backend)
Start Frontend	npm start (in /frontend)
Start Monitoring Stack	docker-compose up -d
Log Example in Backend	logger.info('Task Created')
📦 Technologies Used
React, Axios, Bootstrap

Node.js, Express, Mongoose

Docker, ELK Stack

GitHub, VS Code, MongoDB Compass
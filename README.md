## Hi, I'm Sufiyaan 👋

Software engineer and **BSc Information Technology** graduate from Richfield Graduate
Institute of Technology, based in Johannesburg, and someone who would rather ship
something than read about shipping it.

I'm open to **full stack, front-end and back-end roles**, and available immediately.

### Why I build

I like the moment a problem stops being abstract. Somebody needs to know what they can
cook with what's in the cupboard, a pharmacy needs to stop losing stock to expiry, or a
practice needs to stop losing patient enquiries in a WhatsApp thread. The fix is a schema,
a few endpoints and an interface that gets out of the way. That's the part I find
genuinely satisfying, and it's why most of what's on this profile is deployed rather than
sitting in a folder.

In September 2026 I spent a month as a **software development intern at Solvemed**, a
South African healthtech company whose practice management software runs 90+ optometry
practices. I specified, built, tested and shipped a recurring appointment scheduling
feature into production: migration, API endpoints, frontend screens and all. Writing code
that real practitioners depend on, against a live schema, under POPIA, taught me more in
four weeks than any tutorial has. It's also where I learned that the interesting bugs hide
in the edges. 

Three things I care about in the code I write:

- **Security belongs in the database, not the interface.** Anyone can open DevTools and
  call the API directly, so my access rules live in the database as row level security
  policies, column permissions and triggers, not in a front-end `if` statement.
- **If it isn't tested, it isn't finished.** My CRM has 151 automated checks across
  database policies, API validation and browser journeys, including deliberate attempts
  to bypass the UI.
- **Someone else has to read this.** Every repo here has a real README explaining what
  the thing does, why it's built that way, and what the trade-offs were.

### Featured projects

**🏥 MediStock**, final year capstone, team of six
A prescription and pharmacy stock management platform in three parts: an Android app for
patients to submit and track prescriptions, a REST API, and a web portal for pharmacy
staff and administrators. I built the patient dashboard, the notifications screen, and the
medicine inventory and stock verification features, working on both the mobile app and the
backend. The team developed on feature branches merged through pull requests, and
presented the finished system to a panel.
*Built with Java, Android, Node.js, Express, MongoDB and JWT. Repository private to the team.*

**🏠 [Staybnb](https://github.com/sufiyaansafy/Staybnb)**, a property rental marketplace
A managed marketplace with four roles. Guests search and book, hosts list properties
through a five step wizard, admins approve host applications, and a SuperAdmin sits above
them. Every booking moves through a strict status flow, pricing is calculated on the
server, ID documents are uploaded for host verified online check-in, and every login, role
change and booking change lands in an audit log.
*Built with ASP.NET Core MVC, .NET 10, C# 14, EF Core 10, SQL Server and Identity.*

**🩺 [Focal Point Optometry CRM](https://github.com/sufiyaansafy/FUTURE_FS_02)** · [Live demo](https://focal-point-crm.vercel.app)
A lead management system for an optometry practice. Patients book an eye test on a public
page, and every request lands in a staff only dashboard that tracks it from new, to
contacted, to converted. Role based access is enforced in the database itself, including a
masking function that hides patient contact details from view-only accounts.
*Built with React 19, Supabase, Edge Functions and row level security. 151 automated tests.*

**💊 [Pharmacy Inventory Management System](https://github.com/sufiyaansafy/Pharmacy-Inventory-Management-System)**, desktop point of sale
Replaces an independent pharmacy's paper records. Administrators manage medicines,
suppliers and staff, while cashiers see only the till and a stock check, because the admin
screens are never built for a till account. Reports cover sales, reorder levels and stock
about to expire, and passwords are stored as SHA-256 hashes.
*Built with Java, Swing, JDBC and MySQL.*

**🍔 [Akhalwayas Signet](https://github.com/sufiyaansafy/FUTURE_FS_03)** · [Live site](https://akhalwayas-signet.vercel.app)
A website for a takeaway in Lenasia, pitched to the owner. The shop's sign rebuilt in 3D, a
Dagwood that comes apart layer by layer as you scroll, and the full menu with an order bag
that sends the order straight to the shop on WhatsApp.
*Built with React, Vite, Three.js and WebGL.*

**🥘 [Pantry Pal](https://github.com/sufiyaansafy/PantryPal)**, a native Android app
Tracks what's actually in your pantry and suggests only the recipes you can cook *in full*.
The interesting part is the matching engine I wrote from scratch: it resolves plurals and
local names, so mielie meal and maize meal are the same thing, converts every quantity to a
common base unit, and refuses to compare weight against volume, because a cup of flour and
a cup of sugar don't weigh the same.
*Built with Java, Android Studio and Supabase. 12 JUnit tests.*

**🧑‍💻 [Personal portfolio](https://github.com/sufiyaansafy/FUTURE_FS_01)** · [Live site](https://sufiyaansafy.vercel.app)
Pre-rendered to static HTML at build time so search engines and social previews read real
content instead of an empty React root. The contact form runs through a serverless function
with validation, honeypot filtering and rate limiting before it touches the database.
*Built with React 19, Vite 8, Deno and PostgreSQL. WCAG AA throughout.*

### Tech I work with

**Languages**
`C#` `Java` `JavaScript` `TypeScript` `Python` `C++` `SQL` `HTML5` `CSS3`

**Frameworks and libraries**
`ASP.NET Core MVC` `Entity Framework Core` `React 19` `Next.js` `Node.js and Express` `Android SDK` `Java Swing` `Vite` `Bootstrap`

**Backend and databases**
`SQL Server` `PostgreSQL` `MySQL` `MongoDB` `Supabase` `Edge Functions (Deno)` `REST APIs` `Row Level Security` `JWT Auth`

**Tools**
`Git` `GitHub` `Visual Studio` `VS Code` `Android Studio` `Vercel` `Gradle` `JUnit`

### Skills

- **Claude Code.** I use it as a working part of my development process: scaffolding,
  refactoring, reviewing my own code before I commit, and getting unstuck faster on
  unfamiliar parts of a stack.
- **Full stack delivery.** Schema design through to a deployed URL, including CI and
  written documentation.
- **Database level security design.** Row level security policies, column permissions,
  triggers and masking functions.
- **Automated testing.** Unit tests, API validation tests and end to end browser journeys.
- **Working in a real team.** Git branching, pull requests, acting on code review, and
  writing handover documentation someone else can pick up.
- **Accessible, responsive interfaces.** WCAG AA contrast, keyboard navigation, mobile
  first layouts.

### What I'm working on

- 🎓 BSc Information Technology, completed December 2026 with 22 subject distinctions
- 🌱 Scrimba's Full Stack Developer Career Path
- 🔭 Deepening what I already build with, and picking up whatever the next project needs
- 💼 Open to full stack, front-end and back-end roles, available immediately

### Let's connect

📫 [sufiyaansafy11@gmail.com](mailto:sufiyaansafy11@gmail.com) &nbsp;·&nbsp;
💼 [LinkedIn](https://www.linkedin.com/in/MohammedSufiyaanSafy-SWE) &nbsp;·&nbsp;
🌐 [sufiyaansafy.vercel.app](https://sufiyaansafy.vercel.app) &nbsp;·&nbsp;
📍 Johannesburg, South Africa

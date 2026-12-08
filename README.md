# Ahmed Alimrani

**Backend Software Engineer** · Python · TypeScript · FastAPI · Node.js · PostgreSQL<br>
Gaza, Palestine · Open to remote roles

I build and test REST APIs, with a focus on API security and access control: making sure every user can reach only the data they're allowed to. I'm a Computer Engineering graduate of the Islamic University of Gaza and a graduate of the Gaza Sky Geeks Market Ready backend program. I also build with LLMs and deep learning.

Currently open to remote backend roles and paid internships.

## Featured work

### CVerge — Recruitment API (Gaza Sky Geeks × Simera)
A FastAPI and PostgreSQL REST API that merges uploaded CVs and LinkedIn exports into one structured candidate profile, using LLM extraction with human review. Built by a 5-developer team.

- Designed role-based and object-level authorization through a central permission matrix for candidates, reviewers and admins, blocking cross-candidate data access; covered by 44 pytest tests
- Served as the team's integrator, merging 9 pull requests into `dev` and `main`
- Fixed a regression that rejected every stored profile, and added regression tests

**Stack:** Python, FastAPI, PostgreSQL, Alembic, RabbitMQ, Docker Compose, JWT, pytest<br>
**Repo:** [Simera-Team/GSG-Project](https://github.com/Simera-Team/GSG-Project)

### Growthly — Mentorship Platform API
Backend for a live platform connecting mentors and mentees through communities and bookable sessions. Graduation project, built by a 4-developer team.

- Co-developed a REST API with 67 endpoints and 14 data models; built 18 of the endpoints, covering community access, user reporting, two-factor authentication settings and the mentee dashboard
- Built community-level access-control middleware and verified it across admin, manager, mentor, mentee and non-member scenarios
- Integrated the Google Calendar API for session scheduling, with booking-conflict detection
- Documented the API with OpenAPI/Swagger

**Stack:** TypeScript, Node.js, Express.js, Prisma, MySQL<br>
**Repo:** [mentorship-platform-api](https://github.com/AhmadAlBarasy/mentorship-platform-api) · **Live:** [growthly.netlify.app](https://growthly.netlify.app/)

### BetweenTheLines.AI — LLM-Powered Message Interpreter
A full-stack app that reads a message and suggests 2–4 possible interpretations, with the tone behind each, so users can reply without misunderstanding.

- Integrated DeepSeek through the OpenAI-compatible SDK, with optional context (relationship, channel, background) to ground the results
- Kept the AI logic in its own service layer, so the model provider can be swapped without touching the API
- Stateless REST API with a React frontend

**Stack:** Node.js, Express.js, React, DeepSeek API<br>
**Repos:** [backend](https://github.com/AhmedOmar02/between-the-lines-ai) · [frontend](https://github.com/AhmedOmar02/between-the-lines-ai-frontend) · **Live:** [between-the-lines-ai-frontend.vercel.app](https://between-the-lines-ai-frontend.vercel.app/)

### Damage Vision — Building Damage Detection
A deep learning project, inspired by reconstruction needs in Gaza, that classifies building photos as destroyed or not destroyed.

- Trained a binary image-classification model with TensorFlow/Keras
- Served the model through a Django REST Framework backend with a React demo frontend
- Next step: multi-level damage scoring

**Stack:** Python, TensorFlow/Keras, Django REST Framework, React<br>
**Repos:** [model](https://github.com/AhmedOmar02/Damage_Vision_project) · [backend](https://github.com/AhmedOmar02/Damage-Vision-backend)

## Tech stack

- **Languages:** Python, TypeScript, JavaScript, Java, SQL
- **Backend:** FastAPI, Django REST Framework, Node.js, Express.js, Prisma, REST API design, JWT, RBAC
- **Databases:** PostgreSQL, MySQL
- **AI/ML:** LLM integration (OpenAI-compatible APIs), TensorFlow/Keras
- **Testing & DevOps:** pytest, Postman, Docker, Docker Compose, RabbitMQ, GitHub Actions, Git, Linux

## Contact

- Email: ahmedalimrany@gmail.com
- LinkedIn: [linkedin.com/in/ahmed-alimrany](https://linkedin.com/in/ahmed-alimrany)

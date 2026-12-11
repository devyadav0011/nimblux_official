<div align="center">

# NIMBLUX

### Discover. Learn. Build. Get Hired.

**Technology • Innovation • Community**

An independent, AI-powered student opportunity, education and career ecosystem.

[![Website](https://img.shields.io/badge/Website-nimblux.xyz-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.nimblux.xyz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nimblux-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/joinnimblux/)
[![GitHub](https://img.shields.io/badge/GitHub-Nimblux-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nimblux)

[Explore opportunities](https://www.nimblux.xyz/opportunities) · [Our community](https://www.nimblux.xyz) · [Report an issue](https://github.com/Nimblux/nimblux/issues)

</div>

---

## About Nimblux

Nimblux is building a unified ecosystem for students, developers, creators, innovators and early-career professionals to discover meaningful opportunities, develop practical skills and build their careers.

Students often have to navigate fragmented platforms to find internships, jobs, hackathons, scholarships and learning resources. Nimblux brings these experiences together with personalized career tools, community programs and an integrated workspace for students and event organizers.

**Our mission:** Make access to education, innovation and career opportunities easier, more inclusive and more actionable.

**Our vision:** Build a trusted student ecosystem where talent can discover opportunities, demonstrate skills and turn ideas into real-world impact.

## What you can do with Nimblux

| Discover | Learn | Build | Get hired |
| :--- | :--- | :--- | :--- |
| Internships, jobs, hackathons, scholarships and events | Learning tracks, skill development and AI guidance | Projects, competitions, teams and innovation programs | Career planning, resume analysis and application tracking |

## Platform features

| Module | Capabilities |
| :--- | :--- |
| **Opportunity discovery** | Search, category filters, verification status, compensation and registration-fee filters, deadline alerts |
| **Student dashboard** | Application timelines, deadline calendar, calendar exports and privacy controls |
| **Nimblux AI** | Eligibility-aware opportunity matching, resume analysis, skill-gap insights, career roadmaps, interview and cover-letter assistance |
| **Hackathon & organizer studio** | Multi-stage screening, configurable forms, team management, weighted judging, bulk decisions and CSV exports |
| **Digital credentials** | PDF certificates with QR-based verification |
| **Learning & project showcase** | Learning tracks, student projects and builder leaderboard |
| **Community & partnerships** | Campus ambassador program, referrals and partnership portal |
| **Administration** | Role-based operations, feature flags and audit logs |

The feature list reflects the repository's documented platform capabilities. Availability may vary with configuration, permissions and feature flags.

### Explore the platform

- [Opportunities](https://www.nimblux.xyz/opportunities)
- [Hackathons](https://www.nimblux.xyz/hackathons)
- [Events](https://www.nimblux.xyz/events)
- [Nimblux AI](https://www.nimblux.xyz/ai)
- [Campus ambassador program](https://www.nimblux.xyz/ambassador)
- [Gallery](https://www.nimblux.xyz/gallery)
- [Certificate verification](https://www.nimblux.xyz/certificates/verify)

## Technology stack

![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?style=flat-square&logo=prisma)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

| Layer | Technology |
| :--- | :--- |
| Application | Next.js 14 (App Router), React 18, TypeScript |
| UI | Tailwind CSS, Lucide React |
| Database | PostgreSQL, Prisma ORM |
| Authentication & validation | JWT, bcryptjs, Zod, configured OAuth providers |
| Media & communication | Cloudinary, Nodemailer |
| Credentials & data exports | pdf-lib, QRCode, Papa Parse, JSZip |
| Quality | Vitest, ESLint, TypeScript |

See [`package.json`](./package.json) for the authoritative dependency list.

## Getting started

### Prerequisites

- Node.js 22 LTS or another supported Node.js version compatible with the project
- npm and Git
- A PostgreSQL database for local development
- Appropriate credentials for the optional integrations you intend to use

### 1. Clone the repository

```bash
git clone https://github.com/Nimblux/nimblux.git
cd nimblux
npm install
```

### 2. Configure the environment

Copy the example environment file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the relevant values in `.env`, starting with the database connection, a strong JWT secret and the application URL. Depending on the features you use, configure OAuth, Cloudinary and SMTP credentials as well.

Refer to [`.env.example`](./.env.example) and the [environment variable reference](./ENVIRONMENT_VARIABLES.md) for the complete configuration. Never commit secrets or production credentials.

### 3. Initialize the database

```bash
npx prisma generate
npx prisma migrate deploy
```

Use a dedicated local development database. Follow the [database documentation](./DATABASE_SCHEMA.md) if your environment requires additional setup or migration steps.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Development commands

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Start the development server |
| `npm run build` | Generate Prisma Client and build the application |
| `npm run start` | Start the production build |
| `npm run lint` | Run lint checks |
| `npm run typecheck` | Check TypeScript types |
| `npm test` | Run the automated test suite |
| `npm run db:studio` | Open Prisma Studio |
| `npm run db:seed` | Seed a development database, when appropriate |

Before submitting changes, run:

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

## Documentation

| Document | Description |
| :--- | :--- |
| [Architecture](./ARCHITECTURE.md) | System design and platform independence |
| [AI architecture](./AI_ARCHITECTURE.md) | Independent AI design, privacy and matching logic |
| [API documentation](./API_DOCUMENTATION.md) | Backend endpoints and access requirements |
| [Database schema](./DATABASE_SCHEMA.md) | Data models and migrations |
| [Environment variables](./ENVIRONMENT_VARIABLES.md) | Runtime configuration |
| [Security](./SECURITY.md) | Security controls and role-based access |
| [Deployment guide](./DEPLOYMENT_GUIDE.md) | Releases, feature flags and rollback procedures |
| [Implementation plan](./IMPLEMENTATION_PLAN.md) | Phased platform development |
| [Project audit](./PROJECT_AUDIT.md) | Security, logic and UX audit |
| [SEO report](./SEO_REPORT.md) | Search discoverability and structured data |
| [Performance report](./PERFORMANCE_REPORT.md) | Build and performance findings |
| [Test report](./TEST_REPORT.md) | Recorded verification results |
| [Changelog](./CHANGELOG.md) | Release history |

## Platform principles

- **Student-first:** Design around accessibility, clarity and practical career outcomes.
- **Trust and transparency:** Clearly distinguish verified opportunities, compensation and application status.
- **Privacy by design:** Protect personal information, resumes and credentials; enforce authorization on the server.
- **Independent architecture:** Nimblux maintains its own application, authentication, database and AI capabilities without depending on another career platform.
- **Continuous improvement:** Prioritize reliability, accessibility, performance, testing and useful community feedback.

## Contributing

Ideas, bug reports and proposed improvements are welcome for review. Before starting a large change, open an issue to discuss the scope with the maintainers.

1. Check the [issue tracker](https://github.com/Nimblux/nimblux/issues) for existing reports.
2. If authorized to contribute code, fork or clone the repository and create a focused branch.
3. Follow the existing code style and keep changes small and well documented.
4. Run the relevant tests, lint, type checks and build.
5. Submit a pull request describing the change, motivation and verification steps.

Please do not include credentials, personal information, production data or security vulnerability details in public issues. For security concerns, follow the guidance in [SECURITY.md](./SECURITY.md).

## Community & contact

| Channel | Link |
| :--- | :--- |
| Official website | [nimblux.xyz](https://www.nimblux.xyz) |
| LinkedIn | [Nimblux](https://www.linkedin.com/company/joinnimblux/) |
| Instagram | [@joinnimblux](https://www.instagram.com/joinnimblux/) |
| YouTube | [@joinnimblux](https://www.youtube.com/@joinnimblux) |
| GitHub | [Nimblux organization](https://github.com/Nimblux) |
| Email | [admin@nimblux.xyz](mailto:admin@nimblux.xyz) |

**Founder & CEO:** Dev Kumar

## License

No root `LICENSE` file was found in the repository when this README was prepared. Public visibility does not imply an open-source license. Contact the maintainers for permission to reuse, redistribute or modify the code beyond rights granted by applicable terms or law.

---

<div align="center">

**Building the future of learning, careers and innovation — together.**

If you believe in the vision, consider starring the repository and sharing Nimblux with your community.

[Visit Nimblux](https://www.nimblux.xyz) · [Follow on LinkedIn](https://www.linkedin.com/company/joinnimblux/) · [GitHub](https://github.com/Nimblux)

Made for the next generation of builders.

</div>

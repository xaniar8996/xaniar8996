<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Xaniar Naghavian — Frontend Developer" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/xaniar-naghavian-53147b2bb/">LinkedIn</a> ·
  <a href="https://t.me/Xaninv">Telegram</a> ·
  <a href="mailto:xanitech.official@gmail.com">Email</a>
</p>

I build web products end to end, from the idea to the interface, with a background in **branding and digital marketing**.

## Featured work

| Project | What it is | Stack | Status |
| --- | --- | --- | --- |
| **Karno**<br>[Frontend](https://github.com/xaniar8996/Karno-Frontend) · [Backend](https://github.com/xaniar8996/Karno-Backend) | Persian (RTL) resume builder with OTP verification, templates and an admin panel | Next.js, TypeScript, Express, MongoDB | Complete, still improving |
| [**SecureSho**](https://github.com/xaniar8996/SecureSho) | Strong password generator, frontend only | TypeScript | Finished |
| **SoloDesk** | My current main project | Next.js, TypeScript, Express, Postgres , Prisma | In development |

## Toolbox

| Layer | Tools |
| --- | --- |
| **Interface** | React · Next.js (App Router) · TypeScript · Tailwind CSS |
| **State and data** | TanStack Query · Zustand · Axios |
| **Forms and validation** | React Hook Form · Zod |
| **Backend** | Node.js · Express · MongoDB · JWT |

## How Karno fits together

```mermaid
flowchart LR
  U([User]) --> N[Next.js UI<br/>RTL, TypeScript]
  N --> P[Route handler proxy]
  P --> A[Express API<br/>JWT, rate limiting]
  A --> D[(MongoDB)]
  A --> C[Cloudinary]
  A --> M[Email / OTP]
```

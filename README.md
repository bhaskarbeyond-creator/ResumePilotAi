# ResumePilotAi

Open-source full-stack AI resume builder, rich document editor, and career workflow platform.

## Overview

ResumePilotAi is an active full-stack web application built with React 19, Vite, TypeScript, Tailwind CSS, and a Node.js/MySQL backend. It provides interactive resume authoring, PDF/DOCX export, security header verification, and automated end-to-end testing.

## Repository Structure

- `frontend/` — React 19 + Vite + Tailwind CSS client, rich-text editors (Tiptap, Lexical, Puck), and Playwright/Vitest tests
- `backend/` — Node.js API services, MySQL integration, and enterprise/payment test suites
- `api/` & `shared/` — API endpoints and shared modules
- `scripts/` — Security header generation/verification, API inventory, and disaster-recovery scripts
- `docs/` — Architecture and operational documentation

## Getting Started

```bash
# Start frontend development server
npm run dev

# Build frontend for production
npm run build

# Run security, backend, and enterprise test suites
npm test
```

## Contributing

Contributions, issues, and feature requests are welcome. Please open an issue or submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

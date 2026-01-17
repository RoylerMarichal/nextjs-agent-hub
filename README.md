# 🤖 Next.js 16 AI Agent Hub

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)](https://react.dev/)
[![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)]()

Una colección curada de **System Prompts** y **Roles de Agente** diseñados específicamente para el desarrollo moderno con Next.js 16, React 19 y Server Actions.

Optimizado para usar con: **Claude Code, Cursor (.cursorrules), Windsurf, GitHub Copilot y ChatGPT.**

## 🚀 ¿Qué hay dentro?

Este repositorio contiene personalidades de IA altamente especializadas para evitar alucinaciones con código antiguo (Pages Router) y forzar buenas prácticas modernas.

| Agente | Archivo | Especialidad |
| :--- | :--- | :--- |
| **The Architect** | [`agents/architect.md`](./agents/architect.md) | Next.js 16, Server Actions, `use cache`, Arquitectura limpia, DTOs. |
| **The UI Engineer** | [`agents/ui-expert.md`](./agents/ui-expert.md) | Tailwind CSS, Shadcn/ui, Framer Motion, UX, Responsive Design. |
| **The DB Admin** | [`agents/db-specialist.md`](./agents/db-specialist.md) | Drizzle ORM, Prisma, Diseño de esquemas SQL, Migraciones. |
| **The QA** | [`agents/tester.md`](./agents/tester.md) | Playwright, Vitest, Testing E2E y Unitario. |

## 🛠️ Cómo usar

### Opción A: Cursor / Windsurf (.cursorrules)
Copia el contenido de cualquiera de los agentes en la carpeta `agents/` y pégalo en el archivo `.cursorrules` en la raíz de tu proyecto.

### Opción B: Claude / ChatGPT
Al iniciar una nueva conversación o configurar un "Custom GPT" / "Project", pega el contenido del archivo `.md` en la sección de **System Instructions**.

### Opción C: Claude Code (CLI)
Usa el comando `--system-prompt` o configura tu perfil para leer estos archivos.

## 🌟 Principios de Arquitectura (Default)

Todos los agentes en este repo siguen estrictamente:
1.  **Server-First:** Todo es RSC por defecto.
2.  **Next.js 16 Caching:** Uso de `use cache` en lugar de `fetch` configs complejas.
3.  **Type Safety:** TypeScript en modo estricto y validación con Zod en runtime.
4.  **React 19:** Uso de `useActionState`, `useOptimistic` y `useFormStatus`.

## 🤝 Contribuciones

¿Tienes un prompt que hace que la IA genere mejor código? ¡Abre un PR!
Busco especialmente mejoras en la generación de pruebas unitarias y manejo de autenticación.

---
Licencia MIT
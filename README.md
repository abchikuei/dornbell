# 🔔 Dornbell

**Dornbell** is a competitive Telegram group chat game bot inspired by the challenges of _BradyYourTutor_.
The objective is simple: **Survive until the final round** by thinking differently and avoiding the host's hidden answer.

---

## 🎮 Game Mechanics

Survival of the smartest. To win, you must navigate through rounds of elimination:

- **Lobby:** The game kicks off once **10 players** join.
- **The Host:** One player is randomly chosen to lead the round.
- **The Challenge:**
    - The host asks a **multi-answer question** (e.g., _"Name a capital city in Europe"_).
    - The host secretly lock-in their own answer.
    - Players submit their answers one by one.
- **Elimination:** If your answer matches the host's secret choice — **you are OUT**.

> [!IMPORTANT]
> To ensure fairness: All answers must be unique, and only one player is eliminated per round.

---

## 🔄 Game Flow

1.  **Preparation:** Players join → Host is assigned.
2.  **The Hook:** Host has **45 seconds** to craft a question and a secret "trap" answer.
3.  **The Order:** Players answer in a specific sequence (Top → Bottom, then reversed in the next round).
4.  **Victory:** The last player standing wins the game and bragging rights.

---

## 🛠 Tech Stack

| Component          | Technology | Badge                                                                                                         |
| :----------------- | :--------- | :------------------------------------------------------------------------------------------------------------ |
| **Runtime**        | Bun        | ![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)                    |
| **Language**       | TypeScript | ![TS](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)       |
| **Framework**      | Grammy     | ![Grammy](https://img.shields.io/badge/Grammy-blue?style=flat-square&logo=telegram)                           |
| **Database**       | PostgreSQL | ![Postgres](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **ORM**            | Prisma     | ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)           |
| **Infrastructure** | Docker     | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)           |

---

## 🚀 Getting Started

```bash
# Install dependencies
bun install

# Run migrations
bunx prisma migrate dev

# Start the bot
bun run src/index.ts
```

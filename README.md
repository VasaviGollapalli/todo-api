\# Todo API (Express + Prisma + MySQL)



\## Prerequisites

\- Node.js 18+ (tested with 22.x)

\- Docker Desktop (for local MySQL)



\## Quickstart

```bash

\# 1) Start MySQL (host port 3307)

docker compose up -d



\# 2) Configure environment

copy .env.example .env



\# 3) Install \& initialize Prisma

npm install

npx prisma generate

npx prisma migrate dev --name init



\# 4) Run the API

npm run dev   # http://localhost:4000



---------------------------





Environment Variables



Create .env 



DATABASE\_URL="mysql://root:password@localhost:3307/todo\_app"

PORT=4000

CORS\_ORIGIN=http://localhost:3000





Endpoints



GET /tasks



GET /tasks/:id



POST /tasks

Body: { "title": string, "color": "red" | "blue" | "green" }



PUT /tasks/:id

Body: { "title"?: string, "color"?: "red" | "blue" | "green", "completed"?: boolean }



DELETE /tasks/:id



-----------------------


Quick test (PowerShell):




$api = 'http://localhost:4000'

$h = @{ 'Content-Type' = 'application/json' }



\# Create

$body = @{ title='Sample task'; color='red' } | ConvertTo-Json

Invoke-RestMethod -Uri "$api/tasks" -Method Post -Headers $h -Body $body



\# List

Invoke-RestMethod -Uri "$api/tasks"



\# Update (toggle completed)

$update = @{ completed = $true } | ConvertTo-Json

Invoke-RestMethod -Uri "$api/tasks/1" -Method Put -Headers $h -Body $update



\# Delete

Invoke-RestMethod -Uri "$api/tasks/1" -Method Delete



---







Tech \& Notes



Stack: Express.js, Prisma ORM, MySQL, TypeScript, Zod (validation)



DB schema: Task { id, title, color, completed, createdAt, updatedAt }



CORS: Allows http://localhost:3000 (Next.js frontend)



Ports: MySQL 3307 (host) → 3306 (container); API on 4000



-----



Scripts



npm run dev — start API (ts-node-dev)



npx prisma generate — generate Prisma client



npx prisma migrate dev --name <name> — create/apply migration


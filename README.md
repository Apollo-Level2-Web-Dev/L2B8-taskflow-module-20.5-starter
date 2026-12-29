# Taskflow | Module 20.5 | Starter

Level 2 Batch 8 · Mission 4 · Many-to-Many Relationships, Migrations and Drizzle Relational Queries

[Starter](https://github.com/Apollo-Level2-Web-Dev/L2B8-taskflow-module-20.5-starter) · [Finished](https://github.com/Apollo-Level2-Web-Dev/L2B8-taskflow-module-20.5-finished)

## Run locally

Install Bun, Node.js and PostgreSQL. Create an empty local database. Open the folder containing package.json.

```powershell
bun install --frozen-lockfile
Copy-Item .env.example .env
```

If .env exists, skip the copy. Set DATABASE_URL to your local PostgreSQL database. Keep .env private. The default port is 9000.

```sh
bun run db:migrate
bun run typecheck
bun run check
bun run dev
```

Open http://localhost:9000/api/users. Use `bun run db:studio` in another terminal to inspect your local database. The existing Postman collection includes DELETE requests. Use a disposable database.

## Where this version stops

This is the end of Module 20. Only users has a migration. The profiles and todos schemas are already present. Follow video 20-5-1 to add tags and todo_tags. Then run `bun run db:generate`, inspect the generated SQL and run `bun run db:migrate` again. Use the same working copy throughout or start Finished with a separate database. Do not combine independently generated migration histories.

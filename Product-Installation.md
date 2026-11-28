# Product Installation

Everything runs on your computer with one command: the app, a local Supabase (database, sign-in, photo storage), two ready-made accounts and demo data. No `.env` files, Supabase account or Google account needed.

## Steps

1. Install and start **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** (check with `docker compose version`).
2. Get the code and start it:

   ```bash
   git clone https://git.cs.usask.ca/cmpt370-group/cmpt370-project.git
   cd cmpt370-project
   docker compose up --build
   ```

3. Wait until the output settles (first run: several minutes), then open [http://localhost:5173](http://localhost:5173).
4. Press **Get Started**, then **Demo admin** or **Demo student**, then **Sign in**:

   | Account | Email | Password |
   |---------|-------|----------|
   | Admin (general admin, and runs every demo club) | `admin@example.com` | `admin-password` |
   | Student (has followed clubs, event sign-ups and liked photos) | `student@example.com` | `student-password` |

5. Stop with `Ctrl+C`.

## Good to know

- `docker compose up` again keeps the data; `docker compose down -v` wipes it and starts fresh.
- There is no Google sign-in in this local copy, so the sign-in page shows email and password. **Create account** makes a new account that goes through the setup wizard.
- "My location" is pinned to campus, so Incident now, Activity now and pin placement work from home.
- Needs internet for the map tiles and demo photos, and ports 5173, 8000 and 54321 free.
- Demo events in the past? `docker compose run --rm setup` re-times them.
- Something failing? `docker compose logs setup backend`.

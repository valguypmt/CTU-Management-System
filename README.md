# CTU Student Account Management System - InfoSec

> A course project for CT005D05 (Semester 1, 2026–2027). This independent student project is not affiliated with Can Tho University.

## Overview

A static web application for student email verification, account requests, password recovery, account-status lookup, and feedback. The frontend uses HTML, CSS, and JavaScript; Supabase provides authentication, PostgreSQL, Row Level Security (RLS), and database RPCs.

## Features

- **Account lookup:** Sign in with a student email and website password to view the account name and request status.
- **Registration:** Verify an `@student.ctu.edu.vn` email with an 8-digit OTP, then submit an account-name request for moderator review.
- **Password recovery:** Verify an email OTP and set a new website password through Supabase Auth.
- **Feedback:** Submit and track feedback, read moderator replies, or delete your own feedback. Each student can have up to three feedback items.
- **Moderator tools:** Sign in with a password and email OTP; review, search, filter, create, update, and remove account records; manage feedback.
- **Project information:** Browse the introduction, images, video, and FAQ.

## Built With

- HTML, CSS, and JavaScript
- Supabase Auth
- Supabase PostgreSQL, RLS, and PostgREST RPCs

## Project Structure

```text
.
├── index.html                         # Home page and account lookup
├── user.html                          # Student registration, recovery, and feedback
├── moderator.html                     # Moderator dashboard
├── public/assets/                     # Media assets
├── src/
│   ├── index.css / index.js           # Home page styles and behavior
│   ├── user.css / user.js             # Student page styles and behavior
│   └── moderator.css / moderator.js   # Moderator page styles and behavior
└── supabase/
    ├── config.toml                    # Local Supabase Auth defaults
    └── migrations/
        └── 20261128150000_secure_account_workflow.sql
```

## Development

No install or build step is required.

```powershell
# Run the static site locally
python -m http.server 8000

# Open http://localhost:8000/index.html
Start-Process "http://localhost:8000/index.html"
```

### Supabase setup

1. Create a project in the [Supabase Dashboard](https://supabase.com/dashboard).
2. In **SQL Editor**, run the complete [`supabase/migrations/20261128150000_secure_account_workflow.sql`](./supabase/migrations/20261128150000_secure_account_workflow.sql) migration once. Confirm that RLS is enabled and RPC migration functions run successfully.
3. In **Authentication → Providers**, enable Email sign-up and confirmations. Set OTP length to **8 digits**, password minimum to **8 characters**, and configure SMTP for reliable delivery.
4. Add `http://localhost:8000/**` and `http://127.0.0.1:8000/**` to the allowed redirect URLs. Add the deployed GitHub Pages URL after deployment.
5. Copy the Project URL and anon/public key from **Project Settings → API**, then replace the sample values at the top of [`src/index.js`](./src/index.js) and [`src/moderator.js`](./src/moderator.js).
6. Create the moderator account in **Authentication → Users**, confirm its email, and grant the role through SQL in the SQL Editor:

   ```sql
   UPDATE auth.users
   SET raw_app_meta_data =
     COALESCE(raw_app_meta_data, '{}'::jsonb) || '{"role":"moderator"}'::jsonb
   WHERE lower(email) = lower('moderator@example.com');
   ```

### Deployment and security

- Deploy the repository's static files from its root using GitHub Pages or another static host; no build command is needed.
- In Supabase Auth, set the deployed site as the **Site URL** and add it to the allowed redirect URLs. For GitHub Pages, include the repository path (for example, `https://<username>.github.io/<repository>/**`).
- The anon/publishable key is expected in browser code. Never expose a service-role key or database password, and review commits before publishing.
- Keep RLS enabled and grant the moderator role only to trusted users. Use test accounts and unique passwords; do not use real student data.

### Quick troubleshooting

- **OTP missing:** Check Spam, confirm the signup/reset templates include `{{ .Token }}`, and verify SMTP, OTP settings, and redirect URLs.
- **Invalid login:** Confirm the email and website password. Account lookup uses Supabase Auth credentials; use password recovery if needed.
- **Function not found / schema-cache error:** Verify the migration ran to completion, wait for the Supabase API schema cache to refresh, then reload the site.
- **Migration reports duplicate emails or account names:** Resolve existing normalized duplicates before rerunning the migration. Back up and review an existing database before applying it.
- **Redirect or confirmation errors:** Check the Supabase Site URL and allowed redirect URLs against the exact local or deployed URL, including the GitHub Pages repository path.

## License

- © 2026 Valguy. Licensed under GNU AGPLv3.
- Media & Branding: Campus photographs are sourced from the Góc ảnh CTU gallery on the official Can Tho University website (© 2026 Đại học Cần Thơ). The custom InfoSec-themed logo is a student-created adaptation for educational demonstration purposes. All institutional photos and university-inspired branding are excluded from the AGPL-3.0 license.
LIVE BUS TRACKER — GITHUB PAGES READY

Files
- index.html: your website's homepage, ready for GitHub Pages.

Publish from your Android phone
1. Sign in at https://github.com/ (create an account if needed).
2. Tap +, choose New repository.
3. Name it live-bus-tracker. Choose Public, then Create repository.
4. In the repository, choose Add file > Upload files.
5. Upload index.html from this package. Commit the upload.
6. Open repository Settings > Pages.
7. Under Build and deployment, choose Deploy from a branch.
8. Select branch main and folder /(root), then Save.
9. Wait a few minutes. GitHub will show your site URL, normally:
   https://YOUR-GITHUB-USERNAME.github.io/live-bus-tracker/

Important security notes
- Supabase publishable/anon key can be used in browser code; protect data with RLS and policies.
- NEVER put a Groq/AI provider secret or Supabase service-role key in index.html or GitHub.
- The AI key should remain in Supabase Edge Function Secrets.
- This static website is public when hosted with GitHub Pages. User report data should remain protected by Supabase Auth + RLS.
- The current app depends on external CDN scripts and your Supabase project. It needs internet access.
- Test login, report submission/history, file uploads and AI review after publishing. The live frontend has not been verified in production yet.

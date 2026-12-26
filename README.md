# YoSaver on Vercel
1. Upload these files to a private GitHub repository.
2. On vercel.com: Add New > Project > import the repository.
3. In the project's Storage tab, add a Neon Postgres database and connect it (this sets DATABASE_URL).
4. In Settings > Environment Variables add ANTHROPIC_API_KEY, SECRET_KEY (40+ random characters), ADMIN_ID, ADMIN_PASS.
5. Redeploy. Admin page: /admin

Use a long ADMIN_PASS that cannot be guessed from the site name. Turn on 2-step login for GitHub, Vercel and Anthropic.

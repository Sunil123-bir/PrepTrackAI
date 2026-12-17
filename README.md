# ============================================================
# FILE: .env.example
# ============================================================
cat << 'EOF' > .env.example
# Copy this file to .env.local and set the private server-side values below.
# Never use the NEXT_PUBLIC_ prefix for credentials.
GEMINI_API_KEY=""

# Optional MongoDB Atlas or local MongoDB connection string.
# Leave blank to use the persistent SQLite development database.
MONGODB_URI=""
MONGODB_DB="preptrack_ai"

# Generate a unique secret of at least 32 characters for production.
SESSION_SECRET=""

# Generate a unique key with: node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
DATA_ENCRYPTION_KEY=""

# Optional email settings used by the forgot-password flow.
APP_URL="http://localhost:3000"
SMTP_HOST=""
SMTP_PORT="587"
SMTP_USER=""
SMTP_PASSWORD=""
SMTP_FROM=""
EOF

# ============================================================
# FILE: .gitignore
# ============================================================
cat << 'EOF' > .gitignore
# See https://help.github.com/articles/ignoring-files/ for more about ignoring files.

# dependencies
/node_modules
/.pnp
.pnp.*
.yarn/*
!.yarn/patches
!.yarn/plugins
!.yarn/releases
!.yarn/versions

# testing
/coverage

# next.js
/.next/
/out/

# production
/build

# Local development database
/data/preptrack-dev.sqlite*

# misc
.DS_Store
*.pem

# debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.pnpm-debug.log*

# env files (can opt-in for committing if needed)
.env*

# vercel
.vercel

# typescript
*.tsbuildinfo
next-env.d.ts
EOF

# ============================================================
# FILE: AGENTS.md
# ============================================================
cat << 'EOF' > AGENTS.md
<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
EOF

# ============================================================
# FILE: eslint.config.mjs
# ============================================================
cat << 'EOF' > eslint.config.mjs
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";
import nextTs from "eslint-config-next/typescript";

const eslintConfig = defineConfig([
  ...nextVitals,
  ...nextTs,
  // Override default ignores of eslint-config-next.
  globalIgnores([
    // Default ignores of eslint-config-next:
    ".next/**",
    "out/**",
    "build/**",
    "next-env.d.ts",
  ]),
]);

export default eslintConfig;
EOF

# ============================================================
# FILE: package.json
# ============================================================
cat << 'EOF' > package.json
{
  "name": "ai-nexus",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "@types/better-sqlite3": "^9.6.0",
    "bcryptjs": "^3.0.3",
    "better-sqlite3": "^13.2.0",
    "lucide-react": "^1.75.0",
    "mongodb": "^7.10.0",
    "next": "16.4.6",
    "nodemailer": "^10.6.6",
    "react": "19.3.0",
    "react-dom": "19.3.0"
  },
  "devDependencies": {
    "@tailwindcss/turbopack": "4.3.3",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "eslint-config-next": "16.4.6",
    "tailwindcss": "4.3.3",
    "typescript": "^5"
  }
}
EOF
```[cite: 1, 2, 3, 4, 5]

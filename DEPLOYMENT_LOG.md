# DEPLOYMENT_LOG.md

> Fill in this document as you debug and fix the deployment. This is part of your submission.

---

link: https://notevault-secure-deployment.onrender.com

## 1. What Failed?

The application was configured with hardcoded secrets and did not validate required environment variables at startup. During deployment, the service could fail when attempting database connections or JWT operations because the required configuration was not guaranteed to exist.

Example deployment error:

```text
Error: Missing required environment variables
DATABASE_URL not found
JWT_SECRET not found
Application exited with status code 1
```

---

## 2. Root Cause Analysis

| # | Issue Found                              | File(s) Affected   | Why It Caused a Failure                                                                                |
| - | ---------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------ |
| 1 | Hardcoded database connection string     | src/config/db.js   | Sensitive credentials were exposed in source code and could not be changed per environment.            |
| 2 | Hardcoded JWT secret                     | src/routes/auth.js | JWT tokens relied on a secret embedded in code, creating a major security risk.                        |
| 3 | Missing environment validation           | src/index.js       | The application could start even when required variables were missing, causing runtime failures later. |
| 4 | Missing Render environment configuration | render.yaml        | Production deployments were not guaranteed to receive DATABASE_URL and JWT_SECRET values.              |

---

## 3. Fixes Applied

### Fix 1:

Created a `.env` file and moved all sensitive values (`DATABASE_URL`, `JWT_SECRET`) into environment variables.

### Fix 2:

Added `.env` to `.gitignore` and created `.env.example` with placeholder values to document required configuration.

### Fix 3:

Refactored the codebase to use:

```javascript
process.env.DATABASE_URL
process.env.JWT_SECRET
```

instead of hardcoded strings.

### Fix 4:

Implemented a `validateEnv()` function in `src/index.js` that checks for required environment variables during startup and terminates the application with `process.exit(1)` if any are missing.

### Fix 5:

Updated `render.yaml` to define production environment variables and configured:

```yaml
- key: JWT_SECRET
  generateValue: true
```

to automatically generate a secure secret in Render.

---

## 4. Redeploy Proof

* **Render Dashboard Screenshot**: Attached in submission.
* **Health Check Response**:

```json
{
  "status": "ok",
  "message": "NoteVault API is running"
}
```

* **Render Logs (successful startup)**:

```text
==> Build successful
==> Deploying...
🚀 NoteVault API running on port 10000
==> Your service is live
```

---

## 5. Key Takeaways

This exercise reinforced the importance of separating configuration from source code. Sensitive information such as database credentials and JWT secrets should never be hardcoded or committed to GitHub. Implementing environment validation ensures that deployment issues are detected immediately rather than causing difficult-to-debug runtime failures.

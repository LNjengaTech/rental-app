## Full Development Plan/Stages

This is a phased plan. Using Git for version control from day one.

### Stage 1: Project Initialization
- **Goal**: Set up base structure.
- **Steps**:
  1. Install Node.js (v20+), npm/yarn/pnpm.
  2. Run `npx create-next-app@latest my-rent-app --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"`.
  3. Navigate to `my-rent-app` and run `npm run dev` to verify.
  4. Set up Git: `git init`, create repo on GitHub, add `.gitignore` (include `.env`, `node_modules`).
  5. Create `.env.local`: Add placeholders (e.g., `DATABASE_URL=`, `CLERK_SECRET_KEY=`).
  6. Inspect: Run linter (`npm run lint`), ensure no errors.
- **Tools**: VS Code with extensions (ESLint, Prettier, Tailwind IntelliSense).
- **Output**: Running skeleton app at http://localhost:3000.

### Stage 2: Dependency Installation
- **Goal**: Add all required packages.
- **Steps**:
  1. Core: `npm i prisma @prisma/client zod react-hook-form @tanstack/react-query axios`.
  2. Auth: `npm i @clerk/nextjs` (or next-auth).
  3. Styling/UI: Already Tailwind(should support both dark and light mode); add `npm i lucide-react` for icons.
  4. Payments (later): `npm i stripe` (if hybrid), but for M-Pesa, just axios.
  5. Dev Tools: `npm i -D jest ts-jest @types/jest cypress`.
  6. Update `tsconfig.json` for aliases.
  7. Inspect: Run `npm audit` for vulnerabilities; pin versions in `package.json`.
- **Output**: `package.json` with all deps; no install errors.

### Stage 3: Database Setup
- **Goal**: Schema and connection.
- **Steps**:
  1. Sign up for free PostgreSQL (Supabase/Neon).
  2. `npx prisma init` → Update `schema.prisma` with models (User, Tenant, Lease, Payment, etc.).
  3. Add relations (e.g., Payment belongsTo Lease).
  4. `npx prisma generate` and `npx prisma db push`.
  5. Seed data: Create `prisma/seed.ts` with test users.
  6. Inspect: Query DB via Prisma Studio (`npx prisma studio`); ensure ACID tests (e.g., transaction rollback).
- **Output**: Migrated DB with schemas.

### Stage 4: Authentication and RBAC
- **Goal**: Secure user management.
- **Steps**:
  1. Follow Clerk docs: Add `<ClerkProvider>` in `layout.tsx`; create sign-in/up pages.
  2. Store roles in Clerk metadata (via webhook or admin panel).
  3. Middleware: In `middleware.ts`, protect routes based on role.
  4. Implement RBAC: Use CASL or simple if-checks in components/API routes.
  5. Add MFA/email verification.
  6. Test: Manual login; attempt unauthorized access.
  7. Inspect: Check for session leaks; use OWASP ZAP for basic scans.
- **Output**: Functional auth with roles.

### Stage 5: Core UI/Features
- **Goal**: Build main functionalities.
- **Sub-phases**:
  1. **Dashboards**: Tenant (payments, maintenance); Landlord (overviews, reports). Use Tailwind for responsive grids/charts and dark/light mode support.
  2. **Tenant/Lease Management**: Forms with React Hook Form; API routes for CRUD.
  3. **Invoicing/Reporting**: PDF generation (react-pdf); email via Resend or Nodemailer.
  4. **Maintenance Requests**: Uploads via Clerk or Multer.
  5. Inspect per feature: Unit tests (Jest); e2e with Cypress (e.g., form submission).
- **Output**: MVP without payments.

### Stage 6: Payment Integration and Testing
- **Goal**: Add/test M-Pesa flow.
- **Steps**:
  1. Set up sandbox as above.
  2. Create API routes for token gen, STK Push, callback.
  3. Frontend: "Pay Now" button → API call → Polling/query status.
  4. DB Updates: On callback success, mark payment paid.
  5. Test: Use Postman/portal simulator; simulate full flow.
  6. Add Stripe as fallback if needed.
  7. Inspect: Mock failures; audit for data exposure.
- **Output**: Simulated payments working.

### Stage 7: Security, Testing, and Optimization
- **Goal**: Harden and verify.
- **Steps**:
  1. Add validations (Zod), rate limiting (Upstash).
  2. Full tests: 80% coverage; pentest with tools like Burp Suite free.
  3. Performance: Optimize queries (Prisma accelerate); add caching.
  4. Accessibility: ARIA, keyboard nav.
  5. Inspect: Code review; fix all linter warnings.
- **Output**: Bug-free, secure app.

### Stage 8: Deployment and Hosting
- **Goal**: Go live (test domain first).
- **Steps**:
  1. Sign up Vercel (free tier).
  2. Connect GitHub repo; deploy with `vercel --prod`.
  3. Env vars: Add to Vercel dashboard (DB URL, Clerk keys, M-Pesa creds).
  4. Custom domain (optional, via Vercel).
  5. Monitoring: Add Vercel Analytics; Sentry for errors.
  6. HTTPS: Automatic on Vercel.
  7. Test: Deploy staging branch first; verify flows.
  8. Post-Deploy: Set up CI/CD (GitHub Actions for tests).
- **Output**: Hosted app at e.g., my-rent-app.vercel.app.




## M-Pesa Integration and Testing

M-Pesa integration uses Safaricom's Daraja API, specifically the "Lipa na M-Pesa Online" (STK Push): User logs in, clicks "Pay Now," and receives a prompt (STK push) on their phone to enter PIN and confirm payment. This is ideal for rent payments as it initiates from the app and completes on the user's M-Pesa app/SMS.

### Key Integration Steps
- **Prerequisites**: Register a Paybill or Till Number (for production). For testing, use the sandbox.
- **API Flow**:
  1. Generate an OAuth access token (using Consumer Key/Secret).
  2. On "Pay Now" click: Send STK Push request with details (amount, phone, Paybill, etc.)
  3. Handle callback: Safaricom sends confirmation to your webhook (e.g., update payment status in DB).
  4. Query status if needed (for timeouts).
- **Libraries**: Use `axios` or `fetch` for API calls; no official SDK needed, but community ones like `daraja-js` exist (install via npm if vetted).
- **Security Considerations**: 
  - Never store sensitive creds in code—use environment variables (e.g., `.env` with `next.config.js`).
  - Validate inputs (e.g., Zod) to prevent injection.
  - Use HTTPS for all endpoints.
  - Log transactions immutably but anonymize PII.
  - Comply with PCI DSS equivalents; handle callbacks securely (verify IP/signature).

### Testing the Payment Flow (Before Real Integration)
To avoid real transactions, use Safaricom's Daraja sandbox—it's free, simulates end-to-end flows without money movement, and mirrors production.

#### Setup Sandbox Testing
1. **Register Developer Account**:
   - Go to https://developer.safaricom.co.ke/.
   - Sign up or log in (free).
   
2. **Create Sandbox App**:
   - In "My Apps," click "Create New App."
   - Name it (e.g., "RentManagerTest").
   - Check all boxes (Lipa na M-Pesa Sandbox, M-Pesa Sandbox, etc.) for full access.
   - This generates:
     - **Consumer Key**: For auth.
     - **Consumer Secret**: For auth.
     - **Shortcode**: Simulated Paybill (e.g., 174379).
     - **Passkey**: For STK Push password generation.

3. **Generate Access Token**:
   - Endpoint: `https://sandbox.safaricom.co.ke/oauth/v1/generate?grant_type=client_credentials`
   - Method: GET (Basic Auth with Key:Secret base64-encoded).
   - Use Postman or code to test: Response gives `access_token` (expires in 1 hour).

4. **Simulate STK Push (Pay Now Flow)**:
   - Endpoint: `https://sandbox.safaricom.co.ke/mpesa/stkpush/v1/processrequest`
   - Method: POST.
   - Headers: `Authorization: Bearer {access_token}`
   - Body (JSON example):
     ```
     {
       "BusinessShortCode": "your_shortcode",
       "Password": "base64(Shortcode + Passkey + Timestamp)",
       "Timestamp": "YYYYMMDDHHmmss",
       "TransactionType": "CustomerPayBillOnline",
       "Amount": 1,  // Test with small amount
       "PartyA": "2547xxxxxxxx",  // Test phone (your own or simulated)
       "PartyB": "your_shortcode",
       "PhoneNumber": "2547xxxxxxxx",
       "CallBackURL": "https://your-app.com/api/mpesa-callback",  // Your webhook
       "AccountReference": "RentInvoice123",
       "TransactionDesc": "Rent Payment"
     }
     ```
   - Response: `CheckoutRequestID` for querying.
   - On success, you'll get a simulated STK prompt on the portal's simulator (or phone if registered for sandbox testing).

5. **Test Tools and Best Practices**:
   - **Portal Simulator**: In Daraja portal > APIs > M-Pesa Express > Simulate. Select app, enter phone/amount, and trigger STK. Use your own Kenyan phone for real prompts (no charge in sandbox).
   - **Postman Collection**: Import Safaricom's public Postman collection (from results like ) for pre-built requests. Test token gen, STK Push, and query.
   - **Webhook Simulation**: Use ngrok to expose local server for callbacks. Endpoint should handle POST from Safaricom (parse body for success/failure, update DB).
   - **Query Status**: If prompt times out, use `https://sandbox.safaricom.co.ke/mpesa/stkpushquery/v1/query` with CheckoutRequestID.
   - **Limitations**: Sandbox doesn't send real SMS/prompts to unregistered phones; use simulator. Max test amount ~KES 999. No real funds moved.
   - **Edge Cases**: Test failures (wrong PIN, insufficient funds via simulator), timeouts, duplicates.
   - **Iteration**: Log all requests/responses. Use sandbox until 100% confident, then apply for production (submit app for review, provide Paybill).

#### Implementing in Next.js
- **API Route**: Create `/app/api/pay-rent/route.ts` (App Router).
  - Protect with RBAC (e.g., Clerk middleware: only authenticated tenants).
  - On POST: Get invoice details from DB, generate token, send STK Push.
- **Frontend**: Button in tenant dashboard triggers fetch to API route.
- **Callback Route**: `/app/api/mpesa-callback/route.ts` (public, but verify signature).
- **Testing in Code**: Use Jest to mock API calls; integrate sandbox creds in `.env.test`.

Once tested, switch to production endpoints (e.g., `https://api.safaricom.co.ke/...`) after approval.

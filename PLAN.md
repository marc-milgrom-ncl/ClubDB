# ClubDB: Local Sports Club Management System

## Executive Summary

Build a database-backed web application for managing a local sports club. The system supports membership with personal details and fees, training session signup and attendance, tournament scheduling and payment, and allowances (seasonal prepayment, hardship discounts). Browser-based interface with tiered role-based access control (Member, Secretary, Treasurer, President, Head of Training, Coach). Backend: Ruby on Rails + PostgreSQL. Frontend: React + TypeScript. Auth: Auth0 with RBAC. Payments: Manual TSB Faster Payments (Phase 1) + Square (fallback—card payments).

---

## Assumptions

- **Hosting**: Self-hosted Docker container deployment (PostgreSQL, Rails, React)
- **Payment Processing (Phase 1)**: Manual TSB Faster Payments workflow (treasurer initiates via TSB web portal, no Plaid Transfer API automation)
- **Interface**: Web-only (no mobile app)
- **Taxation**: No VAT calculation or tracking required
- **Insurance**: Provided through UKU (umbrella organization); membership roster imported from CSV
- **Multi-Tenancy**: Designed for single club per deployment; future phases can support multiple clubs with `club_id` foreign keys
- **Future Features**: Invoice processing, Plaid automation, and mobile app deferred to post-MVP phases
- **Role Assignment**: Members can have multiple roles (e.g., both "Coach" and "Secretary"); roles are managed via a normalized roles table

---

## Core Architecture

### Tech Stack

```
Backend:        Ruby on Rails 7+, PostgreSQL 14+
Frontend:       React 18, TypeScript, React Router, TanStack Query
Authentication: Auth0 with role-based access control (RBAC)
Payments:       Plaid API (Faster Payments), Square API (card fallback)
Email:          Gmail SMTP via Rails ActionMailer
Hosting:        TBD
```

### Why React?

- **Admin dashboards** (treasurer financial reports, member management, discount approvals) require real-time updates and complex state
- **Member self-service** (session signup, payment history, allowance tracking) needs smooth interactions and multi-screen workflows
- **Payment integrations** (Square, Plaid bank auth) have robust React libraries (`@square/web-payments-sdk`, `react-plaid-link`)
- **Decoupled architecture** allows Rails to focus on business logic while React handles UX

---

## Data Model

### Core Entities

#### 1. Clubs
- `id`, `name` (club name)
- `currency` (e.g., "GBP", "EUR", "USD")
- `description` (optional)
- `created_at`, `updated_at`

#### 2. Members
- `id`, `club_id` (foreign key to Clubs), `uku_id` (foreign key to UKU Roster, nullable)
- `auth0_id`, `email`, `name`, `phone`
- `join_date`, `status` (active/inactive/suspended)
- `created_at`, `updated_at`

#### 3. Club Officers
- `id`, `club_id` (foreign key to Clubs)
- `member_id` (foreign key to Members)
- `position` (e.g., "President", "Secretary", "Treasurer")
- `started_at`, `ended_at` (nullable, for historical tracking)
- `created_at`, `updated_at`

#### 4. UKU Roster
- `id`, `uku_id` (external UKU identifier, unique)
- `name` (member name from UKU)
- `member_status` (e.g., "active", "inactive", "suspended")
- `member_type` (e.g., "individual", "club_representative")
- `expiry_date` (UKU membership expiry)
- `imported_at`, `updated_at`

#### 5. Membership Tiers
- `id`, `club_id` (foreign key to Clubs)
- `name` (e.g., "Standard", "Premium")
- `base_fee` (annual fee in club currency)
- `description`

#### 6. Session Type
- `id`, `club_id` (foreign key to Clubs)
- `name`, `description`
- `start_time`, `end_time`, `location`
- `capacity`, `fee` (per session, in club currency)
- `created_by_admin_id` (secretary)

#### 7. Sessions
- `id`, `session_type_id` (foreign key to Session Type)
- `date`

#### 8. Session Signups
- `id`, `member_id`, `session_id`
- `signed_up_at`, `attended` (boolean/null if not yet occurred)
- `payment_status` (pending/confirmed/arrears)
- `payment_id` (nullable, links to Payment record)

#### 9. Tournaments
- `id`, `club_id` (foreign key to Clubs)
- `name`, `description`
- `date`, `location`, `max_participants`
- `entry_fee` (in club currency), `status` (planning/open/closed/completed)
- `created_by_admin_id`

#### 10. Tournament Signups
- `id`, `member_id`, `tournament_id`
- `signed_up_at`, `fee_paid` (boolean)
- `payment_id`, `reimbursement_status` (none/requested/approved/paid)

#### 11. Payments
- `id`, `club_id` (foreign key to Clubs), `member_id`, `amount` (club currency)
- `type` (membership_fee/session_fee/tournament_fee)
- `reference_id` (payment_type:payment_id, e.g., "session:123")
- `payment_processor` (plaid/square)
- `processor_transaction_id` (TSB ref or Square payment ID)
- `status` (pending/confirmed/failed/refunded)
- `created_at`, `confirmed_at`

#### 12. Bank Transactions
- `id`, `club_id` (foreign key to Clubs), `member_id` (nullable if inbound club payment)
- `transaction_type` (inbound/outbound)
- `amount` (club currency)
- `tbs_reference` (e.g., "MEM001-JAN-2026")
- `plaid_transaction_id`
- `description` (e.g., "Session signup fee")
- `status` (pending/confirmed)
- `confirmed_at`

#### 13. Seasonal Allowances
- `id`, `club_id` (foreign key to Clubs), `member_id`
- `season` (e.g., "2025-09-30" = fiscal year)
- `allowance_amount` (club currency, e.g., 300.00 for 3 sessions)
- `used_amount` (club currency, cumulative)
- `expires_at` (Sept 30 of fiscal year)

#### 14. Discounts
- `id`, `club_id` (foreign key to Clubs), `member_id`, `type` (hardship/bulk_prepay/other)
- `percentage` (0–100)
- `applies_to` (membership/all_sessions/specific_session)
- `reason` (text, nullable)
- `approved_by_admin_id` (links to admin who approved)
- `approved_at`, `expires_at`
- `status` (pending/approved/rejected/revoked)

#### 15. Audit Logs
- `id`, `club_id` (foreign key to Clubs), `admin_id`, `action` (created/updated/deleted)
- `resource_type`, `resource_id`
- `changes` (JSON: old/new values)
- `created_at`

#### 16. Roles
- `id`, `name` (e.g., "Member", "Secretary", "Treasurer", "President", "Head of Training", "Coach")
- `description` (optional)
- `created_at`, `updated_at`

#### 17. MemberRoles
- `id`, `member_id`, `role_id`
- `assigned_at` (timestamp)
- `created_at`, `updated_at`

---

## Role-Based Access Control (RBAC)

### Member
- View own profile, membership status, balance
- View own session signups, attendance history
- View own tournament signups, payment history
- Sign up for sessions (allowed in arrears)
- Sign up for tournaments (if fee pending, marked as such)
- View personal seasonal allowance balance
- Request hardship discount

### Coach
- All member capabilities
- View/edit/create training sessions (assigned to them)
- Mark attendance for sessions they coach
- View session rosters (for their sessions)

### Head of Training
- All coach capabilities
- View all training sessions across the club
- Create/edit/delete training session types
- Create/edit/delete training session instances
- Assign coaches to sessions
- Create/edit/delete tournaments
- View/manage tournament rosters
- View training attendance summary and reports

### Secretary
- All member capabilities
- View all members (list, search, filter by status)
- Create/edit/delete session types (alongside Head of Training)
- Manage session signups (can mark attendance, override signups)
- Send bulk communications to members
- Member onboarding and administrative updates

### Treasurer
- All member capabilities
- Financial dashboard: revenue, expenses, member balances
- View all payments (confirmed, pending, arrears)
- Reconcile bank transactions (confirm TSB/Plaid entries)
- Approve/reject hardship discount requests
- Generate financial reports (by member, by session, by season)
- View/manage seasonal allowance allocations
- Process refunds or adjustments

### President
- All capabilities (full audit)
- View audit logs
- Suspend/delete members
- Manage admin roles and permissions (assign/revoke roles)
- System configuration and settings

---

## Key Workflows

### 1. Member Signup & Onboarding
1. User authenticates via Auth0
2. System creates Member record, assigns default role
3. Optional: Secretary/Treasurer adds member to systems, sets membership tier
4. Member views dashboard: upcoming sessions, tournaments, balance

### 2. Training Session Signup (with Arrears)
1. Member views available sessions
2. Clicks "Sign Up" → creates SessionSignup (status: pending)
3. Payment triggered:
   - **Primary**: Prompt Plaid bank auth → auto-create faster payment instruction
   - **Fallback**: Offer Square card payment
4. Payment status tracked: pending → confirmed
5. Member can sign up for future sessions before previous payment clears (arrears allowed)
6. Secretary marks attendance post-session

### 3. Faster Payment Lifecycle
1. Member initiates signup, system generates unique reference code: `MEM{id}-{SESSION_CODE}-{DATE}`
   - Example: `MEM001-TRN-JAN-2026`
2. Plaid Transfer API (or manual instruction):
   - Initiate faster payment from member's bank to club's TSB account
   - Include reference code in payment description
3. TSB/Plaid webhook confirms transaction: `status: confirmed`
4. SessionSignup → `payment_status: confirmed`
5. If payment not confirmed after N days: Secretary follows up or mark arrears

### 4. Seasonal Allowance (Fiscal Year: Oct 1 – Sept 30)
1. Treasurer allocates bulk allowance to member: £300 = 5 sessions × £60
2. Seasonal Allowance created: `season: 2025-09-30`, `allowance_amount: 300.00`, `expires_at: 2025-09-30`
3. Member signs up for session:
   - Cost deducted from allowance first
   - If allowance insufficient: either charge remaining balance or block signup
4. Sept 30 reset: Allowance expires, new allocation for next fiscal year
5. Treasurer views usage: member used £180.00 of £300.00 allowance

### 5. Hardship Discount Workflow
1. Member requests discount: "Financial hardship due to injury"
2. Treasurer receives notification, reviews request
3. Treasurer approves: creates Discount (`percentage: 25`, `approved_at: now`, `status: approved`)
4. Future payments: apply discount at checkout
5. Discount expires after season or treasurer manually revokes

### 6. Tournament with Entry Fee
1. Secretary creates tournament: date, entry_fee (£25.00)
2. Member signs up → TournamentSignup created (`fee_paid: false`)
3. Payment collected via Plaid/Square
4. After tournament, if expenses exceed entry fees: treasurer creates reimbursement entry
5. Treasurer marks `reimbursement_status: approved` → member receives refund or credit

### 7. Treasurer Financial Reconciliation
1. Treasurer views "Payments" dashboard: filters (status, date range, type)
2. Sees pending faster payments (awaiting TSB confirmation)
3. Confirms pending payments once bank transaction matches reference code
4. Views arrears: members with unpaid session fees (by date)
5. Generates report: revenue by month/season, member balance summary

---

## Development Phases (Dependency-Ordered)

### Phase 1: Foundation (Weeks 1–2)
**Goal**: Auth, schema, React scaffold

- [ ] Rails project scaffold with PostgreSQL
- [ ] Auth0 integration (login, logout, role sync)
- [ ] User model: `auth0_id`, `role`, admin RBAC
- [ ] React app scaffold: TypeScript, React Router, TanStack Query
- [ ] Admin dashboard skeleton (sidebar, role-based nav)
- [ ] Member profile page (read-only)
- [ ] Database migrations: users, membership_tiers, audit_logs

**Key Files**:
- `app/models/user.rb` (auth0_id, role)
- `app/models/audit_log.rb`
- `app/services/auth0_service.rb` (sync roles)
- `frontend/src/pages/Dashboard.tsx`
- `frontend/src/services/auth.ts`

### Phase 2: Core Membership (Weeks 3–4)
**Goal**: Members, fees, payment integration (Plaid)

- [ ] Member CRUD: name, email, phone, tier
- [ ] Plaid SDK integration: `plaid-node` for backend, `react-plaid-link` for frontend
- [ ] Payment model: type, status, processor
- [ ] Bank Transaction model: reference codes, TSB tracking
- [ ] Member can link bank account via Plaid (store access token securely)
- [ ] Create/confirm faster payment: generate reference code, initiate via Plaid Transfer API (or document manual TSB flow)
- [ ] Member dashboard: view balance, payment history
- [ ] Treasurer dashboard: view all members, filter arrears

**Key Files**:
- `app/models/member.rb`
- `app/models/payment.rb`
- `app/models/bank_transaction.rb`
- `app/services/plaid_service.rb` (link account, initiate transfers)
- `app/controllers/api/payments_controller.rb`
- `frontend/src/pages/MemberDashboard.tsx`
- `frontend/src/pages/TreasurerDashboard.tsx`

### Phase 3: Training Sessions & Attendance (Weeks 5–6)
**Goal**: Session Type CRUD, session instances, signup, attendance, seasonal allowance

- [ ] Session Type model: fee, capacity, location, start_time, end_time
- [ ] Session model: date, session_type_id
- [ ] Session Signup model: payment_status (pending/confirmed/arrears)
- [ ] Seasonal Allowance model: fiscal year (Sept 30), allowance_amount, used_amount
- [ ] Session signup flow: trigger payment (Plaid or Square fallback)
- [ ] Secretary: create session types, create session instances, mark attendance
- [ ] Member: view upcoming sessions, sign up (arrears allowed)
- [ ] Allowance deduction logic: apply to signup cost first
- [ ] Treasurer: view session rosters, attendance summary

**Key Files**:
- `app/models/session_type.rb`
- `app/models/session.rb`
- `app/models/session_signup.rb`
- `app/models/seasonal_allowance.rb`
- `app/services/payment_calculator.rb` (apply allowance, discount)
- `app/controllers/api/training_sessions_controller.rb`
- `frontend/src/pages/SessionSignup.tsx`
- `frontend/src/pages/SessionRoster.tsx`

### Phase 4: Tournaments (Weeks 7–8)
**Goal**: Tournament creation, signup, entry fees, reimbursement

- [ ] Tournament model: date, entry_fee, max_participants
- [ ] Tournament Signup model: fee_paid, reimbursement_status
- [ ] Secretary: create tournaments, manage roster
- [ ] Member: sign up, pay entry fee via Plaid/Square
- [ ] Treasurer: track entry fees, manage reimbursements
- [ ] Reimbursement workflow: request → approval → payment

**Key Files**:
- `app/models/tournament.rb`
- `app/models/tournament_signup.rb`
- `app/controllers/api/tournaments_controller.rb`
- `frontend/src/pages/TournamentSignup.tsx`

### Phase 5: Advanced Features (Weeks 9–10)
**Goal**: Discounts, allowances, Square fallback, financial reports

- [ ] Discount model: hardship, bulk-prepay (applied to sessions/tournaments)
- [ ] Member: request hardship discount
- [ ] Treasurer: approve/reject discounts, set expiry
- [ ] Square Card API integration: fallback if Plaid unavailable
- [ ] Payment processor routing: prefer Plaid, fallback to Square
- [ ] Financial reporting: revenue, arrears, seasonal allowance usage
- [ ] Email notifications (ActionMailer + Gmail SMTP):
   - Session reminders (3 days before)
   - Payment confirmations
   - Discount approvals
   - Treasurer alerts (arrears threshold)

**Key Files**:
- `app/models/discount.rb`
- `app/services/square_service.rb`
- `app/services/email_service.rb`
- `app/mailers/notification_mailer.rb`
- `frontend/src/pages/DiscountRequest.tsx`
- `frontend/src/pages/TreasurerReports.tsx`

### Phase 6: Polish & Deployment (Weeks 11+)
**Goal**: Testing, security audit, production deployment

- [ ] RSpec model/service tests (80%+ coverage)
- [ ] Jest/Vitest frontend tests (critical paths)
- [ ] Security audit: PCI-DSS for payments, data validation, SQL injection, CSRF
- [ ] API rate limiting (rack-attack gem)
- [ ] Database backups, monitoring
- [ ] Deployment: Heroku/AWS/DigitalOcean setup
- [ ] Email config (Gmail SMTP, SendGrid for scale)
- [ ] Logging and error tracking (Sentry)

**Key Files**:
- `Gemfile`: `stripe`, `plaid`, `square`, `devise`, `pundit`, `rails_admin`, `rspec-rails`, `rack-attack`
- `config/environments/production.rb` (email, secrets)
- `Procfile` / GitHub Actions CI/CD

---

## Integration Specifics

### Plaid Integration (Primary Payment Processor)

**Member Flow**:
1. Frontend: `react-plaid-link` → member links TSB bank account
2. Backend: `PlaidService.link_token_create` → returns link token
3. Frontend: Opens Plaid Link modal → user authenticates with TSB
4. Callback: `public_token` returned to frontend
5. Backend: `PlaidService.exchange_public_token` → `access_token` stored (encrypted) in DB

**Payment Initiation** (Phase 2–3):
- Backend: `PlaidService.create_transfer` → initiates Faster Payment
- Include reference code: `MEM{id}-{SESSION/TOURNAMENT}-{DATE}`
- Payment status: pending
- Webhook (or poll): TSB confirms → Payment status: confirmed

**Considerations**:
- Store access tokens encrypted (`attr_encrypted` gem)
- Handle token refresh/rotation
- Plaid Transfer API availability in UK (check current API docs)
- Fallback: If Transfer API unavailable, document manual TSB web portal flow for treasurer

### Square Fallback (Secondary for Cards)

**Payment Flow**:
1. Frontend: Offer "Pay by Card" option if member prefers or Plaid unavailable
2. Use `@square/web-payments-sdk` (Web Payments Form)
3. Backend: `SquareService.create_payment` → charge card via Square API
4. Store payment ID, link to Payment record
5. Webhook: Square confirms → Payment status: confirmed

**Considerations**:
- Square fees: ~1.75% + fixed for UK cards
- PCI compliance: Use Square's tokenization to avoid storing raw card data
- Member profile: Support saved cards for future subscriptions (optional Phase 5)

### Auth0 Integration

**Setup**:
1. Create Auth0 tenant
2. Create Rails/React applications in Auth0 dashboard
3. Configure callback URLs: `http://localhost:3000/auth/callback` (dev), production URL
4. Role management: Custom claims or Auth0 Roles

**Rails**:
- Gem: `auth0-rails`
- Middleware: intercept login, sync Auth0 profile → User record
- Create/update User with `auth0_id`, fetch roles from Auth0 custom claims

**React**:
- Library: `@auth0/auth0-react`
- Login button, logout, access token in requests
- Conditional rendering based on user roles

**Role Sync**:
```
Auth0 custom claims: {
  "https://clubdb/roles": ["member", "secretary"]
}
```

### Email via Gmail

**Rails Setup**:
```ruby
# config/environments/production.rb
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address: 'smtp.gmail.com',
  port: 587,
  user_name: ENV['GMAIL_USER'],
  password: ENV['GMAIL_PASSWORD'],
  authentication: 'plain',
  enable_starttls_auto: true
}
```

**Templates**:
- Session signup confirmation
- Payment receipt (Faster Payment/Card)
- Discount approval notification
- Arrears reminder (monthly)
- Treasurer alerts (new signups, failed payments)

---

## Future Enhancements

### Phase 5b: Plaid Outbound Payments (Future)
- [ ] Treasurer can initiate payouts to trainers/venue via Plaid Transfer API
- [ ] Track expenses: invoice model, match to expense claims
- [ ] Payable reconciliation

### Phase 6+: Invoice-to-Payables Automation (Future)
- [ ] Upload PDF invoices (from trainers, venues)
- [ ] Parse invoice details (OCR or manual entry)
- [ ] Create payable entry, track approval workflow
- [ ] Auto-match to expenses, process payment

### Additional Features (Post-MVP)
- [ ] Member directory (private, searchable by treasurer)
- [ ] Recurring session templates (e.g., "Monday 7pm Training")
- [ ] Waitlist management for full sessions
- [ ] Member communications: bulletin board, event announcements
- [ ] Mobile app (iOS/Android via React Native or PWA)
- [ ] Multi-currency support (for international members)

---

## Project Structure

```
ClubDB/
├── backend/
│   ├── app/
│   │   ├── models/
│   │   │   ├── user.rb
│   │   │   ├── member.rb
│   │   │   ├── training_session.rb
│   │   │   ├── session_signup.rb
│   │   │   ├── tournament.rb
│   │   │   ├── tournament_signup.rb
│   │   │   ├── payment.rb
│   │   │   ├── bank_transaction.rb
│   │   │   ├── seasonal_allowance.rb
│   │   │   ├── discount.rb
│   │   │   ├── audit_log.rb
│   │   │   └── role.rb
│   │   ├── controllers/
│   │   │   ├── api/
│   │   │   │   ├── members_controller.rb
│   │   │   │   ├── training_sessions_controller.rb
│   │   │   │   ├── tournaments_controller.rb
│   │   │   │   ├── payments_controller.rb
│   │   │   │   └── discounts_controller.rb
│   │   │   └── auth_controller.rb
│   │   ├── services/
│   │   │   ├── auth0_service.rb
│   │   │   ├── plaid_service.rb
│   │   │   ├── square_service.rb
│   │   │   ├── payment_calculator.rb
│   │   │   └── email_service.rb
│   │   ├── mailers/
│   │   │   └── notification_mailer.rb
│   │   └── jobs/
│   │       ├── confirm_pending_payments_job.rb
│   │       └── send_session_reminder_job.rb
│   ├── config/
│   │   ├── routes.rb
│   │   ├── database.yml
│   │   └── environments/
│   │       ├── development.rb
│   │       └── production.rb
│   ├── db/
│   │   ├── migrate/
│   │   ├── seeds.rb
│   │   └── schema.rb
│   ├── Gemfile
│   ├── Gemfile.lock
│   └── spec/
│       ├── models/
│       ├── controllers/
│       ├── services/
│       └── spec_helper.rb
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── MemberDashboard.tsx
│   │   │   ├── TreasurerDashboard.tsx
│   │   │   ├── AdminDashboard.tsx
│   │   │   ├── SessionList.tsx
│   │   │   ├── SessionSignup.tsx
│   │   │   ├── TournamentList.tsx
│   │   │   ├── TournamentSignup.tsx
│   │   │   ├── DiscountRequest.tsx
│   │   │   └── FinancialReports.tsx
│   │   ├── components/
│   │   │   ├── Navbar.tsx
│   │   │   ├── RoleBasedNav.tsx
│   │   │   ├── PaymentForm.tsx
│   │   │   ├── PlaidLink.tsx
│   │   │   ├── SquareCardPayment.tsx
│   │   │   └── ConfirmModal.tsx
│   │   ├── services/
│   │   │   ├── api.ts (fetch client)
│   │   │   ├── auth.ts (Auth0)
│   │   │   └── plaid.ts (Plaid integration)
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── usePayment.ts
│   │   │   └── useQuery.ts (TanStack Query)
│   │   ├── App.tsx
│   │   └── index.tsx
│   ├── public/
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── jest.config.js
│
└── docs/
    ├── ARCHITECTURE.md
    ├── API_SPEC.md
    ├── DEVELOPMENT.md
    ├── DEPLOYMENT.md
    └── PAYMENT_FLOWS.md
```

---

## Critical Implementation Decisions

1. **Payment Processor Selection**: Plaid Transfer API vs. manual TSB flow
   - Confirm Plaid Transfer availability for UK (TSB)
   - If unavailable, document manual process for treasurer to use TSB web portal
   - Square as fallback for card payments

2. **Arrears Handling**: Sessions allowed to signup even if previous payment pending
   - Strategy: Trust members initially, with arrears tracking and follow-up
   - Alternative: Strict payment-before-signup (less flexible)

3. **Discount Stacking**: Can hardship discount + seasonal allowance apply together?
   - Recommend: Apply seasonal allowance first (pre-payment), then hardship discount to remainder
   - Or: Hardship discount disables seasonal allowance usage (mutually exclusive)

4. **Seasonal Allowance Expiry**: Hard cutoff at Sept 30, or rollover unused credits?
   - Recommend: Hard cutoff (fiscal year clarity), with optional treasurer discretion to carry over

5. **Audit Trail Depth**: Required for all member actions or admin actions only?
   - Recommend: Admin actions (role changes, approvals, deletions) + payment changes; not every signup

6. **Email Verification**: Should members verify email on signup or auto-confirm via Auth0?
   - Recommend: Auth0 handles verification; no additional step needed

7. **Multi-Tenancy**: Support multiple clubs in one app, or single-tenant?
   - Current plan: Single-tenant (one club per deployment)
   - Future: Design models for multi-tenancy if needed (add `club_id` foreign keys)

---

## Testing Strategy

### Backend (RSpec)

```ruby
# spec/models/payment_spec.rb
describe Payment do
  describe '#confirm!' do
    it 'updates status to confirmed' do
      payment = Payment.create!(status: 'pending')
      payment.confirm!
      expect(payment.reload.status).to eq 'confirmed'
    end
  end
end

# spec/services/payment_calculator_spec.rb
describe PaymentCalculator do
  describe '#calculate_session_fee' do
    it 'applies seasonal allowance first' do
      member = create(:member, seasonal_allowance_balance: 3000) # £30
      fee = 6000 # £60
      result = PaymentCalculator.calculate_session_fee(member, fee)
      expect(result[:allowance_deduction]).to eq 3000
      expect(result[:remaining_due]).to eq 3000
    end
  end
end
```

### Frontend (Jest/Vitest)

```typescript
// src/pages/SessionSignup.test.tsx
describe('SessionSignup', () => {
  it('displays session details and sign up button', () => {
    render(<SessionSignup sessionId={1} />);
    expect(screen.getByText(/Sign Up/i)).toBeInTheDocument();
  });

  it('initiates Plaid flow on sign up click', async () => {
    render(<SessionSignup sessionId={1} />);
    fireEvent.click(screen.getByText(/Sign Up/i));
    // Assert Plaid link is opened
  });
});
```

### Integration Tests

- Member signup → session signup → payment initiation → Plaid flow (mocked)
- Treasurer approves discount → discount applied to future payment
- Seasonal allowance reset on fiscal year boundary

---

## Deployment Checklist

- [ ] Environment variables: Auth0 credentials, Plaid API keys, Square API keys, Gmail SMTP, database URL
- [ ] Database backups: automated daily snapshots
- [ ] Monitoring: error tracking (Sentry), uptime monitoring, performance monitoring (New Relic)
- [ ] SSL/TLS: HTTPS only, secure cookies
- [ ] Rate limiting: API endpoints (prevent abuse)
- [ ] Logging: centralized logs, audit trail for admin actions
- [ ] Data retention policy: how long to keep archived members, payment history
- [ ] Disaster recovery: failover database, backup restore process
- [ ] Compliance: GDPR (if EU members), data privacy policy, terms of service

---

## Unanswered Questions / Future Refinements

1. **Hosting**: Heroku (easiest), AWS (scalable), DigitalOcean (cost-effective)? Suggest Heroku for MVP.
2. **Outbound Payments**: Confirm Plaid Transfer API viability for UK; if not, keep manual TSB flow as Phase 1.
3. **Invoice Processing**: Auto-parsing PDFs (Phase 6+) requires OCR library (e.g., `tesseract-ruby`) + manual confirmation.
4. **Multi-Tenancy**: Plan for future support (add `club_id` to all models)?
5. **Mobile App**: Web-only for MVP, or React Native later?
6. **VAT**: Does club charge VAT on fees? Include in calculation?
7. **Insurance/Liability**: Any integration with insurance provider (out-of-scope, but note if needed)?

# Faucet - CLAUDE.md

## Project Overview

Steem Faucet is a user registration and account creation platform for the Steem blockchain. It provides:

- **Free Account Signup**: Multi-step registration (email verification → phone verification → account creation)
- **Paid Alternatives**: Integration with BlockTrades, AnonSteem, SteemConnect
- **Account Creation**: Creates Steem blockchain accounts via Conveyor service
- **Admin Dashboard**: React/TypeScript admin interface for managing signups
- **Fraud Prevention**: GeoIP validation, bad domain filtering, reCAPTCHA, fingerprinting

## Tech Stack

**Backend**:
- Node.js (v8.1.4+) with Express.js
- Sequelize ORM with MySQL
- Bunyan structured logging

**Frontend (Signup)**:
- React 15.x with Redux + Redux-Saga
- Ant Design 2.x UI components
- Webpack 3.x + Babel 6.x

**Frontend (Admin)**:
- React 16.x with TypeScript
- Ant Design 3.x
- react-scripts-ts (CRA with TS)

**External Services**:
- Steem blockchain (@steemit/steem-js)
- Twilio (SMS)
- SendGrid (email)
- Google reCAPTCHA
- MaxMind GeoIP2

## Directory Structure

```
faucet/
├── admin/              # TypeScript React admin panel
│   ├── src/
│   │   ├── components/ # Admin React components
│   │   └── helpers/    # Admin utilities
│   └── package.json
├── bin/
│   └── www             # Express server entry point
├── db/
│   ├── config/         # Sequelize configs
│   ├── models/         # users.js, actions.js
│   └── migrations/     # 6 schema migrations
├── helpers/            # Backend utilities
│   ├── services.js     # External service wrappers
│   ├── mail.js         # SendGrid integration
│   ├── twilio.js       # Twilio SMS
│   ├── validator.js    # Input validation
│   └── maxmind.js      # GeoIP lookups
├── routes/
│   ├── api.js          # API route config
│   ├── apiHandlers.js  # Main API handlers
│   └── adminHandlers.js
├── src/                # Frontend React app
│   ├── components/     # Signup flow components
│   ├── containers/     # Redux containers
│   ├── reducers/       # Redux state
│   ├── locales/        # i18n (EN, ZH, FR)
│   └── sagas.js        # Redux-Saga effects
├── webpack/            # Build configuration
├── views/
│   └── index.hbs       # Server template
├── app.js              # Express app setup
├── constants.js        # Signup checkpoints
└── bad-domains.js      # Blocked email domains (~2700)
```

## Development Commands

```bash
# Backend
yarn start              # Production server
yarn start-dev          # Dev server with nodemon + logging
yarn test               # Lint + Jest + security check
yarn lint               # ESLint
yarn lint-fix           # Auto-fix lint issues
yarn build              # Production webpack build
yarn build-dev          # Development webpack build

# Database (Sequelize CLI)
yarn exec -- sequelize db:migrate --url 'mysql://...'
yarn exec -- sequelize db:seed:all --url 'mysql://...'
yarn exec -- sequelize db:migrate:undo:all --url 'mysql://...'

# Admin Panel (from admin/ directory)
cd admin
REACT_APP_SERVER_ADDRESS="..." yarn start  # Dev server
yarn build                                  # Production build
yarn lint                                   # Prettier + tslint
```

## Key Files

**Entry Points**:
- `bin/www` - HTTP server entry (port 3001 or PORT env)
- `src/index.js` - Frontend React entry
- `admin/src/index.tsx` - Admin panel entry

**Configuration**:
- `package.json` - Backend dependencies
- `admin/package.json` - Admin dependencies
- `db/config/config.json` - Database configs per environment
- `webpack/makeConfig.js` - Webpack builder
- `app.json` - Heroku config with required env vars

**Core Logic**:
- `routes/apiHandlers.js` - Main API endpoint handlers
- `helpers/services.js` - External service abstractions
- `constants.js` - Signup checkpoint definitions

## Coding Conventions

**Backend**:
- ESLint with Airbnb config
- Prettier formatting (pre-commit hook via husky + lint-staged)
- Custom `ApiError` class for typed errors
- Service layer pattern for external calls
- `DEBUG_MODE` env var for testing without infrastructure

**Frontend**:
- Redux + redux-saga for state management
- Container/Component pattern (smart/dumb split)
- i18n via react-intl (EN, ZH, FR)
- 18+ signup checkpoints for step tracking

**Admin**:
- TypeScript with strict typing
- Ant Design component library
- LESS for styling

## CI/CD Notes

**Docker Build** (multi-stage):
1. Build stage: Install deps, run tests, webpack build, prune
2. Admin stage: Build TypeScript admin panel
3. Runtime: Port 3001

**Testing**:
- Jest for unit/integration tests
- Test files: `*.test.js`
- Mocks in `helpers/__mocks__/` and `db/models/__mocks__/`

**Deployment**:
- Heroku compatible (jawsdb MySQL addon)
- Environment variables for all secrets
- `DATABASE_EXPIRY` controls record retention (default 60 days)

## API Endpoints

```
POST /api/request_email   - Request email verification
POST /api/confirm_email   - Confirm email code
POST /api/request_phone   - Request SMS verification
POST /api/confirm_phone   - Confirm phone code
POST /api/create_account  - Create Steem account
GET  /.well-known/healthcheck.json - Health check
```

## Database Models

**users**: email, phone, fingerprint, ip, status, username, creation tracking
**actions**: Audit trail of user actions

## Environment Variables

Key variables (see `app.json` for full list):
- `DATABASE_URL` - MySQL connection string
- `SENDGRID_API_KEY` - Email service
- `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` - SMS service
- `RECAPTCHA_SECRET` - Bot prevention
- `CONVEYOR_USERNAME`, `CONVEYOR_POSTING_WIF` - Steem account creation
- `DEBUG_MODE` - Enable testing without external services

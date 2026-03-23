# CLAUDE.md — Pawchart

## App Overview
**Pawchart** — "The Carfax for dogs." A complete, private health and history tracker for dogs.

### Core Concept
Every dog gets a unique private profile. The record follows the dog, not the owner. When a dog is rehomed, the new owner claims the profile via invite link OR microchip number.

### Target Users
- Dog owners (primary)
- Veterinarians
- Pet sitters

### Key Features
- Unlimited dogs per account
- Complete health history: vet visits, vaccinations, medications, weight, grooming, behavioral notes, documents
- Immutable records — once logged, entries cannot be deleted (builds trust like Carfax)
- Multi-user access with role-based permissions (owner, vet, sitter)
- Document uploads: vet reports, X-rays, vaccination certificates
- Ownership transfer: via invite link OR microchip number entry

### Brand
- **Name:** Pawchart
- **Tone:** Warm, friendly, trustworthy
- **Audience:** Dog owners who care deeply about their pet's wellbeing
- **Color direction:** Warm amber/golden primary, cream backgrounds, dark brown text — NOT cold blues or clinical whites

## Build Status
- [ ] Landing page (in progress — validation/waitlist phase)
- [ ] Dog profile page
- [ ] Dashboard (list of dogs)
- [ ] Add record flow
- [ ] Permissions/sharing

## Frontend Rules
(Inherited from global CLAUDE.md — all rules apply)
- Single `index.html`, all styles inline
- Tailwind CSS via CDN
- Serve via `node serve.mjs` on localhost:3000
- Screenshot via `node screenshot.mjs http://localhost:3000`

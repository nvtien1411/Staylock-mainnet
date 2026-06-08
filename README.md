# Title
StayLock — Decentralized, Escrow-Protected Vacation Lodging & Booking Platform on Stellar Soroban

# Description
### The Problem in Traditional Lodging Marketplaces
Modern vacation rental platforms (e.g., Airbnb, Booking.com) operate on centralized trust models. This structure introduces several inefficiencies:
1. **High Intermediary Fees**: Both guests and hosts pay substantial service and transaction fees (up to 15%–20% combined) to cover payment processors and platform overhead.
2. **Payout Delays**: Hosts must wait days or even weeks after a guest checks out to receive their earnings due to centralized clearing processes.
3. **Double Bookings & Fraudulent Listings**: Guests risk arriving at non-existent properties or having bookings cancelled last minute with complex refund processes.
4. **Centralized Arbitration**: Dispute resolutions are handled opaque-ly by centralized platform support staff with little transparent recourse.

### The StayLock Solution
StayLock is a peer-to-peer vacation rental application powered by **Stellar Soroban Smart Contracts**. It replaces the centralized intermediary with an automated, on-chain escrow agent. 

By locking guest lodging deposits in a secure smart contract and automating payout release conditions based on cryptographic checks, StayLock delivers:
- **Instant Payouts**: Funds are released immediately to the host's wallet upon checkout validation, bypassing payment delays.
- **Protected Escrows**: Guest funds are never held by a third-party corporation. They remain locked inside the Soroban contract until check-in or cancellation.
- **Identity-First Design**: Users do not create traditional accounts or passwords. Your Stellar address (managed via the Freighter Wallet) acts as your login credentials, host profile, and financial portal.
- **Negligible Transaction Fees**: Bypassing traditional financial networks allows bookings to be completed with tiny gas fees on the Stellar ledger.

# Features
StayLock provides a complete frontend interface tailored for both guests and hosts, integrating directly with the Stellar blockchain and a Supabase backend:

### 1. Guest Marketplace & Booking Flow
- **Aesthetic Stays Directory**: A premium, responsive interface featuring lodging listings around the globe (e.g., Amalfi Glass Villa, Kyoto Garden Loft, Lisbon Alfama Townhouse).
- **Freighter Wallet Integration**: Connect and request wallet access dynamically without leaving the page.
- **Secure On-Chain Reservations**: Guests lock the exact booking amount directly into the smart contract. Transactions are built, simulated, and prepared using `@stellar/stellar-sdk` and signed using Freighter API.
- **Dynamic Booking ID Tracking**: Each booking is assigned a unique on-chain `u64` booking ID. Guests can lookup their reservation status directly on-chain.
- **On-Chain Verification Timelines**:
  - **Check-in Confirmation**: Guests trigger the on-chain `checkin` method upon arrival to confirm they have entered the property.
  - **Stay Completion (Checkout)**: Guests trigger the `checkout` method to complete their stay, instantly releasing the escrowed funds to the host.
  - **Escrow Cancellation**: Guests can cancel their reservation using `cancel_booking` before checking in to withdraw their locked XLM.

### 2. Host Portal & Property Management
- **Host Onboarding**: Property owners request access through a simulated verification review. Once approved, their wallet address is whitelisted.
- **On-Chain Property Registration**:
  - **Add Host**: Registers the host address on the blockchain (`add_host`).
  - **Create Room**: Links new rooms to the host on-chain (`create_room`).
- **Dynamic Listing Creator**: Hosts can customize property names, locations, nightly prices, descriptions, and required escrow deposit amounts (in XLM).
- **Automatic Styling Generator**: Created listings dynamically receive aesthetic, harmonious background gradients to match the platform UI.
- **Real-Time Occupancy Dashboard**: Monitor room statuses (`Available`, `Reserved`, `Completed`) updated in real-time.
- **Incoming Reservations Queue**: View bookings matching owned property IDs, allowing hosts to track which guest is checking in.

### 3. Under-the-Hood Technical Capabilities
- **Realtime Database Synchronization**: Integrates Supabase to broadcast database changes (such as listing creation or status updates) to all connected clients in real-time.
- **Robust Local Offline Fallbacks**: If Supabase or RPC endpoints encounter errors, the app falls back to LocalStorage and mock configurations to maintain a functional UI.
- **Detailed Transaction Simulating**: Transactions are simulated prior to sending to Freighter to ensure correctness, compute fees, and prevent gas waste.

# Contract
StayLock's escrow logic and host directories are fully governed by smart contracts on the Stellar ledger.

### Deployed Contract Details
- **Stellar Mainnet Contract ID**: `CA4E34NQ47FHMK6PPNRSXCD6BIK4DRPQI5WYFGT3CKJLOERLZ3UKMC5N`
- **Explorer Link**: [Stellar.Expert Explorer](https://stellar.expert/explorer/public/contract/CA4E34NQ47FHMK6PPNRSXCD6BIK4DRPQI5WYFGT3CKJLOERLZ3UKMC5N)
- **Stellar Soroban Mainnet RPC URL**: `https://mainnet.sorobanrpc.com`
- **Stellar Public Network Passphrase**: `Public Global Stellar Network ; October 2015`

### Smart Contract Methods Breakdown
| Method Signature | Input Parameters | Return Type | Description |
|---|---|---|---|
| `add_host` | `host: Address`, `name: String` | `void` | Registers a new host address with a display name. |
| `create_room` | `host: Address`, `name: String` | `void` | Registers a new property room linked to a verified host. |
| `create_booking` | `traveler: Address`, `host: Address`, `room_id: u64`, `amount: i128`, `checkin: u64`, `checkout: u64` | `u64` | Initiates the stay, locks the `amount` of XLM in escrow, and returns a unique `booking_id`. |
| `get_booking` | `booking_id: u64` | `Booking` | Retrieves the complete on-chain status, wallet addresses, and dates for a reservation. |
| `checkin` | `booking_id: u64` | `void` | Confirms the guest has successfully checked in, moving the status from `Reserved` to `Checked In`. |
| `checkout` | `booking_id: u64` | `void` | Releases the escrowed funds to the host wallet and frees the listing room availability. |
| `cancel_booking` | `booking_id: u64` | `void` | Cancels the reservation, releasing the locked escrow funds back to the guest. |

# Future scopes
StayLock aims to redefine decentralized tourism. The future development milestones include:
1. **Multi-Token Escrows**: Support for Stellar-based stablecoins (like USDC, EURC) and fiat-pegged assets to avoid XLM price fluctuations during long stays.
2. **Decentralized Dispute Resolution (DAO)**: A community or validator-governed arbitration system where third-party reviewers evaluate disputes if guests claim a property was misrepresented.
3. **Smart Lock IoT Integration**: Connecting smart contract statuses directly to smart locks. The lock only unlocks for the guest's digital key once the on-chain `checkin` transaction is confirmed.
4. **On-Chain Identity (DID) & Reviews**: Building cryptographically verifiable guest/host profiles and immutable review systems that prevent fake ratings.
5. **Decentralized Frontend (IPFS & ENS)**: Deploying the web frontend on IPFS to achieve 100% censorship resistance and high availability.

# Profile
- **Developer/Team Name**: [Your Name / Team Name]
- **Core Technical Competencies**:
  - Frontend Engineering: React, Next.js (App Router), TypeScript, Tailwind CSS
  - Blockchain Development: Rust, Soroban Smart Contracts, Stellar SDK, Freighter API Integration
  - Backend Services: Supabase, PostgreSQL, Realtime WebSockets
- **GitHub**: [Link to your GitHub profile]
- **LinkedIn**: [Link to your LinkedIn profile]
- **Contact Details**: [Your Email or messaging handle]

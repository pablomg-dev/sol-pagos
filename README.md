# 💸 Solpagos

> **Accept USDC payments, easily and instantly.** Generate payment links on the Solana network and receive payments directly into your wallet.

## 🛠️ Tech Stack

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![Solana](https://img.shields.io/badge/Solana-9945FF?style=for-the-badge&logo=solana&logoColor=white)](https://solana.com)
[![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)](https://neon.tech)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

## ✨ Features

- **Payment links:** Create payment links to receive USDC.
- **Solana integration:** Process payments on the Solana blockchain.
- **Wallet connection:** Connect your Solana wallet to manage payments.
- **Payment verification:** Verify transactions on-chain.
- **Dashboard:** Manage and track your payment activity.

## 🚀 Getting Started

### Prerequisites

- Node.js
- pnpm
- A Solana wallet
- A Neon PostgreSQL database

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd solpagos
   ```

2. Install dependencies:

   ```bash
   pnpm install
   ```

3. Configure your environment variables:

   Create a `.env.local` file in the project root and add the required variables:

   ```env
   DATABASE_URL=
   ```

4. Run the development server:

   ```bash
   pnpm dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```text
solpagos/
├── src/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── ...
├── public/
├── .env.example
├── package.json
└── README.md
```

## 🔗 Solana Network

The project is configured to work with **Solana Devnet** for development and testing.

For more information, visit the [Solana documentation](https://solana.com/docs).

## 📜 License

This project is available under the MIT License.

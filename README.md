# 💸 Solpagos

> **Cobrá en USDC, fácil y rápido.** Generá links de pago en la red Solana y recibí pagos directamente en tu billetera.

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![Solana](https://img.shields.io/badge/Solana-9945FF?style=for-the-badge&logo=solana&logoColor=white)](https://solana.com)
[![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)](https://neon.tech)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

---

## 📖 ¿Qué es Solpagos?

**Solpagos** es una aplicación web para crear **links de pago** y cobrar en **USDC**, una stablecoin disponible en Solana.

Conectás tu billetera (por ejemplo, Phantom), creás un link con un monto y una descripción, lo compartís y quien lo recibe puede pagar directamente desde su wallet.

Cada pago se verifica on-chain y queda registrado en tu dashboard.

### ✨ Funcionalidades

| Funcionalidad | Descripción |
|---|---|
| 🔗 **Payment Links** | Creá links con monto en USDC y descripción para compartir fácilmente. |
| 💳 **Pago con Wallet** | Quien recibe el link puede pagar con Phantom u otra wallet compatible. |
| 🛡️ **Verificación Server-Side** | El servidor verifica la transacción en la blockchain de Solana antes de confirmarla. |
| 📊 **Dashboard Seguro** | Consultá tus links creados, pagos recibidos y total cobrado mediante autenticación criptográfica. |

### 🛠️ Tech Stack

- **Frontend:** [Next.js](https://nextjs.org) 14, React 18 y Tailwind CSS.
- **Blockchain:** [Solana](https://solana.com) (Devnet), [@solana/web3.js](https://solana-labs.github.io/solana-web3.js/) y [SPL Token](https://spl.solana.com/token) (USDC).
- **Wallet:** [Solana Wallet Adapter](https://github.com/solana-labs/wallet-adapter) (Phantom y wallets compatibles).
- **Backend / Database:** [Neon](https://neon.tech) (Serverless PostgreSQL) o adaptador de base de datos abstraído.

---

## 🚀 Empezar

### Requisitos

- **Node.js:** versión 18 o superior.
- **Base de datos:** Neon / PostgreSQL (opcional para desarrollo local con fallback in-memory).
- **Wallet:** Phantom u otra compatible con Wallet Adapter, configurada en Devnet.

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/pablomg-dev/sol-pagos.git

# Entrar al proyecto
cd sol-pagos

# Instalar dependencias
npm install
```

### Variables de entorno

Creá un archivo `.env.local` en la raíz del proyecto tomando como referencia `.env.example`:

```env
DATABASE_URL=postgres://usuario:password@ep-cool-name.us-east-2.aws.neon.tech/neondb?sslmode=require
NEXT_PUBLIC_SOLANA_RPC_URL=https://api.devnet.solana.com
NEXT_PUBLIC_USDC_MINT=4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU
```

### Ejecutar en desarrollo

```bash
npm run dev
```

Abrí [http://localhost:3000](http://localhost:3000) y conectá tu wallet.

---

## 📁 Estructura del proyecto

```text
solpagos/
├── app/
│   ├── api/
│   │   ├── dashboard/    # API autenticada del dashboard
│   │   ├── links/        # API de links de pago
│   │   └── payments/     # API de verificación de transacciones
│   ├── page.tsx          # Inicio + conexión wallet
│   ├── crear/page.tsx    # Crear payment link
│   ├── pagar/[slug]/     # Página de pago por link
│   ├── dashboard/        # Links creados + pagos recibidos
│   ├── layout.tsx
│   └── providers.tsx     # Wallet + contexto
├── lib/
│   ├── auth.ts           # Verificación de firmas criptográficas ed25519
│   ├── db.ts             # Capa de abstracción de base de datos
│   └── solana-verifier.ts # Verificación on-chain en Solana
├── public/
└── package.json
```

---

## 📜 Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo (Next.js). |
| `npm run build` | Genera el build de producción. |
| `npm run start` | Inicia el servidor de producción. |
| `npm run lint` | Ejecuta ESLint. |

---

**Hecho con Solana y Next.js.** 💜

# Kiosko Web3 — Sistema POS On-Chain con Soulbound NFTs y Solana Blinks

Aplicación descentralizada (DApp) de Punto de Venta (POS) desarrollada sobre **Solana Devnet** que registra historial comercial verificable en cuentas PDA mediante un contrato inteligente escrito en **Anchor (Rust)**, emite certificados de lealtad intransferibles (**Soulbound NFTs**) con **Metaplex Core** y expone transacciones ejecutables desde URLs compatibles con el estándar **Solana Actions & Blinks**.

---

## Arquitectura del Sistema

```text
┌─────────────────────────────┐      ┌──────────────────────────────────────────┐
│   Frontend React + Vite     │      │       Smart Contract Anchor (Devnet)     │
│  • POS On-Chain (Ventas)    │─────▶│  Program ID: 4uPdvUubhNF1KTfK7Zb4p...    │
│  • Explorador Metaplex Core │      │  • PDA ['perfil', cliente_pubkey]        │
│  • Simulador Solana Blinks  │      │  • Contador de compras y monto acumulado │
└──────────────┬──────────────┘      └──────────────────────────────────────────┘
               │
               ├────────────────────▶┌──────────────────────────────────────────┐
               │                     │         Metaplex Core + Umi SDK          │
               │                     │  • Colección: 5ujwRMUU7qN2cWXbkjdj...    │
               │                     │  • Plugin FreezeDelegate (Soulbound)     │
               │                     │  • Plugin Attributes (Nivel y métricas)  │
               │                     └──────────────────────────────────────────┘
               │
               └────────────────────▶┌──────────────────────────────────────────┐
                                     │       Solana Actions & Blinks API        │
                                     │  • GET/POST /api/actions/compra          │
                                     │  • Reglas de mapeo en /actions.json      │
                                     └──────────────────────────────────────────┘

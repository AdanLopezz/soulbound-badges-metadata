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
```

---

## Despliegues Verificados en Solana Devnet

| Componente | Dirección / Identificador | Explorador |
| :--- | :--- | :--- |
| **Smart Contract (Anchor)** | `4uPdvUubhNF1KTfK7Zb4p3u6wWwGJVEhKNmvgbvKQe8E` | [Ver en Orb Explorer](https://orb.helius.dev/address/4uPdvUubhNF1KTfK7Zb4p3u6wWwGJVEhKNmvgbvKQe8E?cluster=devnet) |
| **Colección Metaplex Core** | `5ujwRMUU7qN2cWXbkjdjTCbdbnveETT5TQGSkNWhkZf7` | [Ver en Metaplex Core](https://core.metaplex.com/explorer/collection/5ujwRMUU7qN2cWXbkjdjTCbdbnveETT5TQGSkNWhkZf7?env=devnet) |
| **Certificado Soulbound (Ejemplo)** | `2ruPF85oC3bQk6rVfxZMSfRsWedSNvVJZ3vJFVKvZsE1` | [Ver en Metaplex Core](https://core.metaplex.com/explorer/2ruPF85oC3bQk6rVfxZMSfRsWedSNvVJZ3vJFVKvZsE1?env=devnet) |
| **Transacción Blink (Ejemplo)** | `2oNSBC7U1aVyrypa2MEN4nUdUwzykC2x4MzyuFees4WhXDrzmNn84p8wZMcbuWZkq3XvKjYhUi4yWhTMJKeJd2cZ` | [Ver Firma en Orb](https://orb.helius.dev/tx/2oNSBC7U1aVyrypa2MEN4nUdUwzykC2x4MzyuFees4WhXDrzmNn84p8wZMcbuWZkq3XvKjYhUi4yWhTMJKeJd2cZ?cluster=devnet) |

---

## Características Principales

* **Punto de Venta On-Chain (POS):** Registro de productos/servicios e importes asociados a la wallet Base58 de cada cliente mediante instrucciones serializadas directamente hacia el programa Anchor.
* **Sistema de Niveles y Recompensas Soulbound:**
  * **Nivel Bronce (1ª compra):** Insignia Pionero emitida automáticamente al registrar la primera operación.
  * **Nivel Plata (cada 3 compras):** Reconocimiento de cliente recurrente.
  * **Nivel Oro (cada 6 compras):** Reconocimiento VIP de alta fidelidad.
  * **Intransferibilidad (`FreezeDelegate`):** Todos los activos se emiten congelados desde su creación, impidiendo su transferencia o venta secundaria y garantizando autenticidad como credencial de reputación.
* **Consulta de Historial y Certificados:** Lectura directa de cuentas PDA (`['perfil', cliente]`) e indexación de activos Metaplex Core pertenecientes a una wallet.
* **Solana Actions & Blinks (`/api/actions/compra`):** Endpoint compatible con el estándar `@solana/actions` que permite inspeccionar metadatos (`GET`), mapear rutas mediante `/actions.json` y construir transacciones listas para firmar desde cualquier cliente Blink (`POST`).

---

## Stack Tecnológico

* **Smart Contract:** Rust, Anchor Framework (`solana-playground` / Devnet).
* **Frontend:** React 18, TypeScript, Vite.
* **SDKs Web3:** `@solana/web3.js`, `@solana/wallet-adapter-react`, `@metaplex-foundation/umi`, `@metaplex-foundation/mpl-core`.
* **Estándar Blinks:** Endpoints ESM compatibles con Solana Actions (`GET`, `POST`, `OPTIONS`) y Vercel Serverless Functions.

---

## Instalación y Ejecución Local

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/AdanLopezz/solana-soulbound-pos.git](https://github.com/AdanLopezz/solana-soulbound-pos.git)
   cd solana-soulbound-pos
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno:**
   Crea un archivo `.env` en la raíz del proyecto basado en `.env.example`:
   ```env
   VITE_RPC_URL=[https://api.devnet.solana.com](https://api.devnet.solana.com)
   VITE_PROGRAM_ID=4uPdvUubhNF1KTfK7Zb4p3u6wWwGJVEhKNmvgbvKQe8E
   VITE_COLLECTION_ADDRESS=5ujwRMUU7qN2cWXbkjdjTCbdbnveETT5TQGSkNWhkZf7
   VITE_URI_BRONCE=[https://raw.githubusercontent.com/AdanLopezz/soulbound-badges-metadata/refs/heads/main/bronce.json](https://raw.githubusercontent.com/AdanLopezz/soulbound-badges-metadata/refs/heads/main/bronce.json)
   VITE_URI_PLATA=[https://raw.githubusercontent.com/AdanLopezz/soulbound-badges-metadata/refs/heads/main/plata.json](https://raw.githubusercontent.com/AdanLopezz/soulbound-badges-metadata/refs/heads/main/plata.json)
   VITE_URI_ORO=[https://raw.githubusercontent.com/AdanLopezz/soulbound-badges-metadata/refs/heads/main/oro.json](https://raw.githubusercontent.com/AdanLopezz/soulbound-badges-metadata/refs/heads/main/oro.json)
   ```

4. **Iniciar el servidor de desarrollo:**
   ```bash
   npm run dev
   ```
   Abre `http://localhost:5173` en tu navegador con una wallet configurada en **Solana Devnet** (como Solflare o Phantom).

---

## Estructura del Proyecto

```text
├── api/
│   └── actions/
│       └── compra.ts             # Endpoint Solana Action (GET / POST / OPTIONS)
├── public/
│   └── actions.json              # Reglas de descubrimiento para Solana Blinks
├── src/
│   ├── components/
│   │   ├── RegistroVenta.tsx     # Módulo POS y evaluación automática de niveles
│   │   ├── PanelCertificados.tsx # Creación de colección y consulta de NFTs Core
│   │   └── BlinksPanel.tsx       # Inspector y simulador local de Solana Actions
│   ├── idl/
│   │   └── idl.json              # Interfaz IDL del programa Anchor desplegado
│   └── solana/
│       ├── certificadoCore.ts    # Lógica Umi + Metaplex Core + FreezeDelegate
│       └── reconocimientos.ts    # Reglas de negocio por hitos de compra
└── vite.config.ts                # Configuración Vite + middleware local para Actions
```

---

## Autor

**Adán López** ([@AdanLopezz](https://github.com/AdanLopezz))  
Estudiante de Ingeniería en Sistemas Computacionales — TESVB

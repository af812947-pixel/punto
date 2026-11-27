# POS Solana — Punto de venta en Devnet

Prototipo de punto de venta sobre Solana (Anchor 0.30.1) con frontend en React conectado a Devnet.

## Qué incluye

- **Programa Anchor** (`programs/pos_solana`) con cuentas para **tiendas**, **productos** y **ventas**.
- **Frontend** (`frontend/`) para consultar productos, registrar ventas y reabastecer inventario.
- **Validaciones de seguridad y disponibilidad**: solo el dueño agrega productos y reabastece; las ventas se rechazan si el stock es insuficiente; aritmética con `checked_*`; PDAs verificadas con `seeds`, `bump` y `has_one`.
- **Pruebas** (`tests/pos_solana.ts`) de operaciones válidas y casos de error.
- **Reabastecimiento** (`restock_product`), desarrollado con apoyo de IA (Claude).

## Modelo de datos

| Cuenta  | PDA seeds                              | Campos principales                                  |
|---------|----------------------------------------|-----------------------------------------------------|
| Store   | `["store", owner]`                     | owner, name, product_count, sale_count              |
| Product | `["product", store, id (u64 LE)]`      | store, id, name, price (lamports), stock            |
| Sale    | `["sale", store, id (u64 LE)]`         | store, product, buyer, quantity, total_price, timestamp |

## Instrucciones

| Instrucción         | Quién           | Validaciones                                              |
|---------------------|-----------------|-----------------------------------------------------------|
| `create_store`      | dueño           | nombre no vacío, ≤ 32 caracteres                          |
| `add_product`       | dueño           | nombre válido, precio > 0                                 |
| `register_sale`     | cualquier wallet| cantidad > 0, stock suficiente, sin desbordamiento        |
| `restock_product`   | dueño           | cantidad > 0, sin desbordamiento                          |

## Requisitos

Rust, Solana CLI, Anchor 0.30.1 (`avm install 0.30.1 && avm use 0.30.1`), Node 18+ y Yarn.

## Ejecutar pruebas

```bash
yarn install
anchor build
anchor keys sync      # sincroniza el program id con tu keypair
anchor test           # levanta validador local y corre las pruebas
```

## Desplegar en Devnet

```bash
solana config set --url devnet
solana airdrop 2
anchor build
anchor keys sync
anchor deploy --provider.cluster devnet
```

Después copia el IDL generado y actualiza el frontend:

```bash
cp target/idl/pos_solana.json frontend/src/idl/pos_solana.json
```

> El `frontend/src/idl/pos_solana.json` incluido usa el program id por defecto (`Fg6P…LnS`). Si ejecutaste `anchor keys sync`, reemplázalo con el IDL generado (trae tu program id real).

## Ejecutar el frontend

```bash
cd frontend
npm install
npm run dev
```

Abre http://localhost:5173, conecta Phantom (red **Devnet**, con SOL de prueba) y:

1. Crea tu tienda.
2. Agrega productos (precio en SOL, stock inicial).
3. Registra ventas (cualquier wallet puede comprar pegando la dirección del dueño en el campo de consulta).
4. Reabastece un producto y verifica que el stock se actualiza.

## Reto del día: reabastecimiento

`restock_product(amount)` suma existencias a un producto existente. Solo el dueño puede ejecutarla (`has_one = owner`), exige `amount > 0` y usa `checked_add`. En el frontend aparece la columna **Reabastecer** únicamente si tu wallet es la dueña de la tienda; tras confirmarse la transacción, la tabla recarga el stock desde la cadena. Las pruebas cubren el caso válido, cantidad cero y un intento de usuario no autorizado.

## Estructura

```
programs/pos_solana/src/lib.rs   Programa Anchor
tests/pos_solana.ts              Pruebas
frontend/                        App React + wallet adapter (Devnet)
Anchor.toml · Cargo.toml         Configuración del workspace
```
